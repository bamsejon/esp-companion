# esp-companion

A small desktop AI companion built around an ESP32. Lives on the desk, listens for "Hej Gunde", responds in synthesised Swedish with a personality modeled on legendary cross-country skier **Gunde Svan** — dry, sports-confident, never an asshole. All inference runs locally on a homelab — no cloud AI services.

![Gunde in current form](gunde-current.jpg)

## Status

**v1.5 (May 2026):** Full local voice loop — wake-word, STT, LLM, TTS, audio output, mood-driven face animation.

## Design principles

- **Local-only.** STT, LLM, TTS all run on a homelab. No SaaS.
- **Personality from day one.** The character — name, voice, tone — is treated as load-bearing, not a finishing touch. Gunde Svan persona with empathy override and a Fångarna-på-fortet quirk ("...nycklar" sneaks in whenever the number 7 is said).
- **Modular hardware.** Electronics live on a breadboard frame so the outer shell can be re-printed and swapped without rewiring.
- **Verify each layer before adding the next.** Display → WiFi → HTTP → LLM → mic → speaker → vision → servos.
- **USB always reachable.** No flashing should require opening the case.

## Hardware (v1.5)

| Part | Role | Pins (ESP32) |
|---|---|---|
| ESP32-WROOM-32 DevKit V1 (30-pin) | Main controller | — |
| GC9A01 1.28" round TFT (240x240) | Face + mood expression | CS=5, DC=2, RST=4, SCK=18, MOSI=23 |
| INMP441 I2S MEMS mic | Voice input | BCLK=32, WS=25, SD=33 |
| MAX98357A I2S Mono Amp | Voice output | BCLK=26, LRC=22, DIN=21 |
| 8Ω/1W speaker (~28mm) | Audible output | — |
| Breadboard + dupont jumpers | — | — |

The Adafruit-style MAX98357A breakout has GAIN and SD pins left floating: that gives 9dB default gain and (L+R)/2 mono mix mode — exactly what we want.

### Power notes

- **3.3V to MAX98357A VIN** is recommended for stability (peak draw ~300mA). 5V works but USB-from-Mac can brownout under WiFi TX spikes + TFT.
- Firmware applies 60% software attenuation (`AMP_VOLUME` constant) to avoid clipping the Piper signal.

## Software

```
                             ┌──────────────────┐
   ┌─────────────────┐       │ gunde-brain      │
   │     ESP32       │       │ (FastAPI on Mac) │
   │  + GC9A01 TFT   │ wav   │                  │
   │  + INMP441 mic  │ ────▶ │  KB-Whisper STT  │
   │  + MAX98357A    │       │       │           │
   │  + speaker      │ pcm   │       ▼           │
   │                 │ ◀──── │  LLM (Ollama)    │
   └─────────────────┘       │       │           │
                             │       ▼           │
                             │  Piper TTS       │
                             └──────────────────┘
```

- **STT:** [KB-Whisper Small](https://huggingface.co/KBLab/kb-whisper-small) — Swedish fine-tune, ~47% better WER than vanilla Whisper on Swedish.
- **LLM:** Ollama with `gemma3:4b` (3GB on a GTX 1070), `keep_alive: -1` to stay warm in VRAM.
- **TTS:** [Piper](https://github.com/rhasspy/piper) `sv_SE-nst-medium`.
- **Streaming:** Brain streams sentences from the LLM, synthesises each in turn, and concatenates the raw PCM into one HTTP body. ESP32 streams the body straight to I2S — no WAV header parsing needed.
- **Mood:** 6 moods (neutral, glad, irriterad, rörd, tankspridd, trött) drift over time and shift on keyword triggers in either user input or Gunde's own reply. Mood affects both Piper prosody (length_scale, noise_scale) and face rendering (eyes, brows, mouth, tears for sad).

## Build

[PlatformIO](https://platformio.org/) in VS Code, Arduino framework, board `esp32dev`. After cloning:

```bash
cp include/secrets.h.example include/secrets.h   # add your WiFi creds + brain URL
pio run                                           # build
pio run -t upload                                 # flash
pio device monitor                                # serial @ 115200
```

The brain (FastAPI server with KB-Whisper + Ollama + Piper) lives in a separate repo; URL in `secrets.h`.

## Roadmap

- [x] **v0** — TFT + WiFi + HTTP + LLM
- [x] **v0.5** — Mic + STT + wake-word "Hej Gunde"
- [x] **v1** — Piper TTS + mood-state + face-animation
- [x] **v1.5** — Audio out via MAX98357A (no longer needs Mac speaker)
- [x] **v1.6** — Vision (Pi Zero 2 W + Pi Camera v2 → YuNet face-detection → proactive greeting "Hej Jon" when user appears after >30s away)
- [ ] **v1.7** — Movement (SG90 micro servos + bench PSU → wave, head tilt, nod)
- [ ] **v1.8** — Mood glow (NeoPixel ring around the display)
- [ ] **v2** — Premium voice (F5-TTS Swedish on a proper GPU)
- [ ] **v2.5** — 3D-printed shell

## License

MIT — see `LICENSE`.
