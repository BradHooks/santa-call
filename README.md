# Call from Santa 🎅

A web page that pretends to be an incoming phone call from Santa. Open it on a phone or laptop, press **Start**, put it near the children, and it rings after a short delay. Answer the call and Santa speaks.

## Adding Santa's voice

1. Make the recording (e.g. in ElevenLabs), using the script in `SCRIPT.md`.
2. Save it as `audio/santa.mp3`.
3. Commit and push. The page uses the recording automatically.

Until a recording is added, the page reads the script with the browser's built-in voice as a placeholder.

## Hosting

The page is served with GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**.
