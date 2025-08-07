# 🚀 CI/CD and Deployment

This guide explains how EdgePicks automates testing, deployment, and environment validation using GitHub Actions, Vercel, and Codex-driven prompts.

---

## 🧱 CI/CD Stack

- **GitHub Actions** — Runs tests and builds on each pull request
- **Vercel** — Hosts the frontend (`/`) and backend (API routes)
- **Codex Prompting** — All logic is authored via natural language then committed by GPT-4o to structured branches

---

## 🔄 Workflow Overview

Every commit to `main` triggers:

1. **TypeScript validation**  
   `npx tsc --noEmit`

2. **Unit tests**  
   `npm test` (especially `runAgentsApi.test.ts`, etc.)

3. **Build and Previews**  
   `npm run build`  
   *(must pass for Vercel to deploy)*

4. **Vercel Deployment**  
   `vercel --prebuilt` (token required)

---

## 🔐 Environment Validation

Before any build:

- `validateEnv.ts` runs Zod schema checks
- Ensures **no missing or malformed env vars**
- No `.env` file is used — this is **CI-safe** and **server-verifiable**

Required:

GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
SUPABASE_KEY
SUPABASE_URL
NEXTAUTH_SECRET
NEXTAUTH_URL
SPORTS_API_KEY

yaml
Copy
Edit

---

## 📦 Vercel Deployment

Once tests pass:

```bash
vercel --prebuilt
Must be authenticated with vercel login
You may set the token via VERCEL_TOKEN env var if needed.

The deployment serves:

/index.tsx — landing page (Matchup form, live insights, node graph)

/api/run-agents — flow orchestrator (with logging, metrics)

/dashboard.tsx — internal ops dashboard

🤖 Codex Deployment Prompts
All deployment-related PRs follow this commit flow:

codex/enable-full-bettor-flow-with-animations

codex/fix-jsx-lint-apostrophe

codex/implement-dynamic-ai-agent-visualization

etc.

These branches include agent metrics, error dimming, leaderboard logs, and form-session integration.

🧠 Pro Tips
Use vercel --prebuilt for speed — it skips bundling unless changed

Add scripts/validateEnv.ts to all local runs

Never store secrets in .env locally — instead, pass vars via CLI or CI runner

Test agent fallback behavior by triggering error badges from AgentStatusPanel

For additional help, see:
🔗 Environment Variables
🔗 Prediction Flow Architecture