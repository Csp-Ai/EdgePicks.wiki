# 🚀 Developer Onboarding

Welcome to the EdgePicks AI Platform! This guide helps you get up and running as a contributor. Whether you’re working on agents, dashboards, or infrastructure, this checklist sets the foundation.

---

## 🧰 Prerequisites

Before cloning the repo, install:

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/)
- [Git](https://git-scm.com/)
- [Vercel CLI](https://vercel.com/docs/cli) *(for deployment preview)*

Optional (for local DB testing):
- [Supabase CLI](https://supabase.com/docs/guides/cli)

---

## 🧪 Local Setup

Clone the repo:

```bash
git clone https://github.com/Csp-Ai/EdgePicks.git
cd EdgePicks
npm install
Run tests:

bash
Copy
Edit
npm test
Build and preview:

bash
Copy
Edit
GOOGLE_CLIENT_ID=1 \
GOOGLE_CLIENT_SECRET=1 \
SUPABASE_KEY=1 \
SUPABASE_URL=http://localhost \
NEXTAUTH_SECRET=1 \
NEXTAUTH_URL=http://localhost \
SPORTS_API_KEY=1 \
npm run build && npm run start
🌐 Environment Variables
Define values using validateEnv.ts. All env vars are type-checked using Zod and must be valid at build time. There is no dotenv fallback.

GOOGLE_CLIENT_ID

GOOGLE_CLIENT_SECRET

SUPABASE_KEY

SUPABASE_URL

NEXTAUTH_SECRET

NEXTAUTH_URL

SPORTS_API_KEY

🧪 Testing Commands
Unit tests: npm test

TypeScript check: npx tsc --noEmit

Vercel prebuild: vercel --prebuilt (must be logged in)

🧠 Codex Contributions
All changes follow the Codex Prompt workflow. New tasks should be described clearly, then executed via AI-generated branches and commits.

Write clear intent in Codex task UI

Allow Codex to generate a PR

Review and merge after test pass

🔁 Live Dev Tips
Use pages/index.tsx to test landing flows

Inspect AgentNodeGraph.tsx, MatchupInputForm.tsx, and AgentStatusPanel.tsx for live state behavior

SSE streams pipe predictions and agent statuses to the dashboard in real time

🧭 Where to Start
UI Components Guide

Prediction Flow Architecture

Agent System Overview

Happy building 🛠️