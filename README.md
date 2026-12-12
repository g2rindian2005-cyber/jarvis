# Jarvis — Voice Assistant Demo

A Jarvis-style voice assistant that runs in the browser. Tap the mic and
speak in English or Hinglish — Jarvis replies by voice.

## Try it

Open `index.html` in **Chrome** or **Edge**, tap **TAP AND SPEAK**, allow
microphone permission, and say:

- "Jarvis, time kya hai"
- "YouTube kholo"
- "Google par search karo AWS"
- "Joke sunao"
- "Mera naam kya hai"

Typing commands also works if the mic is unavailable.

## How it works

- **Ears:** Web Speech API (`SpeechRecognition`) in the browser
- **Brain:** built-in command rules (English + Hinglish)
- **Voice:** `speechSynthesis` text-to-speech
- **UI:** dark navy arc-reactor animation (idle / listening / speaking)

Created by Gokul Rathod
