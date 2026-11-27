# Onvavite Voice Coach — Speak & Sing with AI Feedback

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Live app: **https://onvavite-voice-coach.pollinations.app**

A frontend-only web app where you practise speaking or singing into your
microphone and get real feedback. Built for the Pollinations community quest
[#20022](https://github.com/pollinations/pollinations/issues/20022)
("Practise speaking or singing with feedback").

## What it does

**🎤 Speak — pronunciation practice**
- Pick a target phrase (EN / FR / ES / DE presets, or write your own) and hear
  it (device speech synthesis, or Pollinations TTS when connected).
- Record with MediaRecorder + live in-browser transcription (Web Speech API).
  No live transcription in your browser? Record, then transcribe the recording
  with Pollinations Whisper (`openai/whisper-large-v3`).
- Word-by-word diff target vs. what you said, match score, words/minute, and
  an AI coach report from the Pollinations text model (`openai/gpt-5.4-nano`,
  ~$0.0002 per feedback).

**🎵 Sing — pitch practice**
- Live pitch tracking in the browser (autocorrelation detector on the mic
  stream — no audio is uploaded): tuner dial in cents, scrolling pitch trace
  against the target melody.
- Exercises: Twinkle Twinkle, Happy Birthday, Ode to Joy, C major scale,
  hold-one-note. Each note scored from the median pitch held (±15¢ = in tune).
- AI coaching report from the same Pollinations text model, based on the
  measured pitch log.

## How it uses Pollinations

- Text model `openai/gpt-5.4-nano` for the coaching feedback, billed to the
  visitor's connected Pollinations balance (Pollinations Pay).
- Transcription `openai/whisper-large-v3` and TTS `openai/tts-1` when the
  visitor connects their own Pollinations account via the `<polli-connect>`
  drop-in (Bring Your Own Pollen — never asks for a pasted key).
- The app itself is a single static `index.html` (plus `screenshot.png`),
  hosted on Pollinations Sites.

## Run it

Open `index.html` in a browser (microphone permission needed), or visit the
live URL above. No build step, no server. Sign in with Pollinations to run
the AI feedback on your own balance (Pollinations Pay).
