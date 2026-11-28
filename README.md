# UBOS — Agency Brief-to-Delivery QA & Revision Engine (Phase 1 MVP)

**Homingo Hack Days | Track: Agents | Problem Statement: A2 — The full-stack AI firm**

UBOS is an evidence-backed Quality Assurance and revision engine that helps small digital agencies verify video scripts and content drafts against client briefs and brand guidelines before delivery.

## 1. Who It Is For, What It Does & What "Finished" Looks Like
- **Who It Is For:** Small digital, content, and social media agencies managing creative writers, editors, and client deliveries.
- **One Core Task:** Runs deterministic checks and semantic compliance verification on briefs and time-coded scripts, generating an editor-ready revision checklist with mandatory Human-in-the-Loop approval.
- **What "Finished" Looks Like:** A working browser prototype with testable scenarios (`TEST 1`, `TEST 2`, `TEST 3`), Layer 3 audit trail logging, and human approval or revision controls.

## 2. How to Install
1. Clone or download this public repository (`ubos-agency-qa-engine`) and install dependencies with `npm install`.
2. Obtain a Google Gemini API key from Google AI Studio if you want to run **Live Gemini** mode (optional — the built-in `TEST 1`, `TEST 2`, and `TEST 3` internal test modes work without an API key).
3. Never commit `.env` or real API keys to source control (refer to `.env.example` and `.gitignore`).

## 3. Setup & Run
1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Configure environment variables (local):**
   Copy `.env.example` to `.env` and set `GEMINI_API_KEY` to your Gemini API key (`APP_URL` is optional locally and injected automatically in AI Studio):
   ```bash
   cp .env.example .env
   ```
   *In Google AI Studio:* add `GEMINI_API_KEY` in **Settings > Secrets** instead of creating a local `.env` file. The key is read server-side only by `server.ts` and never sent to the browser.
3. **Start the app:**
   ```bash
   npm run dev
   ```
   Opens the dev server (`tsx server.ts`) at `http://localhost:3000`.
   - **Production build & run:** `npm run build`, then `npm run preview` (or `npm start`)
   - **Type-check:** `npm run lint`
4. **Run an audit:**
   Open `http://localhost:3000`, run a QA audit in **Live Gemini** mode (requires `GEMINI_API_KEY`) or run the built-in `TEST 1` / `TEST 2` / `TEST 3` scenarios in Internal Test Mode (no API key required). Review the findings and revision checklist, then click the Human-in-the-Loop approval or revision action to record the outcome in the audit trail.

## 4. AI Tools, Models & Libraries Used
- **AI Model:** Google Gemini `gemini-2.5-flash` (configured in `server.ts` via `@google/genai`, with automatic `gemini-3.1-flash-lite` compatibility fallback if `gemini-2.5-flash` returns 404).
- **AI Tools & Platforms:** Google AI Studio and Gemini API.
- **Tech Stack & Key Files:** HTML5 + vanilla JavaScript + Tailwind CSS (`index.html`), Express + TypeScript/`tsx` server proxy (`server.ts`), `@google/genai`, `dotenv`, Vite (`vite.config.ts`), `tsconfig.json`, `package.json`, and `metadata.json`.

## 5. What We Would Add Next
- Direct video/audio timeline inspection for editors and automated multi-channel brief ingestion.
- User authentication and team role permissions for multi-user agency workspaces.
- Webhook/workflow integrations (such as Slack, Notion, or Drive sync) with human approval gates.
