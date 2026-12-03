# SteadyVoice — Audio Samples

Demo page for the paper:

**SteadyVoice: Closed-Loop Activation Steering for Mitigating Speaker Drift in Autoregressive Speech Synthesis**

🔊 **Listen to the samples:** https://vshechtman-git.github.io/SteadyVoice/

## About

SteadyVoice is a lightweight, inference-time feedback controller that mitigates speaker drift in
long-form autoregressive speech synthesis. It decodes speaker identity from intermediate hidden states
and dynamically recomputes a corrective steering direction toward the reference speaker at every
generation step, while keeping the backbone frozen.

The demo page compares the unmodified backbone (baseline) with the same backbone integrated with
SteadyVoice, for two backbones:

- **VibeVoice-1.5B**
- **TADA-1B (RS)**

For each backbone, five examples present a segment from the start and a segment from the end of a long
generated passage, side by side with the reference prompt. One full-length example is also included.
The page also contains additional implementation and evaluation details.

## Repository contents

```
index.html   demo page
wavs/        audio samples (reference, baseline, +SteadyVoice)
```
