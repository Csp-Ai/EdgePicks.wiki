# 🛣️ Roadmap and Tasks

This page tracks the high-level roadmap, recent agent system merges, and upcoming engineering tasks for the EdgePicks platform.

---

## ✅ Recently Shipped

### 🧠 Agent Logs Modal & Inline Debugging
**Codex Prompt Summary:**  
Introduced a new observability feature for debugging agent runs and tracking failures in real time.

**Highlights:**
- `AgentLogsModal.tsx`: Fetches logs per session, displays tabs for:
  - Raw Output
  - Score Breakdown
  - Error Traces
  - “Copy Logs” button
- `AgentStatusPanel.tsx`: Clicking an agent name or error badge opens the modal
- `/api/logs`: New logs endpoint to retrieve session logs
- `runFlow.ts`: Logs are persisted per-agent, including error stack traces
- Inline error context now streamed to the dashboard in real time

**Tested with:**
```bash
GOOGLE_CLIENT_ID=1 GOOGLE_CLIENT_SECRET=1 \
SUPABASE_KEY=1 SUPABASE_URL=http://localhost \
NEXTAUTH_SECRET=1 NEXTAUTH_URL=http://localhost \
SPORTS_API_KEY=1 npm run build && npm test
🧩 Current Focus
Area	Description	Lead
🔧 Observability	Visualize agent chains, show flow graphs, isolate noisy agents	Csp-Ai
🧪 Agent Testing	Add CI checks for agent outputs and regression failures	In progress
🌐 Multi-sport	Extend run-agents logic to support NBA/NCAA with plug-and-play flows	Drafting
📊 Dashboard	Animate matchups, add node-based view of active agents	In progress
📥 Manual Entry	Support manual stat overrides + UI logging for user inputs	Planned

📅 Planned Upgrades
 Add AgentNodeGraph with animated links and real-time pulse indicators

 Export logs from modal as .json or .txt

 Store agent benchmarks and accuracy per week in Supabase

 Integrate guardianAgent results into leaderboard confidence weighting

 Create a FlowBuilder to visualize how each agent was orchestrated per run

📌 GitHub Project Link
Track issues and PRs directly in Projects → Agent Orchestration

For previous merges and changelogs, see:
🔗 CI/CD and Deployment
🔗 Agent System Overview