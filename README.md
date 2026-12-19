# JARVIS AI — Android voice + text starter

This is an Android-friendly installable web app (PWA) with a futuristic JARVIS-style interface, text chat, browser speech input/output, local time/date commands, and a server-side AI connection.

## Important
- The app must be hosted over HTTPS for microphone access and installation on Android.
- The AI server requires an OpenAI API key and a model available to your API account. Set `OPENAI_MODEL` to a model you have access to if the default is unavailable.
- Never put your API key in `public/index.html` or share it with anyone.
- API usage may incur charges. Set a billing limit on your API account.
- This starter does not control Android settings, calls, messages, or other apps. It can open a few websites.

## Run locally
1. Install Node.js 20 or newer on a computer.
2. Copy `.env.example` to `.env` and add your API key.
3. Run `npm install`, then `npm start`.
4. Open `http://localhost:3000`. Microphone support generally requires HTTPS or localhost.

## Put it on your Android phone
Deploy this folder to a Node hosting service that supports HTTPS (for example, a Node web service). Add `OPENAI_API_KEY` and optionally `OPENAI_MODEL` as environment variables in the host dashboard. Do not commit `.env`.
Open the HTTPS URL in Chrome on Android, allow microphone access, then use Chrome menu → **Add to Home screen** (or **Install app**).

## Use
Tap the microphone and speak, or type and press Send. Try “What time is it?”, “What is today's date?”, or “Open YouTube”.
