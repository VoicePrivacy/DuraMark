# DuraMark: A Duration-Embedded Watermarking Framework for Synthesized Speech

[Listen to the audio examples](https://voiceprivacy.github.io/DuraMark/#listening) · [View the full demo](https://voiceprivacy.github.io/DuraMark/)

The demo presents the model architecture, watermark detection and message extraction results under 18 attack conditions, and six sets of Mandarin speech samples from AISHELL-3. Each row pairs an unwatermarked reference with samples from AudioSeal, Timbre, NeuMark, TraceableSpeech, DuraMark-Basic, and DuraMark-Enh.

The page uses the diagrams and styles in `assets/journal/` and the 42 WAV files in `audio/aishell-3/`.

## Local preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

GitHub Pages serves the root of the `main` branch. The current page needs no external scripts or build step.
