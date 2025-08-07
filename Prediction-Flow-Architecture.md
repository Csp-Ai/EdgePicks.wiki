# 🔁 Prediction Flow Architecture

The prediction system in EdgePicks is flow-based, meaning each user input triggers a defined sequence of AI agent evaluations. This allows for scalable, dynamic prediction logic that’s explainable and modular.

---

## 🔣 Flow Input Schema

Each prediction flow begins with user-defined inputs submitted via the `MatchupInputForm`.

```ts
type MatchupInput = {
  homeTeam: string;
  awayTeam: string;
  week: number;
  sessionId: string;
};
This input is sent to /api/run-agents, which triggers the flow engine.

🧩 Flow Components
runFlow.ts governs prediction execution. A flow consists of:

Agent Set: Which agents to run (e.g. injuryScout, lineWatcher)

Execution Order: Parallel or sequential

Score Weighting: How individual agent scores impact the overall pick

Streaming Interface: Server-sent events communicate live updates to the frontend

📤 Output Events
Each agent emits real-time events during execution:

ts
Copy
Edit
{
  agent: "statCruncher",
  sessionId: "abc123",
  status: "completed",
  confidence: 0.88,
  weightedScore: 12.1,
  durationMs: 342
}
These are streamed via the text/event-stream response from run-agents.ts to power live dashboards.

🔧 Endpoint Reference
POST /api/run-agents
Starts the flow and streams live agent events
Content-Type: application/json

Streamed Response:
Content-Type: text/event-stream
Consumers listen for data: payloads per event.

🔄 Retry & Error Handling
Agents that fail emit status: "errored" events

Users can re-run failed agents via the UI (AgentStatusPanel)

Retry logic is isolated per agent; full reruns not required

📁 Key Files
/pages/api/run-agents.ts — SSE API logic

/lib/flow/runFlow.ts — Orchestration engine

/components/MatchupInputForm.tsx — User input interface

/components/AgentStatusPanel.tsx — Re-run UI and state monitor