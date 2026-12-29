# Pocket Audio Core (PAC)

Pocket Audio Core (PAC) is a reusable, native audio-engine project. It is not a music player or end-user application.

PAC is designed to provide the audio-processing foundation for applications such as PocketLink. Its scope is decoding, audio-format handling, PCM and DSD processing, DSP, resampling, and stable engine interfaces. Platform-specific output integrations are kept separate from the portable core wherever practical.

## Architecture

- **PAC / Rust** — audio decoding, source handling, PCM conversion, DSD/DoP processing, DSP, resampling, and engine/session contracts.
- **Platform adapters** — device APIs, native audio scheduling, device lifecycle, and platform-specific transport.
- **Host applications** — user interface, library management, playlists, queue policy, playback presentation, and application lifecycle.

Audio buffers should remain on native processing and output paths. They should not be routed through Flutter/Dart method channels for real-time playback.

## Repository layout

- `engine/pac/rust` — PAC Rust engine crate.
- `docs` — architecture, integration contracts, support status, and provenance.
- `apps` — application experiments and scaffolding; not part of the PAC engine API.

The presence of an application scaffold does not make this repository a player project. PAC remains independently consumable by host applications.

## Project status

PAC is under active stabilization. The current implementation and its platform integrations must be evaluated separately:

- Decoder support does not by itself guarantee gapless playback, real-time safety, or format-perfect output.
- PCM output through a platform API does not establish bit-perfect delivery to a physical DAC.
- DoP transport is not native DSD output.
- Native DSD, direct USB audio, device-specific behavior, and bit-perfect claims require explicit implementation evidence and hardware validation.

Platform support should be described as validated only when its output backend, lifecycle behavior, and device tests have been implemented and verified.

## Integration

Host applications should consume PAC through a versioned Rust/native interface and platform adapter. Application-specific queue policy and presentation state remain outside PAC.

PocketLink is an integration consumer. Its application repository may contain integration adapters and historical PAC development copies, but the canonical PAC engine source belongs here.

## License

PAC is distributed under **GPL-3.0-only**, subject to third-party licenses and notices listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). See [LICENSE](LICENSE).
