# Hindi ASR Fine-tuning with Whisper

Fine-tuned OpenAI Whisper-small on conversational Hindi audio.  
Reduced Word Error Rate from **178% → 10.57%** through domain adaptation + post-processing.

## Results

| Model | WER |
|-------|-----|
| Whisper-small (baseline) | 178.08% |
| Fine-tuned (checkpoint 1200) | 12.25% |
| After text normalisation | 10.57% |

## What's in this repo

- **Fine-tuning** — Whisper-small trained on 4,929 Hindi audio segments (104 speakers)
- **ASR Cleanup Pipeline** — Hindi number normalisation + English word detection
- **Hindi Spell Checker** — Rule-based with confidence scoring
- **Lattice-based WER** — Fairer evaluation allowing valid alternative transcriptions

## Dataset

- 104 long-form Hindi conversational recordings
- 4,929 segments after preprocessing (1s–30s filter)
- 90/10 train/test split

## Training Config

- Model: `openai/whisper-small`
- Steps: 2000 | Batch: 16 (effective) | LR: 1e-5
- Best checkpoint: Step 1200

## Error Analysis

5 error categories identified from 25 systematically sampled errors:
1. Filler word variants (हाँ/हां/हम्म)
2. Minor word substitution
3. Word deletion
4. Serious transcription errors
5. Punctuation & spelling variants

## Tech Stack

Python, HuggingFace Transformers, Whisper, librosa, Google Colab
