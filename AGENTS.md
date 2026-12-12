# Repository Guide

## Project shape

- This repository is a single-file Class 8 NCERT Study Hub. index.html contains the markup, styles, textbook/chapter data, lock screen, Gemini integration, and app behavior in inline CSS and vanilla JavaScript.
- There is no framework, package manager, build step, or separate source directory. Keep routine changes in index.html; add files only when the task needs them.
- The interface is responsive, supports dark mode, and uses Noto Sans Devanagari for Hindi and Sanskrit text. Preserve mobile layouts and Devanagari rendering.
- Chapter titles are held in the raw array and transformed into books by dataFor(). Notes and sample answers are generated from subject-level templates; they are not authoritative, chapter-verified NCERT content. Do not describe them as verified textbook summaries.

## Textbooks covered

The app lists six Class 8 textbooks and 80 chapters:

| Subject | Textbook | Chapters |
| --- | --- | ---: |
| English | Poorvi | 15 |
| Sanskrit | Deepakam / दीपकम् | 13 |
| Hindi | Malhar / मल्हार | 10 |
| Science | Curiosity | 13 |
| Mathematics | Ganita Prakash | 14 |
| Social Science | Exploring Society: India and Beyond | 15 |

## Gemini and proxy behavior

- DEFAULT_PROXY_URL is the default Cloudflare Worker endpoint. In Class Mode, POST requests go to that URL with only Content-Type: application/json; the Worker is expected to add the Gemini credential server-side.
- Never put a Gemini API key or other secret in this repository. Do not add a key to source, logs, error messages, or example configuration.
- Students may optionally save a personal key in local storage. When present, the app calls Google’s Gemini REST streaming endpoint directly and includes the key in the x-goog-api-key request header. Keep this path behind the optional settings control.
- The request helper supports streamed and JSON responses, retries transient 503/429 responses, applies a 15-second abort deadline, and uses concise/low-thinking generation settings. Preserve the distinction between Class Mode proxy requests and direct personal-key requests.
- Keep built-in subject/chapter selection, notes, questions, highlighting, copying, and printing independent of API-key availability.
- The Worker URL is an external service dependency. Do not silently change it or add new request headers to Class Mode.

## Vault, roles, and local storage

- The app uses a local setup/login gate with platform WebAuthn credentials when supported, plus a SHA-256-hashed 4–6 digit PIN and a SHA-256-hashed 3×3 pattern as configured fallbacks. Lock data is stored in localStorage; role and activity data are stored in sessionStorage.
- Biometrics require a secure browser origin and can be unavailable for file://. Keep the PIN and pattern paths usable when WebAuthn is unavailable or fails.
- The 786 passcode grants an ADMIN session, bypasses the normal gate, exposes the Admin console, and allows settings/key inspection. This is a hard-coded client-side bypass, not secure authentication: anyone who can inspect the HTML can discover it. Do not treat it as suitable for protecting secrets or a production deployment.
- Admin activity entries should remain limited to action metadata. Never log API keys, student prompts, or generated answers.
- Locking clears the visible API-key input and returns the role to STUDENT. If changing vault or role flows, preserve that clearing and session-role behavior.

## Editing conventions

- Use plain HTML, CSS, and vanilla JavaScript; do not introduce a framework or dependency for a small app change.
- The JavaScript is mostly inline and compact. Make edits carefully around the app’s initialization order: DOM handlers and runtime wrappers are installed before render() and lockScreen() run.
- Escape untrusted text before inserting it as HTML. Prefer textContent for API errors and other plain text. Do not render model output as raw HTML.
- Keep accessibility basics: labels for inputs, keyboard-operable controls, visible focus/feedback, and readable color contrast.
- Preserve offline behavior and existing subjects, chapter lists, color themes, and AI mode interactions unless the task explicitly asks to change them.
- Keep errors visible and useful. Do not claim an API call, browser capability, or security property has been verified unless it has.

## Verification

- There is no checked-in automated test suite or package/build configuration at present.
- For a change, inspect the affected code paths and run only checks that exist in the repository. Do not invent a test command or add a test framework for a small single-file edit.
- When browser interaction testing is requested or appropriate, check both the no-personal-key proxy path and the optional direct-key path, along with relevant offline behavior. Do not use or expose a real API key during verification.
- Report which checks actually ran and distinguish static inspection from browser/API testing.
