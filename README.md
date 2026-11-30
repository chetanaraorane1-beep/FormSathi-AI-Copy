# FormSathi AI — Voice-first Form Filling Assistant

A mobile-friendly, single-page prototype demonstrating voice-guided form filling in Hindi, Marathi, and English.

## Project files
- `index.html` — complete app (HTML, CSS, and JavaScript are included in this single file)
- `docker-compose.yml` — runs the app using Nginx on port 3000
- `.env.example` — placeholder environment template; no API key is needed

## Run locally
Open `index.html` in a modern browser. For microphone and speech features, use Chrome on localhost or HTTPS and allow microphone permission.

## Run with Docker
Install Docker Desktop, open a terminal in this folder, and run:

```bash
docker compose up
```

Then open http://localhost:3000. To stop the app, run `docker compose down`.

## Voice support
The app uses browser speech recognition and speech synthesis. Voice availability varies by browser, operating system, and installed language voices. If speech recognition is unavailable or permission is denied, users can type their answers. Hindi and Marathi speech voices may not be installed on every device.

## Date of birth
The date of birth field uses `DD-MM-YYYY`, for example `15-08-1996`. It validates calendar dates and rejects future dates. Recognized date phrases such as `15 August 1996` are normalized when supported by the speech recognition result.

## Prototype limits and privacy
- This is a demonstration, not a production service.
- Use sample information only. Do not enter real Aadhaar, PAN, banking, or health information.
- Answers stay in the current browser page session and are not sent to a server.
- Final submission is simulated; no government, school, banking, or healthcare service is contacted.
- Real document upload, official website login, CAPTCHA, digital signatures, and real submission are not implemented.

## GitHub submission
Create a public repository and upload the project files together in the repository root. Make sure `index.html`, `docker-compose.yml`, `.env.example`, and `README.md` are present.
