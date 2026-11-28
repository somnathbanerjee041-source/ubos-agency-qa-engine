# UBOS — Agency Brief-to-Delivery QA & Revision Engine (Phase 1 MVP)

**Homingo Hack Days | Track: Agents | Problem Statement: A2 — The full-stack AI firm**

UBOS is an evidence-backed Quality Assurance and revision engine that helps small digital agencies verify video scripts and content drafts against client briefs and brand guidelines before delivery.

## 1. Who It Is For, What It Does & What "Finished" Looks Like
- **Who It Is For:** Small digital, content, and social media agencies managing creative writers, editors, and client deliveries.
- **One Core Task:** Runs deterministic checks and semantic compliance verification on briefs and time-coded scripts, generating an editor-ready revision checklist with mandatory Human-in-the-Loop approval.
- **What "Finished" Looks Like:** A working browser prototype with testable scenarios (`TEST 1`, `TEST 2`, `TEST 3`), Layer 3 audit trail logging, and human approval or revision controls.

## 2. How to Install
1. Clone or download this public repository (`ubos-agency-qa-engine`).
2. Keep local environment/API secrets out of source control (refer to `.env.example` and `.gitignore`).
3. Obtain a Google Gemini API key from Google AI Studio if running Live Gemini mode (the app also includes internal test modes and browser `sessionStorage` key handling).

## 3. How to Run
1. Open the project/app in a browser (via Google AI Studio preview or local dev/build setup using `index.html` and project files).
2. Enter a Gemini API key in the session input if using Live Gemini mode, or select a test scenario/mode.
3. Run the UBOS QA audit, review the findings and revision checklist, and click the Human-in-the-Loop approval/revision action to record the outcome in the audit trail.

## Setup & Run
1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Configure environment variables:**
   Copy `.env.example` to `.env` and replace the placeholder value with your key (never commit `.env` or real API keys):
   ```bash
   cp .env.example .env
   ```
   In `.env`, set:
   - `GEMINI_API_KEY` — your Gemini API key (required for Live Gemini mode)
   - `APP_URL` — optional locally (injected automatically by AI Studio at runtime)
3. **Start the local server:**
   ```bash
   npm run dev
   ```
   This runs `tsx server.ts` and serves the app at `http://localhost:3000`.
   For a production build, run `npm run build` followed by `npm run preview` (or `npm start`). Run `npm run lint` to type-check with `tsc --noEmit`.
4. **AI Studio & Live Gemini note:**
   In Google AI Studio, configure `GEMINI_API_KEY` in **Settings > Secrets**. In the current server-proxy build, Live Gemini mode reads `GEMINI_API_KEY` server-side only (from `.env` locally or Secrets in AI Studio) rather than from a browser session input; Layer 1 checks and Internal Test Mode still work without a key.

## 4. AI Tools, Models & Libraries Used
- **AI Model:** Google Gemini (`gemini-2.5-flash`).
- **AI Tools & Assistants:** Google AI Studio and Gemini.
- **Tech Stack & Files:** HTML5 (`index.html`), TypeScript/JavaScript (`src`, `tsconfig.json`), Vite (`vite.config.ts`), `package.json`, and `metadata.json`.

## 5. What We Would Add Next
- Direct video/audio timeline inspection for editors and automated multi-channel brief ingestion.
- Backend proxy/authentication and team role permissions for multi-user agency workspaces.
- Webhook/workflow integrations (such as Slack, Notion, or drive sync) with human approval gates.
