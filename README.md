# VoiceCare Assistant (MVP prototype)

A small voice-first medicine reminder prototype for the Round 2 build.

## Features
- Voice request button using browser Web Speech API where available
- Language selector: English (India), Telugu, Hindi, Tamil, Kannada, Malayalam
- Typed fallback if speech recognition is unavailable
- Confirmation step before saving a reminder
- Large text and simple interface
- No API keys or external secrets required

## Run locally
Open `index.html` in a supported browser (Chrome/Edge recommended). For speech recognition, browser support and internet access may be required. If speech input is unavailable, use the text field.

## Run with Docker
Install Docker, then from this folder run:

```bash
docker build -t voicecare-assistant .
docker run --rm -p 8080:80 voicecare-assistant
```

Open http://localhost:8080

## Important limitations
This is a demonstration prototype. Reminder entries are kept only in the page session and are not persistent notifications. Speech recognition may be processed by the browser's speech service. Do not enter personal medical data. The app does not provide medical advice or perform real payments/appointments.

## GitHub submission
1. Create a public repository named `voicecare-assistant`.
2. Upload all files from this folder.
3. Ensure `index.html`, `Dockerfile`, and this README are included.
4. Copy the repository URL into the submission form.
