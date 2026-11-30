# Jarvis Web Client (Preview)

This is a separate browser client. It does not replace or modify the Electron desktop application.

## Run locally
Serve this folder with any static web server, for example:

```bash
cd web
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Current capabilities
- Responsive browser UI for desktop and mobile
- Voice-to-text through the browser Speech Recognition API where supported
- Text input and conversation layout
- No Electron APIs or native macOS permissions

## Not connected yet
- AI chat/provider execution
- Secure user authentication and account sync
- Server-side transcription for browsers without Speech Recognition support
- Agent tools, desktop hotkeys, local model execution, clipboard automation, and OS integrations

Do not put provider API keys in this static frontend. The production web release needs a separately deployed HTTPS backend with authentication, rate limits, and server-side secrets.

## Deployment
The `web/` directory can be deployed as a static site on a free static-hosting tier. AI functionality requires the secure backend described above.
