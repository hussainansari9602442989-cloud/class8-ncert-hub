# Class 8 New NCERT AI Study Hub

A responsive, single-file study page for the new Class 8 NCERT textbooks. Built-in notes, sample questions, and worksheet controls work without a student-supplied Gemini API key. AI study modes use the project's Cloudflare Worker by default.

## Textbooks

| Subject | Textbook | Chapters |
| --- | --- | ---: |
| English | Poorvi | 15 |
| Sanskrit | Deepakam / दीपकम् | 13 |
| Hindi | Malhar / मल्हार | 10 |
| Science | Curiosity | 13 |
| Mathematics | Ganita Prakash | 14 |
| Social Science | Exploring Society: India and Beyond | 15 |

The current built-in notes and model answers are generated from subject-level templates. Treat them as revision prompts, not verified chapter-specific NCERT content.

## Requirements

- A modern browser with JavaScript enabled.
- Python 3 is optional and only needed for the local static server example below.
- No package installation, build step, or API key is required to use offline notes.

## Run locally

1. Open a terminal in the repository root.
2. Start a local static server:

        py -m http.server 8000

   If the py launcher is unavailable, use:

        python -m http.server 8000

3. Open http://localhost:8000 in your browser.
4. Complete the Student Vault setup or unlock the existing local vault.
5. Select a subject and chapter. Notes, questions, highlighting, copying, and printing are available offline.

Serving from localhost is recommended because WebAuthn and Web Crypto support depend on a secure browser context. A directly opened file may not support every device-lock option.

## AI modes

Class Mode sends AI requests to the Cloudflare Worker configured in index.html. It does not send a personal API-key header from the browser. The Worker must be available and correctly configured for AI features to work.

To use a personal key instead, expand **Use My Own API Key (Optional)**, paste the key, and save it. The app stores that key in this browser's local storage and sends it directly to Google Gemini for AI requests. Do not share the key or commit it to this repository.

The offline chapter materials remain available if the Worker or internet connection is unavailable.

## GitHub Pages

The live GitHub Pages URL has not been confirmed in this checkout. Add the owner-provided URL here after verifying it:

**Live site:** Pending URL confirmation.

## Security note

The local vault is a convenience gate. The ADMIN passcode is embedded in client-side code and can be discovered by anyone who can inspect the page source. Do not use this app's local lock to protect sensitive information.

## Project guidance

See AGENTS.md for the single-file architecture, API routing, vault behavior, security caveats, and future editing and verification guidance.
