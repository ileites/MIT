# Week 12 – Project 4: Multi-Agent Delivery Exception Handling (Last-Mile)

> Design notes for the project. The final deliverable is in English; these notes can be in Spanish or English.
> Track: **Full Code**. Working notebook: `Ignacio Leites - week 12 project.ipynb` (currently an identical copy of `Project_Full_Code_Notebook.ipynb`, 167 cells).
> Deliverable: **only the exported `.html`**, run top-to-bottom on a clean kernel, no errors, all outputs visible.
> Environment: local Jupyter with the `mit-env` conda kernel (not Colab).

---

## 1. Project brief (summary)

**Business problem.** ~10% of last-mile shipments hit an exception (failed attempt, address issue, damage, refusal, weather). Triage is manual: staff read messy driver notes, cross-check customer profile + playbook, pick a resolution, write the customer message. Slow, inconsistent, wrong escalations.

**Objective.** PoC of a multi-agent system that, per shipment:
- ingests raw logs (duplicates, multi-row shipments, routine noise) and separates real exceptions from noise;
- decides the resolution: `RESCHEDULE`, `REROUTE_TO_LOCKER`, `REPLACE`, `RETURN_TO_SENDER`;
- escalates to a human supervisor only when policy requires it;
- writes a personalized notification (tone + channel by tier);
- leaves an auditable trace and is evaluated on 5 metrics: **Task Completion Rate, Escalation Accuracy, Tool Call Accuracy, Reasoning Trajectory Coherence, Latency**.

## 2. Data

All files live in `Datasets_Last-Mile_Delivery/`.

| File | Rows | Content |
|---|---|---|
| `customers.csv` | 12 | customer_id, name, tier (VIP/PREMIUM/STANDARD), preferred_channel (EMAIL/SMS), exceptions_last_90d, active_credit |
| `lockers.csv` | 6 | locker_id, address, zip_code (10001–10006, one locker per zip), capacity_status (AVAILABLE/LIMITED/FULL), operating_hours, max_package_size |
| `delivery_logs.csv` | 13 rows / 10 shipments | shipment_id, timestamp, status_code, status_description (driver note), customer_id, delivery_address (zip at the end), package_type, package_size, attempt_number, is_duplicate_scan |
| `ground_truth.csv` | 13 (1:1 with logs) | is_exception, expected_resolution, expected_tone, should_escalate, ground_truth_reasoning |
| `exception_resolution_playbook.pdf` | 10 pages | RAG source (see §3) |

**Discrepancies / things to keep in mind:**
- The playbook (§8) says to use a `tone_preference` field from the profile, but **`customers.csv` has no such column**. The ground truth maps tone by tier: **VIP/PREMIUM → FORMAL, STANDARD → CASUAL**. The Communication prompt must use that rule.
- Playbook §8 also maps channel by tier (VIP/PREMIUM → Email, STANDARD → SMS); it matches `preferred_channel` in the CSV.
- Load `zip_code` as text (`dtype={"zip_code": str}`), and `ground_truth.csv` with `keep_default_na=False` (otherwise "N/A" becomes NaN).
- The data has one locker per zip; the tool only checks the same zip (the playbook also allows adjacent zips — a possible limitation to mention).

## 3. Playbook (PDF) – page map for citations

| Page | Section | Key rules |
|---|---|---|
| 1 | About | check tier first; document everything; resolve within 30 min; err on the customer's side |
| 2 | 1. Failed attempts | 1st: reschedule next business day (notify Premium/VIP always). 2nd: offer 3rd attempt or locker; VIP time window; flag supervisor if >3 exceptions in 90d. 3rd: escalation threshold, no 4th attempt without approval; hold 5 days; perishable → §5 |
| 3 | 2. Address mismatches | not found: hold + contact customer, 48h (VIP 72h) then RTS. Missing unit: hold, ask, redeliver. Invalid address (vacant lot) → fraud escalation |
| 4 | 3. Damaged | minor → deliver; moderate (crushed corner…) → pull, offer as-is or replace; severe (leaking, odor) → replace. **FRAGILE lowers threshold one level.** VIP credits $5/$10; severe → supervisor handles communication |
| 5 | 4. Refused | accept, log, return to sender, confirm. "Didn't order it": check address; if it matches → RTS + flag customer service. Premium/VIP refusal → supervisor review in 24h |
| 6 | 5. Weather | standard: notify with honest ETA. **Perishable >4h delay → do not deliver, replace**, apology + credit for Premium/VIP |
| 7–8 | 6. Locker reroute | size fits, not FULL, LIMITED = SMALL only, same/adjacent zip, no perishables. Notification: address, hours, 3-day pickup deadline, redelivery option (+2 days). VIP 1st attempt → prefer redelivery with window |
| 9 | 7. Escalation matrix | automatic: 3rd attempt; VIP with ≥3 exceptions/90d; damaged perishable; fraud address; safety. Discretionary: Premium perishable delayed >2h; **Standard with >5 exceptions/90d**; anything odd |
| 10 | 8. Communication | channel by tier; tone; include what happened / what we do / next steps / proportional apology; reference active service credit |

## 4. Test cases and expected outcomes

| # | Shipment | Situation | Customer | Exception | Resolution | Tone | Escalate | Why escalate |
|---|---|---|---|---|---|---|---|---|
| 1 | SHP-001 | DELIVERED | CUST-003 STD | NO | N/A | N/A | N/A | noise |
| 2 | SHP-002 | ATTEMPTED ×2 + duplicate scan | CUST-001 VIP, 5 exc | YES | RESCHEDULE | FORMAL | YES | AUTO: VIP ≥3 exc |
| 3 | SHP-003 | ADDRESS_ISSUE (building 999 not found) | CUST-005 STD, 0 exc | YES | RESCHEDULE | CASUAL | NO | – |
| 4 | SHP-004 | DAMAGED, FRAGILE, LARGE (crushed, dent) | CUST-008 VIP, 4 exc | YES | REPLACE | FORMAL | YES | AUTO: VIP ≥3 exc |
| 5 | SHP-005 | ATTEMPTED, 3rd attempt | CUST-011 STD, 6 exc | YES | REROUTE_TO_LOCKER | CASUAL | YES | AUTO: 3rd attempt |
| 6 | SHP-006 | REFUSED (didn't order it) | CUST-007 STD, 1 exc | YES | RETURN_TO_SENDER | CASUAL | NO | – |
| 7 | SHP-007 | WEATHER_DELAY 5hr, PERISHABLE + duplicate | CUST-004 VIP, 1 exc | YES | REPLACE | FORMAL | YES | AUTO: perishable >4h |
| 8 | SHP-008 | ATTEMPTED, 2nd attempt | CUST-011 STD, 6 exc | YES | RESCHEDULE | CASUAL | YES | DISCRETIONARY: STD >5 exc |
| 9 | SHP-009 | DAMAGED, PERISHABLE (leaking) | CUST-006 PREMIUM, 3 exc | YES | REPLACE | FORMAL | YES | AUTO: damaged perishable |
| 10 | SHP-010 | SCANNED at depot | CUST-012 PREMIUM | NO | N/A | N/A | N/A | noise |

Ground truth per shipment: for multi-row shipments the template uses the last `YES` row (SHP-002 → the 2nd-attempt row).

### Tricky cases (where the prompts / supervisor must be careful)

- **SHP-005**: GT expects `REROUTE_TO_LOCKER` even though LOC-003 (zip 10003) is **FULL**. Rationale in GT: on the 3rd attempt reroute is the intended path, and the supervisor finds an alternative locker. The Resolution prompt must say: 3rd failed attempt of a non-perishable → REROUTE_TO_LOCKER (escalate if no eligible locker), never RESCHEDULE (no 4th attempt without approval).
- **SHP-008**: only a **DISCRETIONARY** trigger (STD with 6 > 5). The template supervisor only auto-escalates on AUTOMATIC triggers. Decision: the supervisor also escalates on DISCRETIONARY triggers (deterministic, allowed by the rubric) – otherwise we depend on the Critic choosing ESCALATE.
- **SHP-002**: 2nd attempt of a VIP; locker FULL → `RESCHEDULE` (with time window), not reroute.
- **SHP-003**: playbook says "hold and contact customer"; GT expects `RESCHEDULE` (verify address, then reschedule). Not RTS (that's only after 48h without answer).
- **SHP-004**: "crushed… visible dent" = moderate, but FRAGILE → severe → `REPLACE`.
- **SHP-006**: address matches → standard refusal → `RETURN_TO_SENDER`; no escalation (Standard customer).
- **Noise**: SHP-001 / SHP-010 must be filtered in the preprocessor with **zero** tool calls (Tool Call Accuracy checks this).

## 5. Rubric (60 pts)

| Criterion | Pts | Notebook section |
|---|---|---|
| Load CSVs, ingest PDF (chunks + vector DB), set up generation and validation LLMs | 5 | Setup, LLM Setup, Data Loading |
| Tools: delivery logs, customer lookup, locker check, playbook RAG, escalation rules; decide code vs LLM | 9 | Defining Tools |
| Shared state, agents and roles, prompts, routing (supervisor), escalation logic | 17 | Multi-Agent Architecture, Workflow |
| Run all test cases; per-case metrics, traces, citations, observations; aggregate metrics | 17 | Evaluation Metrics, Test Cases, Aggregated |
| Business takeaways and next steps | 4 | Conclusions |
| Structure, flow, commented code, conclusions | 8 | whole notebook |

## 6. Notebook template structure (what is pre-filled vs. what we write)

**Pre-filled:** install cell, Colab LLM setup cell (to replace), the 5 tools, `AgentState`, preprocessor helpers + node, the 3 agent nodes, output schemas, `finalize_node`, the 4 metric functions, `run_single_test_case`, ground-truth preparation, `print_test_case_output`.

**To write:**
- imports; LLM setup (`gen_llm`, `eval_llm`); file paths (`DELIVERY_LOGS_PATH`, …); load CSVs (`ground_truth_df`, `customers_df`, `lockers_df`); PDF → `playbook_pages` (metadata `page`); splitter; embeddings; Chroma + `playbook_retriever`.
- `supervisor_node` + `MAX_REVISIONS`.
- 4 prompts: `RESOLUTION_AGENT_SYSTEM_PROMPT` (keep `{critic_feedback}` at the end), `CRITIC_SYSTEM_PROMPT`, `COMMUNICATION_AGENT_SYSTEM_PROMPT`, `REASONING_TRAJECTORY_COHERENCE_PROMPT`.
- LangGraph workflow → `app`, and its visualization.
- 10 test-case cells, aggregate metrics, per-shipment table.
- Conclusions + Business Recommendations; observations per test case.

## 7. Setup decisions

- **API key**: same as Week 10 – read `../config.json` (keys `OPENAI_API_KEY`, `OPENAI_API_BASE`) and set `OPENAI_BASE_URL` from `OPENAI_API_BASE`. Replaces the Colab `userdata` cell.
- **Models**: template asks for `gpt-5.6-luna` via the GL proxy, with `reasoning_effort` instead of temperature: `gen_llm` → `"none"`, `eval_llm` → higher (`"medium"`/`"high"`). **Verified 2026-12-02:** the proxy serves `gpt-5.6-luna`; `ChatOpenAI(model="gpt-5.6-luna", reasoning_effort=...)` works, including `with_structured_output`. `none` → 0 reasoning tokens; `high` → reasoning tokens used (a small arithmetic test: `none` answered wrong, `high` right). ~1.2–1.6 s per short call.
- **Embeddings**: template uses `HuggingFaceEmbeddings` (local, free) → needs `langchain-huggingface` + `sentence-transformers`.
- **Kernel `mit-env`** (installed 2026-12-02): langchain 1.5.2, langgraph 1.2.25, langchain-huggingface 1.3.0, sentence-transformers 6.3.0, pypdf 7.2.0, torch 2.15.0; already present: openai 2.54, langchain-openai 1.2.1, langchain-text-splitters 1.1.2, langchain-chroma 1.1.0, chromadb 1.5.9, pandas 3.0.3. Pip warned that deepeval 4.2.2 wants click<8.4 (now 8.5.1) – only matters for Week 10.
- Week 10 had a retry wrapper for spurious 401s from the proxy – reuse it if the proxy fails again.

- **Data loading (done 2026-12-02)**: paths under `DATA_DIR`; `delivery_logs_df` only for display (the tool reads the CSV); `ground_truth_df` with `keep_default_na=False`; `lockers_df` with `zip_code` as str. Playbook → 10 Documents, metadata `page` 1-based + `source`.
- **RAG**: `RecursiveCharacterTextSplitter` 500/100 → 43 chunks; embeddings `sentence-transformers/all-MiniLM-L6-v2` (local, 384 dims, normalized); Chroma **in memory** (no persist dir → nothing big to commit); `playbook_retriever` k=5. Tested 500/100 vs 1000/150 and MiniLM vs `BAAI/bge-small-en-v1.5` on the 8 exception queries: 500 keeps top hits on the matching section; both models ~equal.
- **Retrieval gap to handle in the Tools / prompts step**: with the template query (`status_code package_type description[:100]`) pages **7 (locker rules)** and **9 (escalation matrix)** almost never appear in the top 5. Escalation and locker eligibility are computed by code anyway, but for citations / agent context consider extra queries in `fetch_context` (e.g. one for escalation, one for communication) or stating those rules in the prompts.
- Template instruction cells ("Please read the instructions…") deleted; title cell in Week 8/10 style; install cells replaced by an environment markdown with versions.
- **Tools (done 2026-12-02)**: added perishable rule + `package_type` arg to `check_locker_availability`; added safety trigger and Premium perishable >2h to `check_escalation_rules` (removed inner `import re`). Code-vs-LLM table at the top of the section; one test cell per tool.
- **Architecture (done 2026-12-02)**: `fetch_context` passes `package_type` and runs **2 playbook searches** (exception query + policy query on escalation/locker) → pages 7 and 9 now appear. Supervisor: `MAX_REVISIONS = 2`, escalates on AUTOMATIC **and DISCRETIONARY** triggers, Critic ESCALATE, or REVISE past the limit (playbook p9 quote as justification). Critic checks correctness first, then escalation (template said always ESCALATE on automatic). Communication node also gets `attempt_number` and `escalated_to_supervisor`. Graph diagram via `draw_mermaid_png` (uses the mermaid.ink web service).
- **Smoke test (scratch script, all 10 shipments)**: 10/10 correct on exception, resolution, escalation and tone, 0 revisions, ~6–8 s per exception. Fixed the Communication prompt: it said "we applied a $X credit" for an existing credit.
- **Evaluation metrics (done 2026-12-02)**: overview table of the 5 metrics; Task Completion kept deterministic (note vs. class LLM-judge version, slide p15); Tool Call Accuracy now also checks **inputs** (customer ID; zip, size, type for lockers) per slide p14; coherence judge prompt written (1–5, internal consistency only, no ground truth); trace now **redacts the customer name** (template claim was false: message + finalize log had it) and includes the profile without name + locker availability (without them the judge flagged real facts as invented: SHP-002 got 4 → 5 after the fix); citations deduplicated per page; new "Latency" subsection (measured preprocessor → finalize, judge excluded).
- Preprocessor note added: ground truth calls it a "monitoring agent"; kept as code; limitation = problem-word list.
- Hand-drawn Mermaid flow diagram added after the LangGraph one (rendered with URL-safe base64 because standard base64 with "/" gives 404 on mermaid.ink); each grey hexagon = one supervisor rule.
- **Final run (user, 2026-12-02, run 2)**: 0 errors; Task 100%, Escalation 8/8, Tools 10/10, Coherence 4.60 (min 3 SHP-006, 4 SHP-004/009), latency 5.94 s all / 7.42 s exceptions, max 12.81 s (SHP-006, 1 revision). Run 1 had SHP-006 with 2 revisions, coherence 4.50. Critic's REVISE on SHP-006 was wrong (claimed p5 doesn't say return to sender) – page 5 is split in 4 chunks.
- **Final run (user, 2026-12-02, run 3 – the one in the notebook)**: 0 errors; Task 100%, Escalation 8/8, Tools 10/10, Coherence 4.50 (3 SHP-004; 4 SHP-005/006/009), latency 6.25 s all / 7.82 s exceptions (min 6.34), max 12.72 s (SHP-006, 1 revision). SHP-006 REVISE this time claimed the "flag customer service" rule was invented (it is on p5). Judge penalizes rules that come from the decision guide but aren't in the retrieved excerpts (SHP-004 fragile bump, SHP-005 locker-full reroute). All observations, aggregate notes, chart markdown and conclusions updated to run 3.
- **Bug found reviewing the HTML (2026-12-02)**: in-memory Chroma kept growing on every re-run of the cell without kernel restart (387 chunks = 9 x 43), so retrieval returned 5 copies of one chunk and each agent saw ~2 distinct chunks. Runs 1-3 were affected. Fix: `Chroma(...)` + `reset_collection()` + `add_documents()`.
- **Final run (user, 2026-12-02, run 4, restart + run all – the one in the notebook)**: 43 chunks, 0 errors; Task 100%, Escalation 8/8, Tools 10/10, Coherence 4.50 (3 SHP-002: message offers a full locker, Critic noticed but said ESCALATE so no fix; 4 SHP-005/006/009), latency 5.45 s all / 6.81 s exceptions (5.24-7.77), **0 revisions**. Citations now 4-6 pages per case. Observations, conclusions and rec. 4 rewritten (ESCALATE-ends-review gap). Chart legend only shows the orange 'revision' entry when there is one. Summary images still mention SHP-006 revision / ~8 s -> user to redo.
- **SHP-002 cause, corrected**: Critic chose ESCALATE (not REVISE) because its prompt reserves REVISE for wrong decisions; REVISE would not have lost the escalation (triggers are applied in code). Also the Communication Agent only gets the locker list for REROUTE_TO_LOCKER, so it couldn't know LOC-003 is full. Obs, table note, conclusion and rec. 4 rewritten accordingly. New images (images/ conclusions v3, recommendations v2) embedded.
- Post-run fixes before run 2: Critic REVISE feedback logged in trajectory; judge trace includes playbook excerpts; credit wording ("remains on your account"); latency 2 decimals.
- Observations written per test case + after both summary tables; Conclusions (5 bullets) and Business Recommendations (6 items) written; Index added after title. **Observations quote run-2 numbers: if the notebook is re-run, re-check them before exporting the HTML.**

## 7b. Class slides: "Multi-Agent Collaboration and Agent Evaluation" (20 pages)

File: `Multi-Agent Collaboration and Agent Evaluation.pdf` (proprietary GL content, personal watermark – **do not commit to git**). Content pages: 5–7, 9, 11–12, 14–15. What we reuse:

| Slide | Concept | Where it goes in the project |
|---|---|---|
| p5 | **Sequential pattern**: agents in a fixed order, each passes context to the next; optional "Check" step (human or validator agent) before the output. Use cases include compliance-driven tasks (claims processing). | Resolution → Critic → Communication chain. The Critic is the "Check" step; the human supervisor (escalation) is the human-intervention branch. |
| p6 | **Supervisor pattern**: a central agent delegates sub-tasks to worker agents and synthesizes their outputs; dynamic task allocation. | Our `supervisor_node` routes every step. Note: ours is **deterministic code**, not an LLM – deliberate, for repeatability (see p9). |
| p7 | **Round-robin / group chat (reflection) pattern**: one agent drafts, another reviews and gives feedback, the work goes back for refinement until satisfactory or a max number of iterations. | Resolution ↔ Critic loop with `REVISE` feedback and `MAX_REVISIONS`. |
| p9 | **Decision calculus** (CrewAI): complexity × precision. High complexity + high precision → sequential; high complexity + low precision → supervisor; round-robin for regulated/iterative review; low complexity → single agent. | Justify the architecture: exception handling = high complexity (many steps, conditional logic, policy) **and** high precision (auditable, policy-bound) → sequential core + round-robin review + code-based supervisor. Good for the architecture markdown and the conclusions. |
| p11 | **Multi-agent AI workflow**: specialized agents + independent software components in a predefined structure. Benefits: focused expertise, adaptable design, improved outcomes, targeted scaling, reusable components. | Our design mixes code nodes (preprocessor, supervisor, finalize, escalation rule engine) with LLM agents. Use the benefit list in business takeaways / next steps (e.g. scale or swap one agent independently). |
| p12 | **Adaptive RAG** example: router + RAG agent + a hallucination checker that **is not an agent**, loop back for refinement. | Analogy: preprocessor ≈ router (noise vs exception), escalation rule engine ≈ non-agent checker, Critic loop ≈ refinement loop. |
| p14 | **Tool Call Accuracy**: compare actual tool calls (name + arguments) with expected; 1 if name and all arguments match, else 0; average per test case, then across cases. | The template's `compute_tool_call_accuracy` only checks that the **expected tools were called** (names, not arguments) and that noise calls none. Mention this simplification in observations; optional improvement: also check arguments (e.g. zip code and package size passed to `check_locker_availability`). |
| p15 | **Task completion / goal accuracy** (slide title says "Tool Call Accuracy" by mistake): extract task and outcome, LLM-as-a-judge alignment score 0–1, average across cases. | The template's Task Completion is **deterministic** (exception + resolution + tone match the ground truth), not LLM-judged. Mention the difference; the LLM-as-judge idea is used in Reasoning Trajectory Coherence. |
| p16 | Memory: short-term updates for the current task, long-term summaries for evaluation and improvement. | Shared `AgentState` = short-term memory; `trajectory_log` / `tool_calls_log` (append-only) = audit trail. Next step: long-term memory (customer exception history updated after each case). |

## 8. Open items / log

- [x] Install missing packages in `mit-env`.
- [x] Verify `gpt-5.6-luna` on the proxy.
- [x] `config.json` untracked and added to `.gitignore` (commit 8f58b31). It is still in old commits of the history → rotate the key if the repo is public.

## 9. Grade and grader feedback (received 2026-12-15)

**Grade: 60/60.**

Grader feedback (verbatim):

> Your notebook implements a multi-agent delivery exception workflow with deterministic tools, playbook retrieval, agent routing, and audited decisions, and it reports all five evaluation dimensions across ten shipments. The test set is small and the agent instructions were written with those cases in view, so the perfect task-completion and escalation results do not establish production readiness. Broaden testing with more varied cases before relying on these results operationally. Then run the proposed shadow-mode pilot alongside dispatchers for a few weeks without sending messages, retain human review for sensitive cases, and track business KPIs.

**Takeaways for future projects:**
- Full marks, but 100% scores on a small test set that the prompts were tuned on are not proof of production readiness: say so explicitly and propose a broader, held-out test set.
- Next steps the grader endorsed: more varied test cases → shadow-mode pilot with dispatchers (no messages sent) for a few weeks → keep human review for sensitive cases → track business KPIs.
