# LingoAI — Understand Every Language

**CodeAlpha Artificial Intelligence Internship — Task 1: Language Translation Tool**

LingoAI is a minimalist, responsive, AI-powered multilingual text translation web application built with React, TypeScript, Tailwind CSS, and the Google Gemini API (`@google/genai`). It prioritizes Indian languages and includes dedicated normalization and translation support for **Kanglish** (romanized Kannada) and other romanized South Asian inputs alongside global languages.

---

## Key Features

- **Text-Only AI Translation**: Clean two-panel workbench with explicit Translate (`Ctrl+Enter` / `⌘+Enter`) and optional debounced auto-translate.
- **Automatic Language Detection**: Single-request detection and translation with transparent confidence readout when short or ambiguous inputs occur.
- **Prioritized Indian & Global Language Catalog**:
  - **14 Indian languages**: English, Kannada, Hindi, Tamil, Telugu, Malayalam, Marathi, Bengali, Gujarati, Punjabi, Odia, Assamese, Urdu (RTL), Sanskrit.
  - **10 Global languages**: Spanish, French, German, Arabic (RTL), Japanese, Korean, Chinese (Simplified), Portuguese, Russian, Italian.
  - Searchable dropdowns with native script labels and recently used languages.
- **Kanglish & Romanized Input Support**: Translates and normalizes spoken romanized inputs such as `"Nanu nale college ge hogtini"` → `"ನಾನು ನಾಳೆ ಕಾಲೇಜಿಗೆ ಹೋಗುತ್ತೇನೆ."` or `"Nanage swalpa help beku"` → `"I need a little help."`, including code-mixed sentences and common regional spelling variations.
- **Context-Aware & Tone Control**:
  - **Context modes**: Auto, General, Academic, Business, Casual conversation.
  - **Tone options**: Natural, Formal, Casual, Professional.
- **Optional Alternative Translations**: Discreet `"Show alternatives"` toggle returning up to 2 distinct phrasings when helpful.
- **Copy, Clear & Smart Swap**: Intelligent swap handles `Auto Detect` using the detected source language and checks local cache before making new API requests.
- **Local History & Favorites**: Guest-only `localStorage` persistence with search, reuse, individual deletion, auto-save toggle, and independent favorites storage.
- **Browser Text-to-Speech (TTS)**: Uses the browser's Web Speech Synthesis API with explicit feedback when a target language voice is unavailable on the user's device.
- **Light & Dark Themes**: Accessible dual-theme interface with `Manrope`, `IBM Plex Mono`, and Google Noto Sans Indian script fonts.
- **Performance & Quota Efficiency**: Normalized translation caching (`24h` TTL), `AbortController` stale-request cancellation, duplicate in-flight request protection, and server-side sliding-window rate limiting.

---

## Technology Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS v4, Lucide React, Motion
- **Backend / Serverless**: Express (`server.ts` for local & Node hosting) + Vercel Serverless Functions (`api/translate.ts`, `api/health.ts`)
- **AI SDK**: `@google/genai` (server-side only)
- **Persistence**: Browser `localStorage` (no external database, no user accounts)

---

## Gemini Model & Zero-Cost Policy

- **Default Model**: `gemini-4-hydrogen` (configurable via `GEMINI_MODEL` environment variable)
- **Zero-Cost Safeguards**:
  - Paid-only models (such as `gemini-4-carbon`, `gemini-4-neon`, `gemini-4-argon`, and media generation models) are blocked by server-side validation (`isModelAllowedOnFreeTier`).
  - No billing is enabled or assumed; quota exhaustion (`429` / `RESOURCE_EXHAUSTED`) surfaces a clear message asking the user to retry later rather than looping retries.
  - Structured JSON output (`responseMimeType: "application/json"` with `responseSchema`) returns detection and translation in one API call.

---

## Architecture Summary

```text
├── api/
│   ├── health.ts               # Vercel GET /api/health endpoint
│   └── translate.ts            # Vercel POST /api/translate endpoint
├── server/
│   ├── rateLimiter.ts          # Sliding-window IP rate limiter (25 req/min)
│   └── translationService.ts   # Server-side @google/genai client & prompt boundaries
├── src/
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── LanguageSelector.tsx
│   │   ├── SavedListView.tsx   # Lazy-loaded History & Favorites view
│   │   ├── SegmentedControl.tsx
│   │   └── TranslatorWorkspace.tsx
│   ├── data/languages.ts       # Centralized 24-language catalog & Kanglish samples
│   ├── hooks/useSpeechSynthesis.ts
│   ├── services/translateApi.ts
│   ├── types/translation.ts
│   └── utils/
│       ├── storage.ts          # localStorage history, favorites, prefs, TTL cache
│       └── validation.ts       # Shared request validation & response sanitization
├── tests/
│   └── translation.test.ts     # Automated validation, cache, rate-limit & guard tests
├── server.ts                   # Express + Vite dev/prod entry point
├── vercel.json                 # Vercel SPA + /api routing config
└── .env.example                # Environment variable template
```

---

## Setup & Running Locally

1. **Create a Gemini API Key**:
   - Visit [Google AI Studio](https://aistudio.google.com/apikey) and create a free-tier API key.
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Configure environment variables**:
   - Copy `.env.example` to `.env` (never commit `.env` to Git):
     ```bash
     cp .env.example .env
     ```
   - Set `GEMINI_API_KEY` in `.env`. Optionally set `GEMINI_MODEL` (defaults to `gemini-4-hydrogen`; if using a standard public Gemini Developer API key on Vercel, verify free-tier model availability in Google AI Studio documentation and configure `GEMINI_MODEL` accordingly).
4. **Run the development server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000`.
5. **Run unit tests and type checks**:
   ```bash
   npm test
   npm run lint
   ```
6. **Build for production**:
   ```bash
   npm run build
   npm start
   ```

---

## Vercel Deployment Guide

1. Push this repository to GitHub (confirm `.env` is excluded via `.gitignore`).
2. Import the repository in [Vercel](https://vercel.com/).
3. Framework preset: **Vite** (`buildCommand`: `npm run build`, `outputDirectory`: `dist`).
4. Add Environment Variables in **Project Settings → Environment Variables**:
   - `GEMINI_API_KEY`: Your Google AI Studio Gemini API key
   - `GEMINI_MODEL`: `gemini-4-hydrogen` (or your verified free-tier Gemini text model identifier)
5. Deploy. Vercel automatically serves `dist/` for the React SPA and compiles `api/translate.ts` and `api/health.ts` as Node.js serverless functions.
6. Verify deployment:
   - Check `GET /api/health` returns `{ "ok": true, "configured": true, ... }`.
   - Test a translation request (e.g., `"Nanu nale college ge hogtini"` → Kannada).
7. **Troubleshooting**:
   - `503 MISSING_API_KEY`: Verify `GEMINI_API_KEY` is saved in Vercel Environment Variables and redeploy.
   - `503 MODEL_CONFIG_ERROR`: Verify `GEMINI_MODEL` matches an active free-tier model available to your API key.
   - `429 QUOTA_EXHAUSTED`: Free-tier RPM/TPM limits were reached; wait and retry.

### Vercel Free-Tier Limitations

- Serverless function execution timeouts apply on Hobby plans (keep inputs within the 5,000-character limit).
- In-memory rate limiting (`server/rateLimiter.ts`) is per warm serverless instance rather than globally distributed across regions (appropriate for zero-cost, no-database deployments).

---

## Security & Privacy

- `GEMINI_API_KEY` is read strictly on the server via `process.env.GEMINI_API_KEY` and never included in client bundles or `localStorage`.
- User input is validated for length (`<= 5,000` chars), type, and language allowlists, and wrapped in `<source_text>` data boundaries with explicit prompt-injection guard instructions.
- Translation contents are not logged or stored on the server.
- Submitted text is transmitted to the Google Gemini API for translation; history and favorites remain strictly in the user's browser `localStorage`.

---

## Known Limitations

- **Voice Availability**: Browser Web Speech Synthesis voices vary by OS and browser; some Indian languages may lack an installed system voice on certain devices.
- **Language Coverage**: Only the 24 languages configured in `src/data/languages.ts` are exposed until additional languages are individually verified.
- **No Offline Translation**: Translation requires network connectivity to `/api/translate` and the Gemini API (aside from locally cached repeat queries).

---

## Future Improvements

- Expanded verified regional Indian languages (Konkani, Manipuri, Sindhi, Kashmiri) after quality verification.
- Optional glossary/term pinning for domain-specific academic or technical vocabulary.
- Keyboard-accessible pronunciation / transliteration phonetic guide alongside native script output.
