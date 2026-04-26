# esp-companion

A small desktop AI companion built around an ESP32. Talks to a local LLM over WiFi, displays the response on a 16x2 LCD. The plan is to grow it iteratively into a voice-driven, gesture-capable, eventually mobile little creature on the desk.

Everything runs locally — no cloud AI services.

## Design principles

- **Local-only LLM.** Any OpenAI-compatible endpoint on your LAN works (Ollama, llama.cpp server, vLLM, LM Studio, etc.). No SaaS.
- **Modular hardware.** Electronics live on an internal frame so the outer shell can be re-printed and swapped without rewiring.
- **USB always reachable.** No flashing should require opening the case.
- **Personality from day one.** The character — name, voice, tone — is treated as load-bearing, not a finishing touch.
- **Verify each layer before adding the next.** LCD works → WiFi works → HTTP server works → LLM call works → microphone → speaker → servos → wheels.

## Hardware (v0)

| Part | Notes |
|---|---|
| ESP32-WROOM-32 dev board | 4 MB flash, no PSRAM. Any classic 30-pin "ESP32 DevKit V1"-style board. |
| 16x2 character LCD with PCF8574 I2C backpack | I2C address typically `0x27` or `0x3F`. |
| Breadboard + male-female dupont jumpers | Four wires total for the LCD. |
| USB cable | Powers the ESP32 during dev. |

## Future hardware (planned)

| Iteration | Parts |
|---|---|
| Voice in | INMP441 or similar I2S MEMS microphone |
| Voice out | MAX98357A I2S amplifier + small 4Ω/8Ω speaker |
| Gesture | 4–6 micro servos (SG90 / MG90S) for head/limbs |
| Mobility | DC motor driver (e.g. TB6612FNG) + geared motors + wheels |
| Power | 5V buck converter + LiPo when untethered |

## Software

- PlatformIO in VS Code, Arduino framework
- Tested against Ollama 0.21+ as the LLM backend, but any OpenAI/Ollama-compatible HTTP API on the LAN should work

## Build log

Wiring diagrams and build photos will land here as the project progresses. Currently at milestone 1 (LCD only).

## License

MIT — see `LICENSE`.
