# Gravity App and Gravity Pro: interactive prototype

Single-page web prototype (HTML, CSS, vanilla JavaScript). No build step, no dependencies, no API key, no backend.

## Run locally
Open `index.html` in a browser (double-click), or serve the folder:
`npx serve .`  or  `python3 -m http.server 8080`

## Publish on Netlify
1. Easiest: go to https://app.netlify.com/drop and drag this whole folder (or the zip) onto the page.
2. Or with the CLI: `npm i -g netlify-cli`, then `netlify deploy --dir . --prod`.
3. Or connect a Git repository: build command empty, publish directory `.`.
`netlify.toml` is included. The only external request is the Google Fonts stylesheet (Barlow); the app works with fallback fonts if it is blocked.

## Demo
- Floating "Demo" button (bottom right): switch space (Gravity App / Gravity Pro), plan (Classic / Premium / Elite), Pro role, roadmap phase (1 / 2 / 3), simulated gym load, 2-minute demo guide, Reset demo.
- State is saved in the browser (localStorage). If storage is blocked, it stays in memory and is lost on reload.
- Demo clock is fixed: Tuesday 21 September 2027, 14:30.

## What is simulated (also shown in the app under "What is simulated?")
Fictional data and people; no real login, payment, camera, lock, QR scanning or notification. Machine availability is a target to validate. Video analysis is manual coach feedback only. The security contact number is fictional: real emergency in Belgium = 112. website prices to validate. English, French and Dutch cover the whole interface.
In production: secure authentication, server-side access control, GDPR consent handling and hardware integrations are required.
