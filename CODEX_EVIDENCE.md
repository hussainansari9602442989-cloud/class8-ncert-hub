# Build with Codex — One-Month Challenge

**Workshop date:** December 6, 2026  
**Project:** Class 8 New NCERT AI Study Hub

This evidence record reflects the implementation in this checkout and the documented work in this Codex conversation. It distinguishes implemented behavior from checks or deployment details that could not be verified from the repository.

## Eight lifecycle stages

### 1. Understand

The project began with a detailed request for a responsive, single-file study hub for the six new Class 8 NCERT textbooks. The requirements called for offline chapter notes and questions, a local device lock, Gemini-powered learning modes, and support for English, Hindi, Sanskrit, Science, Mathematics, and Social Science.

Later feedback clarified student-facing requirements: make built-in notes usable without a personal API key, route default AI requests through the supplied Cloudflare Worker, improve tutor latency and conversation behavior, and add session role tracking.

### 2. Plan

The design keeps the app self-contained in index.html: inline markup, styles, chapter catalog, local vault logic, and AI request handling. This avoids a build toolchain and makes the page straightforward to serve as a static site. The chapter catalog contains 80 titles across the six textbooks.

The AI path has two modes: Class Mode uses the Cloudflare Worker by default; students can expand settings to provide a personal Gemini API key for direct Google requests. Offline notes, questions, and worksheet actions do not depend on either path.

### 3. Build

Implemented in index.html:

- Responsive single-page interface with subject colors, dark mode, Hindi/Sanskrit font support, and chapter selectors.
- Subject/chapter revision cards, three model-answer question accordions per chapter, highlight/copy/print controls. These built-in explanations are subject-level templates and should not be represented as chapter-verified NCERT content.
- Student Vault setup and login with platform WebAuthn when available, SHA-256 PIN and pattern hashes in local storage, fallback PIN entry, and inactivity locking.
- Gemini Tutor, deep revision, MCQ quiz, and flashcards. The app supports streamed replies, concise generation settings, transient-error retries, and a request timeout.
- Default class requests sent to the configured Cloudflare Worker without a browser API-key header; optional personal-key requests go directly to Google.
- Admin role badge, session console, and session activity list.

### 4. Test

This repository has no automated test suite, package manifest, or build configuration. No automated suite or live browser/API test is recorded for this evidence entry. Source inspection was used during iterative edits, but it does not establish that the deployed site or Worker works end to end.

Before relying on a release, manually check the lock setup and fallback paths, all six subject selectors, offline notes and print/copy actions, default Worker requests, personal-key requests, streamed replies, and timeout/error handling. Do not use a real API key in screenshots or test logs.

### 5. Review

The implementation was refined through user feedback: keyless access and a free-key guide; Worker-first routing and optional personal-key settings; faster streaming and a bounded timeout; concise tutor replies, heading formatting, and reply-start scrolling; and ADMIN role visibility with session activity inspection.

Review notes: the ADMIN passcode is client-side and discoverable in the source. It is not secure authentication. The local lock is a convenience gate, not protection for secrets against someone who can inspect or modify the page or browser storage.

### 6. Document

Repository guidance is in AGENTS.md. Local setup and usage instructions are in README.md. This file records the project lifecycle and the evidence limits for the challenge.

### 7. Ship

The requested GitHub Pages deployment URL is pending the owner-provided link. This checkout has no configured Git remote or Pages workflow/configuration, so deployment and its live status cannot be independently verified from the repository. Add the exact public URL here once supplied and checked.

**Live GitHub Pages URL:** Pending owner-provided URL.

### 8. Automate

The app automates study actions at runtime: tutor responses, expanded revision notes, question/quiz generation, and flashcard creation through Gemini; retry behavior for transient API responses; optional inactivity relocking; and session metadata logging for the Admin console.

No CI workflow, scheduled job, or GitHub Actions automation is present in this checkout. Runtime app automation should not be confused with automated deployment or automated test coverage.

## Repository evidence

- index.html — single-file application and chapter catalog.
- AGENTS.md — architecture, security, and future-agent guidance.
- README.md — setup and local run instructions.
- Git metadata in this workspace — no remote is configured at the time this record was written.
