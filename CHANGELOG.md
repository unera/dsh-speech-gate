# Changelog

All notable changes to this package are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the package
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.9] - 2026-11-30

### Fixed

- **A `volatile()` field is read through its live reference.** The refusal printed
  by 0.4.8 named the real cause: `Config $.apiKeyRefs.get contains a function`.
  On DSH 0.2.3 the loader hands a volatile field to `apply` as a live reference —
  an object whose `get()` yields the current value — not as the plain map the
  profile shows. The store was read as that reference, so the write carried the
  wrapper and its function and the Host refused it. `apiKeyRefs` and
  `enabledById` are now unwrapped before use (`readVolatile`/`asMap`), which also
  means a value edited in the profile between restarts is picked up live.

## [0.4.8] - 2026-11-30

### Fixed

- **The refusal is no longer swallowed.** 0.4.7 read the service through
  `ctx.get`, reached `settings.update`, and still reported nothing written: the
  `.catch(() => finish(false))` inside the injection turned a real refusal into a
  bare "not written", which is why the previous two releases chased the wrong
  half. The outcome now carries `reason` (`no-inject`, `timeout`,
  `nothing-to-write-with`) or the error itself, and the warning prints it.

## [0.4.7] - 2026-11-30

### Fixed

- **The settings service is read through `ctx.get` inside the injection, not as
  `child.settings`.** 0.4.6 reached the injected callback and still wrote nothing:
  a bare property read on the child context resolved to nothing in Cordis 4.2,
  while the same service is reachable through `ctx.get` — the door the rest of
  this package already uses for `settings` and `credentials`. With both halves
  present (`settings=есть, entry=есть`) the write now lands.
- A successful write is logged (`имена ключей записаны в профиль: …`): a silent
  success cannot be told from a silent failure in the journal.

## [0.4.6] - 2026-11-30

### Fixed

- **The profile write resolves the entry through the plugin's own context.** 0.4.5
  waited for the settings service through `ctx.inject(['settings'], …)` but then
  read the profile entry id from the *child* fibre, which has no entry of its own:
  the write returned `false` on every start and the names were regenerated again.
  The service still comes from the child; the id comes from the plugin.
- The warning now names which half was missing (`settings=есть/нет`,
  `entry=есть/нет`), because a service that never mounted and an entry without a
  usable id look identical from the outside and are fixed differently.

## [0.4.5] - 2026-11-30

### Fixed

- **Generated credential names are written to the profile again.** The names were
  persisted through a one-shot `ctx.get('settings')` during `apply`, and on DSH
  0.2.3 that finds nothing: the settings service mounts after the plugins that
  use it, because it waits for the config editor and the profile context. The
  write now waits for the service through `ctx.inject(['settings'], …)`, bounded
  by a timeout so a host without it still reports the failure instead of hanging.
  Until now every restart regenerated the names from the ids and said so in a
  warning: `имена ключей не записаны в профиль (…): нет сервиса настроек`.
- The packaging test no longer pins the package version, which made the suite
  fail on the release commit itself; it checks the shape of the version instead.

## [0.4.4] - 2026-11-30

### Fixed

- A recognizer is registered again on DSH 0.2.3 and later. The Host's speech
  registry refuses a provider whose `info.languages` does not contain its `auto`
  hint: `Speech provider <id> must accept the language hint auto`. The record
  advertised only the configured languages (`['ru', 'en']` by default), so every
  recognizer — Yandex SpeechKit with a working key included — was rejected and
  the card reported it as unavailable. The advertised list now carries `auto`
  next to the configured languages, and the hint never reaches a service:
  an OpenAI-compatible endpoint is asked to detect the language by omitting the
  field, SpeechKit falls back to the configured language, and a local command
  receives a real code instead of the word `auto`.
- `npm pack --json` is read in both shapes: npm 11 answers with an array of
  reports, npm 12 with an object keyed by package name, and the packaging test
  pinned the old one.

## [0.4.3] - 2026-11-16

### Fixed

- A long voice message is no longer refused by SpeechKit. The service caps a
  request at 1 MB and raw PCM16/16 kHz is 32 000 B/s, so everything longer than
  ~30 s died with `yandex-stt BAD_REQUEST: audio should be less than 1 mb` — the
  36-second message in the report. Audio under 900 KiB of PCM is still sent
  untouched; anything longer is compressed to OggOpus (32 kbit/s, ~147 KB for
  36 s) and, if that is still over the ceiling, split into pieces whose
  transcripts are joined in order.
- A payload over the ceiling is refused before the request instead of being sent
  to be rejected, and a missing or failing `ffmpeg` reports "the audio could not
  be compressed" with what to do about it, never the service's own error text.

### Changed

- `timeoutMs` is now one budget for the whole recognition, not an unused field:
  a recording that needs several requests cannot restart the clock per request.
  The caller's abort signal cancels the remaining requests and the encoder.

## [0.4.2] - 2026-11-16

### Security

- `POST /api/speech-gate/credential` writes only under a name one of the configured
  recognizers owns (`providers[].apiKeyRef`). A grammar-valid name that belongs to
  somebody else — the model connector's `OPENAI_API_KEY`, another plugin's secret —
  is refused with `403 unknown_ref` before the credentials store is touched at all.

### Fixed

- A `configured-model` record whose model connector the Host does not have is no
  longer registered and left to fail on the first phrase with
  `provider "X" has no model connector configured`: it is skipped with the reason
  `no-connector`, and a Host that answers nothing keeps the record.
- Two concurrent roster refreshes (a saved key and the periodic re-check) can no
  longer register one record twice and lose the first disposer: settles are queued
  per record id, and a second one re-reads the record when its turn comes.
- A `speechToText.register()` that throws no longer takes the rest of the roster
  with it.

### Changed

- The switch answer (`POST /api/speech-gate/enabled`) and every `/state` row carry
  the reason word of the last settle. The card prints «включён, но не
  зарегистрирован: <reason>» instead of «провайдер выключен», and a grey row names
  the real reason instead of always reading "no key".
- The card's error boundary draws its heading from the host locale instead of a
  frozen Russian line.

### Docs

- README → Install now describes the installation the package really has: it ships
  `dsh.bundle.patch`, so `dsh plugin add` mounts the plugin, and the profile row is
  `dsh-speech-gate`. The manual insert under the foreign id `speech-provider` is
  gone — it mounted a second copy of the plugin.
- The bundled `cordis.patch.yml` names `provider: openai` explicitly next to
  `model: whisper-1`, so a Host without that connector says `no-connector` instead
  of carrying a recognizer that cannot work.

### Removed

- The unused `keyPresence` export.

## [0.4.1] - 2026-11-16

### Fixed

- A record whose key nobody could ask about yet — the credentials service mounts
  after the plugins that read it — is kept and registered instead of being dropped
  as keyless, and the roster is re-asked when the service arrives and once more
  after a short pause. Its reason words are `credentials-service-missing` and
  `key-unknown`; only a store that positively answered "no value" withdraws a
  record.

## [0.4.0] - 2026-11-16

### Added

- The settings card gained the header line saying where the recognizer itself is
  chosen, a visible «API-ключ» label of its own, the «включён» switch that
  registers and withdraws a record without a restart, and a row for a local
  recognizer saying the key is not needed.
- Local records (the `exec` backend, an API record on a loopback endpoint) are rows
  of the card as well, and get no credential name and no key field.

### Changed

- The card writes the switch into `enabledById` in the profile, because the
  settings service writes volatile fields only and a record lives inside the
  non-volatile `providers` list.

## [0.3.0] - 2026-11-16

### Added

- A web settings card — a section of its own under the Plugins page — with one row
  per recognizer, a key field that writes through the Host's authenticated `/api`
  channel, and the two routes behind it: `GET /api/speech-gate/state` and
  `POST /api/speech-gate/credential`. The browser half is built into
  `lib/client.js` and ships with the package.
- Interface dictionaries for Russian, Chinese and English.

### Changed

- The `speechToText` registry is offered only the records that can really
  transcribe: a remote record with no key is not registered, and a local one needs
  no key at all.

## [0.2.0] - 2026-11-15

### Added

- Yandex SpeechKit as a recognizer (`provider: yandex`): its own endpoint, raw PCM
  with the RIFF header dropped, an `Api-Key` header and the service's own JSON.
- Region-qualified language mapping for SpeechKit (`ru` → `ru-RU`, `kk` → `kk-KZ`).
- Each record owns its credential name (`STT_KEY_<ID>` generated from the id, or an
  `apiKeyRef` the profile spells out), so two recognizers of one account never
  share a secret by accident.
