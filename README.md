# How AI Agents Actually Work

A 64-second, 1920×1080 HyperFrames explainer about the agent loop: goal → plan → tool → observe → adjust → completion.

## Project files
- `index.html` — animated video composition (HTML/CSS/GSAP)
- `DESIGN.md` — visual identity and motion direction
- `narration.md` — voiceover script, split by scene

## Run locally
Requires Node.js 22+ and FFmpeg.

```bash
npx hyperframes check
npx hyperframes preview
```

## Add narration (optional)
Generate a local voice track with Kokoro TTS:

```bash
npx hyperframes tts narration.md --voice am_adam --output narration.wav
```

Then transcribe it for word-level timing:

```bash
npx hyperframes transcribe narration.wav
```

The current composition is intentionally silent until the generated narration is available; add the resulting audio and captions after checking the actual TTS duration.

## Render
```bash
npx hyperframes render --output how-ai-agents-work.mp4
```
