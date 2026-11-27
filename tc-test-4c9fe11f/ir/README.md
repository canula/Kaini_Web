# Convolution IR assets

WAV impulse responses consumed by the FX-bus convolution effect.

The loader (`src/engine/irPresets.ts`) maps each `IrPresetId` to a fixed
filename in this directory:

| Preset id   | Expected file       |
| ----------- | ------------------- |
| `spring`    | `spring.wav`        |
| `plate`     | `plate.wav`         |
| `cathedral` | `cathedral.wav`     |

(`phone` was dropped in #16; `room` and `hall` in #185 — a saved one loads as Plate.)

When a file is absent the convolution bus silently falls back to
algorithmic `Tone.Reverb`, so missing assets don't crash the app — they
just sound the same as the regular reverb type.

## Asset spec

- **Format:** mono or stereo WAV, 44.1 kHz or 48 kHz, 16- or 24-bit PCM.
- **Length:** typically 1–3 s, up to ~6 s for cathedral. Longer than that
  burns CPU without much perceived benefit at session-music tempos.
- **Total budget:** keep the directory under ~3 MB so the initial app
  bundle isn't bloated. The files lazy-load on first convolution
  request so they don't block startup.
- **Naming:** lowercase, no spaces, exact match to the preset id.

## Provenance

Shipped 2026-11-02 (#16). Full evidence, licences and the exact processing
script: `licenses/ir/` (not shipped).

- `plate.wav`, `spring.wav` — Greg Hopkins (recordinghopkins), Freesound
  175317 / 175302, **CC BY 4.0** — credited in Help → Credits. Modified:
  resampled, low-passed at 18 kHz, trimmed, 16-bit.
- `cathedral.wav` — Nox_Sound, Freesound 648945, CC0.
