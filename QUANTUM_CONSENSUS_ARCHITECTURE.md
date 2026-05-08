# 📊 Quantum Consensus: Detailed Architecture & Data Flow

This diagram visualizes the end-to-end lifecycle of a prompt in the system, from the moment a user clicks "Submit" to the final consensus storage.

```text
================================================================================================
                                USER INTERFACE (React + Vite)
================================================================================================
       [ Dashboard.tsx ] <───> [ RunDetails.tsx ] <───> [ Telemetry.tsx ]
              │                      │                        │
              │  (1) Submit Prompt   │ (10) Poll Status       │ (11) View Traces
              └──────────┬───────────┴──────────┬─────────────┴───────────┘
                         │                      │
                         ▼                      ▼
================================================================================================
                                BACKEND SERVER (Express API)
================================================================================================
              [ server.ts ] ───> [ api.ts ] ───> [ db/setup.ts ]
                         │                      │
         ┌───────────────┴──────────────────────┴───────────────┐
         │                                                      │
    [ POST /api/runs ]        [ PATCH /api/runs/:id ]      [ GET /api/runs/:id ]
    (Create Run Entry)        (Update Status/Result)       (Fetch Traces/Contradictions)
         │                               ^                      ^
         │           (2) Init            │          (9) Save    │
         └───────────────┬───────────────┴──────────────┬───────┘
                         │                              │
                         ▼                              │
================================================================================================
                            AI ORCHESTRATOR (orchestrator.ts)
================================================================================================
                         [ runOrchestration() ]
                                   │
         ┌─────────────────────────┴─────────────────────────┐
         │                                                   │
   (3) REASONING PHASE                                (8) JUDGMENT PHASE
   ┌───────────────────┐                              ┌────────────────────┐
   │ [ Agent Alpha ]   │                              │    [ Judge ]       │
   │ (Optimist)        │                              │ (Synthesizer)      │
   └─────────┬─────────┘                              └─────────┬──────────┘
             │                                                  │
   (4) REASONING PHASE                                (7) VERIFICATION PHASE
   ┌───────────────────┐                              ┌────────────────────┐
   │ [ Agent Beta  ]   │ <──────────────────────────> │   [ Verifier ]     │
   │ (Skeptic)         │                              │ (Logic Check)      │
   └─────────┬─────────┘                              └─────────┬──────────┘
             │                                                  │
             └───────────────────┬──────────────────────────────┘
                                 │
             (5) Log Traces      │      (6) Detect Contradictions
             [ fetch(/traces) ]  │      [ fetch(/contradictions) ]
                                 │
                                 ▼
================================================================================================
                                DATABASE (SQLite)
================================================================================================
    [ runs ]                     [ trace_logs ]              [ contradictions ]
    ────────                     ──────────────              ────────────────
    - id (PK)                    - id (PK)                   - id (PK)
    - prompt                     - run_id (FK)               - run_id (FK)
    - status                     - agent_role                - claim
    - result_summary             - content                   - description
    - final_confidence           - confidence                - severity
================================================================================================

------------------------------------------------------------------------------------------------
SEQUENCE KEY:
------------------------------------------------------------------------------------------------
1.  USER: Inputs prompt in Dashboard.
2.  SERVER: api.ts creates a record in 'runs' table with status 'PENDING'.
3.  ORCHESTRATOR: Starts Alpha Agent (Gemini Flash) -> Returns optimistic reasoning.
4.  ORCHESTRATOR: Starts Beta Agent (Gemini Flash) -> Returns critical reasoning.
5.  ORCHESTRATOR: Saves reasoning steps into 'trace_logs' via API.
6.  ORCHESTRATOR: Verifier (Gemini Flash) compares Alpha & Beta -> Finds contradictions.
7.  ORCHESTRATOR: Saves contradictions into 'contradictions' table.
8.  ORCHESTRATOR: Judge (Gemini Pro) synthesizes the final consensus from all logs.
9.  ORCHESTRATOR: Final result & confidence saved to 'runs' table; status -> 'COMPLETED'.
10. UI: Automatically refreshes to show the Judge's final verdict.
11. TELEMETRY: Displays the step-by-step reasoning tree for transparency.
------------------------------------------------------------------------------------------------
```
