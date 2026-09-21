# Project v1 — capstone

One agentic system, grown block by block out of the active-track code, built on the
**work app's domain** (its real entities, not a toy "research assistant").
Supersedes the LEARNING-PLAN capstone and absorbs both mini-projects:

- 🔀 RAG Chatbot over documents → retrieval, deploy and README land here.
- 🔀 Multi-Agent Research Assistant → supervisor, agents and the front end land here.

Rule: the patterns get built in the module folders first (`03-langgraph/`, `04-agui/`, …),
and then moved here. Same repo rules apply: the exercise and project logic is Snehasis's to write.

## Growth plan per block

| Block | Dates | What v1 gains |
|---|---|---|
| 1 Durable state ✅ | Sep 5–21 | PostgresSaver wiring (`02-rag-memory/_pg.ts` pattern). `thread_id` = chat session id. Known risk to carry over: concurrent sends on the same thread race (see `09-thread-isolation.ts`). |
| 2 Composition | Sep 22–Oct 2 | **The first code in `capstone/`.** 4.2: agents as subgraphs with explicit parent↔child key mapping. 4.3: three agents from the work app's real entities + a supervisor routing between them. |
| 3 Reasoning | ~Oct 3–9 | 4.4: plan-and-execute for the multi-step path. 4.5: reflection node before the HITL approval. Plus the note on when each beats plain ReAct. |
| 4 Memory + streaming | ~Oct 10–16 | 4.6: a Store for one cross-session fact, next to the checkpointer. 4.1: the supervisor run streamed over AG-UI to a minimal front end. |
| **Project v1** | ~Oct 17–23 | Brought to "done" (checklist below): retention sweeper, 20-case eval set, design doc. **Not a polish phase.** |
| 5 A2A | ~Oct 24–30 | One agent pulled out of v1 into a separate A2A server. Write down what changed and what broke. |
| Project track | Nov → | 2.4b Elastic hybrid retrieval → MCP tools (M.2–M.4) → widgets (W.1–W.3) → evals (LangSmith + RAGAS) + reliability → deploy → CCA-F prep. |

Agents (fill in during 4.3, using the work app's entities):

1. _TBD_
2. _TBD_
3. _TBD_

## v1 definition of done

- [ ] Three agents, each a subgraph with explicit state mapping to the parent
- [ ] Supervisor routes between them; routing decision visible in state/trace
- [ ] Plan-and-execute on the multi-step path
- [ ] Reflection node before the HITL approval
- [ ] HITL `interrupt()` survives a process restart and resumes with `Command({ resume })`
- [ ] PostgresSaver checkpointer; `thread_id` = chat session id
- [ ] Retention sweeper: deletes threads past 30 days; paused (interrupted) threads have a stated policy
- [ ] Same-thread concurrent sends: either serialized or a documented limit
- [ ] Store holds at least one cross-session fact, separate from the checkpointer
- [ ] Minimal AG-UI front end (single static HTML, `EventSource`) streams a supervisor run and handles the approval
- [ ] 20-case eval set that runs with one command and prints pass/fail
- [ ] Design doc: decisions, rejected alternatives (incl. patterns built but rejected), cost/latency notes
- [ ] Runs end to end from a clean clone (`docker compose up` + one npm script)
- [ ] README: what it does, how to run it, architecture sketch
- [ ] Every decision explainable: the 3 interview questions answered for the system as a whole
