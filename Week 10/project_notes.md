# Week 10 – Project 3: RAG Financial Intelligence Assistant (GlobalEdge Brokerage)

> Design notes for the project. The final deliverable is in English; these notes can be in Spanish or English.
> Track: **Full Code**. Working notebook: `Ignacio Leites - Week 10 project.ipynb` (currently an identical copy of `AI&DS_Project_3_Full_Code_Notebook.ipynb`).
> Deliverable: **only the exported `.html`**, run top-to-bottom on a clean kernel, no errors, all outputs visible.

---

## 1. Project brief (summary)

**Business problem.** GlobalEdge Brokerage: 400 brokers, ~450 clients each. In the 7:00–9:15 AM prep window, 60–80 news articles + SEC filings are published; a broker reads only ~20–30%. Consequences:
- Recommendations made without today's signals.
- Brokers can't cite sources when challenged → trust and compliance risk.
- Compliance review happens *after* client calls.
- Senior brokers resist tooling that adds friction.

**Objective.** PoC of a natural-language RAG assistant over news + prices + SEC filings that:
- Answers plain-English broker questions with grounded answers.
- **Always surfaces sources** (title, filing reference, publication date).
- Success = brokers expand pre-call coverage within the first week of use.

## 2. Data

All files live in `AI&DS_Project_3_Datasets/` (so `DATA_DIR = Path("AI&DS_Project_3_Datasets")`).

| File | Rows / size | Columns / content |
|---|---|---|
| `global_news.csv` | 760 articles | title, description, content (truncated, ~200 chars + "[+N chars]"), source, url, published_at, query |
| `stock_price_details.csv` | 2,986 rows | Date, ticker, name, Open, High, Low, Close, Volume (23 tickers: stocks, FX, commodities, crypto) |
| `sec_filings_10k.txt` | ~8 MB plain text | **27 filings (10-K *and* 10-Q)** for Apple, Amazon, Alphabet, Microsoft, Tesla, IBM, Goldman Sachs, separated by `--- END OF FILING ---`; each starts with an XBRL header + HTML entities. Goldman filings truncated at 500k chars. |
| `golden_benchmark_dataset.csv` | 20 rows | question, response, source_hint, supporting_sources, context |

**Discrepancies to keep in mind:**
- The intro mentions `sec_filings_10q.pdf` (126-page 10-Q, Q1 2026); the actual file is `sec_filings_10k.txt` (10-K annual reports). The template text follows the `.txt` / 10-K version → we use what's in the folder. **Confirmed on the course forum (2026-11-15):** the `.txt` is intentional; follow the project instructions with it.
- ~~Final test case 1: only 10-Ks available~~ **Correction (2026-11-15):** the file *does* contain 10-Qs. Latest 10-Qs: Apple Q1 FY26 (Dec 27, 2025), Amazon Q3 2025 (Sep 30, 2025), Alphabet Q3 2025 (Sep 30, 2025). Test case 1 is answerable → comment on whether the model picks the *latest* 10-Q for each company and compares YoY correctly (periods differ: Apple's fiscal quarter ≠ calendar quarter).
- News `content` is truncated → `title` + `description` carry most of the signal.
- The SEC text has inline XBRL/HTML-entity noise (`&#160;`, `&#8220;`, URLs) → cleaned in 1.2 (see §5). Note: the golden contexts were built from the *raw* text (they contain `&#160;` etc.).
- Golden benchmark: 10 questions from SEC (mostly Apple 10-K internal controls), 7 news (oil/Hormuz, SRx Health, Tesla), 3 prices (Tencent, USDJPY). Golden contexts = 3 snippets of ~1,300 chars.

## 3. Rubric (60 pts)

| Criterion | Pts | Notebook section |
|---|---|---|
| Data preparation for RAG (load, splitter + justification, embedding model + justification, vector store, observations) | 10 | 1.1–1.3 |
| QA with RAG (LLM + params justified, system prompt, retriever, answer test cases, observations) | 10 | 1.4, 4.x |
| Evaluating RAG (eval LLM justified, eval params, evaluate 5 test cases, observations) | 8 | 1.5–1.7, 2.x |
| Tuned RAG (3 configs of chunk size/overlap/k/temperature/top_p/max_tokens, justified; answer + evaluate; observations) | 20 | 3.1–3.7 |
| Actionable insights & recommendations | 4 | Conclusion |
| Overall quality (structure, flow, commented code, conclusion) | 8 | whole notebook |

## 4. Notebook template structure

- Setup: installs (chromadb, langchain-*, deepeval 4.2.2…), imports, **Environment Setup** (paths, API key / base URL, model names).
- **Section 1 – Baseline RAG**: 1.1 load CSVs (`CSVLoader`) · 1.2 load + split SEC text · 1.3 Chroma vector store · 1.4 retrieve + generate · 1.5 load golden benchmark · 1.6 GEval metrics (Relevance, Faithfulness, Completeness — criteria + thresholds to fill) · 1.7 evaluate baseline.
- **Section 2 – DeepEval prompt optimization (GEPA)**: 2.1 prompt template + model callback (pre-written, temps to fill) · 2.2 GEPA (retry env vars, iterations, pareto_size, minibatch_size, seed to fill) · 2.3 evaluate optimized prompt · 2.4 compare vs baseline.
- **Section 3 – RAG config tuning**: 3.1 define configs · 3.2 runtime answer fn · 3.3 evaluate one config · 3.4 run all · 3.5 compare · 3.6 pick best · 3.7 save results.
- **Section 4 – Final inference**: 4.1 helper · 4.2 five final test cases (given) · 4.3 run them.
- **Conclusion**: Actionable insights + Recommendations.

Variables the pre-written cells expect us to define: `EVAL_MODEL`, `ANSWER_MODEL`, `BASELINE_SYSTEM_PROMPT`, `BASELINE_USER_PROMPT` (with `{question}` / `{context}` placeholders), `DEEPEVAL_METRICS`, plus whatever GEPA needs for goldens.

Reference: `AI&DS_Project_3_Low_Code_Notebook.ipynb` has the reference implementation with blanks (helper functions, `format_docs`, `retrieve_docs`, etc.) → mirror its approach, written from scratch.

## 5. Design decisions

_(to be filled as we go)_

- **Environment:** run **locally**, conda env **`mit-env`** (Python 3.11) — already has the exact pinned versions (chromadb 1.5.9, langchain-community 0.4.1, deepeval 4.2.2, pandas 3.0.3, ipykernel). Keep the `%pip install` cell as in the template.
- **Credentials:** read from `/Users/nacho/MIT/MIT/config.json` (relative to the notebook: `../config.json`) instead of `getpass`. The file uses keys `OPENAI_API_KEY` and `OPENAI_API_BASE` (Great Learning proxy) → the notebook expects `OPENAI_BASE_URL`, so map `OPENAI_API_BASE → OPENAI_BASE_URL`. **Never print the key.**
- **Course API rules (Great Learning):**
  - Only `gpt-4o` and `gpt-4o-mini` allowed (other names → Error 400).
  - API base must be exactly `https://aibe.mygreatlearning.com/openai/v1` (otherwise → Error 401). `config.json` matches ✔.
  - Key has a **fixed $20 credit for the whole program** (MLS exercises + Final Project), no top-ups. Current balance believed ~10 USD.
  - Smoke test 2026-11-15 (tiny calls): `text-embedding-3-small` ✔ (1536 dims), `gpt-4o-mini` ✔, `gpt-4o` ✔ through the proxy.
- **Budget: ~10 USD left, shared with future coursework → be austere.** Rules:
  - **Decision (user): use `gpt-4o` wherever possible** → `ANSWER_MODEL = "gpt-4o"` and `EVAL_MODEL = "gpt-4o"`. Fallback: `ANSWER_MODEL = "gpt-4o-mini"` if spend gets tight (eval stays on gpt-4o).
  - **Dev vs final (decided 2026-11-15):** `DEV_MODE = True` in the models cell → everything runs on **gpt-4o-mini while developing/testing**; for the **final run** set `DEV_MODE = False` → gpt-4o for answers and evaluation. Any cached artifact (eval results, GEPA prompt) produced in dev mode must be regenerated in the final run.
  - Justification: gpt-4o is the stronger of the two allowed models → better financial reasoning, numeric comparison and instruction following (citations, "no 10-Q available") for answers, and a more reliable judge for GEval.
  - Cost impact: gpt-4o is ~17x the price of gpt-4o-mini → rough full run ≈ $3–5 (vs $1–3). **Add a token/cost tracker** in the notebook and keep GEPA + eval sets small.
  - Small GEPA (few iterations, small minibatch/pareto).
  - Evaluate configs only on the **test split** of the golden set (template already splits 20 goldens into train/test).
  - **Don't re-embed on every run:** persist Chroma and reuse the collection if it already exists (`Chroma.from_documents` on an existing persist dir appends duplicates). One collection per chunking config.
  - Cache expensive outputs (eval results, GEPA prompt) in `ARTIFACT_DIR` during development; one final clean top-to-bottom run for the HTML.
  - Rough estimate: embeddings of the 8 MB SEC file ≈ 2M tokens ≈ $0.04 per chunking config; full notebook run with gpt-4o judge ≈ $1–3. → room for ~2–3 full runs.
- Answer model / eval model: see budget above (template options: `gpt-4o-mini` / `gpt-4o`).
- **Embedding model:** `text-embedding-3-small` — cheapest OpenAI embedding, good on English financial text, available on the proxy. Full index ≈ 1.94M tokens ≈ **$0.039**.
- **CSV loading (1.1):** `CSVLoader` with explicit `content_columns` (what gets embedded) and `metadata_columns` (what gets cited). Gotcha: by default CSVLoader *removes* metadata columns from the text, so without `content_columns` the news title would not be embedded.
  - News: content = title, description, content, source, published_at; metadata = title, source (outlet), published_at, url.
  - Prices: one doc per ticker/day; metadata = Date, ticker, name.
- **SEC loading (1.2):** `TextLoader` → split by `--- END OF FILING ---` into 27 filings → `html.unescape`, drop XBRL header (keep from "UNITED STATES SECURITIES AND EXCHANGE COMMISSION"), collapse whitespace (8.0M → 6.0M chars). Metadata per filing via CIK map: company, ticker, form_type, period_end, `filing` label (e.g. "Apple Form 10-Q (period ended December 27, 2025)").
  - **Contextual chunk header:** each chunk gets `[<filing label>]` prepended, because chunks rarely name the company → better retrieval + citable.
- **Splitter:** `RecursiveCharacterTextSplitter`, baseline **chunk_size=1200, chunk_overlap=200** (~17%). 1200 = matches the 1,200-char snippet passed to the LLM in `format_docs` (no truncation) and ≈ golden context snippet size. → 5,968 filing chunks; total index 9,714 docs (5,968 SEC + 2,986 prices + 760 news).
- **Vector store (1.3):** Chroma persisted in `chroma_db/`, one collection per chunking config (`financial_research_cs{size}_co{overlap}`). Reused if it already has the same doc count → no re-embedding cost on re-runs. Stable ids + batches of 1,000; embeddings sent 200 texts/request.
- **Cost tracker (temporary):** `track_usage()` / `spend_summary()` in setup; prices per 1M tokens (gpt-4o $2.50/$10, mini $0.15/$0.60, embeddings $0.02).
- **Baseline RAG (1.4):** `TOP_K = 5` (2 chunks of margin over the 3 golden snippets; room for mixed sources; ~1,500 context tokens; tuned in §3). `temperature=0`. `format_docs(max_chars=1400)` because chunks are up to 1,259 chars with the filing header (1,200 would cut them). System prompt: role + 6 rules (grounding only, say when info is missing, cite news title/outlet/date, filing company/form/period, price ticker/date, prefer latest period, exact numbers, concise). User prompt keeps the template's `Broker Question:` / `Retrieved Context:` block. `baseline_answer()` logs usage; `source_label()` prints retrieved sources. Sample (Goldman risks) → 5 GS chunks, ~1.9k in / 0.4k out tokens.
- **Golden split (1.5):** `NUM_TRAIN_SAMPLES_IDX = 15` (15 train for GEPA / 5 test — rubric asks to evaluate 5 test cases; test set reused in 1.7, 2.3, 3.4), `random.seed(42)`. Goldens carry `additional_metadata` (source_hint, supporting_sources). Test = 3 SEC (Apple) + 2 news (SRXH, Oil), **no price question** → noted in observations; kept random split (no hand-picking).
- `source_label()` now prints an 80-char preview under each label (distinguishes chunks of the same filing).
- **Metrics (1.6):** all three GEval metrics in `DEEPEVAL_METRICS`. Thresholds: Relevance 0.7, **Faithfulness 0.8** (user decision: compliance → stricter), Completeness 0.7. Criteria written to also penalize wrong citations/periods (Faithfulness) and to not penalize "info not in context" statements. Note: in 1.7/§3 the template passes the **retrieved** context to the test case; the golden context is only used in GEPA's `model_callback`. Extra cell = summary table (no API). Smoke test (scratch only, gpt-4o-mini) on the Apple internal-control golden: Rel 0.81 / Faith 1.00 / Comp 0.93.
- **Exact retrieval (1.4, user decision 2026-11-19):** Chroma's HNSW index is degraded (7% of vectors can't retrieve themselves; recall@5 vs brute force 0.69–0.79 on the 20 golden questions; SRx question → SAP price rows instead of the only SRx article). Rebuilding with stronger HNSW params (tested on a scratch copy) improved recall but still missed SRx. → `retrieve_docs()` now does **exact search**: `load_index(store)` caches all vectors/texts/metadata of a collection, `exact_search(vector, k, store)` = squared L2 + argsort. Chroma still stores everything. `retrieve_docs(question, k, store=None)` → reuse `store=` for the Section 3 collections. A check cell in 1.4 prints approx-vs-exact recall and the SRx example.
- **Baseline eval (1.7, dev/gpt-4o-mini):** overall 0.796 (Rel 0.687 / Faith 0.803 / Comp 0.897); was 0.728 with HNSW search. `evaluate_pipeline_on_goldens` also returns `per_example` (answers + judge reasons stored, only scores displayed) and logs judge cost from `metric.evaluation_cost`. gpt-4o-mini judge makes visible mistakes (oil "April 2026" vs "April 16, 2026") → final run with gpt-4o.
- **GEPA (Section 2):** `optim_model` temp 0.7 (mutation diversity), `answer_llm` temp 0. Retry env: 3 attempts, 1s initial, base 2, jitter 1, cap 10s, 90s per attempt. GEPA `iterations=4, pareto_size=3, minibatch_size=3, random_seed=42` (12 feedback + 3 Pareto goldens). Added `display_config=DisplayConfig(show_indicator=False)` (rich live widget swallowed the cell output → `Output()`), an iteration-log table (`gepa_optimizer.algorithm._iteration_log`), placeholder check and "GEPA kept the original prompt?" check. GEPA's `reflection_model`/`mutation_model` string defaults are NOT used (scorer/rewriter use `optim_model`) → DEV_MODE respected. 2.3 keeps k=TOP_K (template hints fewer) to isolate the prompt effect.
  - Dev results: run 1 → modified prompt (+2 rules), 0.815 → 0.861. Run 2 (in notebook) → **original prompt returned** (accepted child had lower avg 0.912 < 0.916); 2.4 still shows 0.807 → 0.836 because the template's `optimized_prompt_answer` uses a generic system message + full prompt as user message, plus judge noise. Explained in observations.
  - Cost: run 2 GEPA = 143 metered calls, 162k in / 16k out tokens, 644 s (meter catches ~75%). Estimate with gpt-4o: GEPA ≈ $0.75–1; full final run ≈ $2.5–3.
  - Also: `evaluate_pipeline_on_goldens` uses `metric.measure(..., _show_indicator=False)` (removes `Output()` noise).
- **Proxy 401 workaround (setup cell after credentials):** the proxy intermittently returns a spurious 401 "You didn't provide an API key"; LangChain and DeepEval don't retry auth errors (DeepEval policy: auth = non-retryable) → patched `Completions.create/parse` and `Embeddings.create` to retry up to 3× on `openai.AuthenticationError` (2s, 4s waits).
- **Section 3:** runtime params only (as in Low Code; same collection, no extra embeddings). Config_1_Precision_Focused k=3/t=0/top_p=0.8/max 400; Config_2_Balanced k=5/0.2/0.9/700; Config_3_Context_Heavy k=8/0.4/1.0/1000. `answer_with_rag_config` uses `retrieve_docs` (exact), `top_p`/`max_tokens` as direct ChatOpenAI params, `OPENAI_BASE_URL` (template had `OPENAI_API_BASE`), warns when finish_reason == "length". `evaluate_rag_configuration` wraps `evaluate_pipeline_on_goldens`. Extra per-question table. `BEST_CONFIG` holds the winner's runtime settings for Section 4 (fallback k=TOP_K/t=0 if baseline or GEPA wins). Results saved to `artifacts/`.
  - Dev runs (gpt-4o-mini, GEPA stubbed with the original prompt): run A (with 401s) Config_2 0.852 > C1 0.832* > C3 0.831; run B (clean, in notebook) **C3 0.842** > C1 0.821 > C2 0.804 > GEPA 0.802 > baseline 0.795 → ranking unstable, differences within judge noise. No answer truncated. Section 3 eval ≈ 2.5 min.
  - Option not taken yet: evaluate configs on more questions for a firmer ranking (costs more).

- **Section 4:** `answer_final_question` dispatches to the evaluated answer function of the winner (`baseline_answer` / `optimized_prompt_answer` / `answer_with_rag_config(BEST_CONFIG)`). 4.3 prints answer, approach + settings, source files, retrieved docs (`source_label`), table of retrieved docs per source type. Tested with the Section 3 selection loaded from `artifacts/best_final_approach.json` (Config_3, k=8).
  - Dev findings (verified against the data): TC1 fails (no Amazon chunks; Apple June-2025 10-Q instead of Dec-2025; reported total cost of sales $50,318M as revenue — real net sales $94,036M). TC2 partial (1 Amazon article; cites Mar-23 close $210.14, latest is $255.40 on Apr-22). TC3 good (6 Cook articles + 10-K). TC4 wrong trend ("upward") — BTC fell ~$110k (Oct-25) → $67k (Feb-26), $78k is a rebound; 0 price rows retrieved. TC5 one-sided (7/8 chunks Alphabet).
  - Root causes → recommendations: no company/date filters, no query decomposition for multi-entity questions, price rows not aggregated (trend questions), flattened tables in filings.

## 6. Before submitting (cleanup checklist)

- [ ] **Remove the spend monitor**: `PRICE_PER_1M`, `track_usage()`, `spend_summary()`, `usage_log` and every call to them (setup cell, `get_vectorstore`, end of 1.3, later sections).
- [ ] **Remove the `DEV_MODE` switch**: set `ANSWER_MODEL = "gpt-4o"` and `EVAL_MODEL = "gpt-4o"` directly.
- [ ] Final clean top-to-bottom run with gpt-4o → export to HTML → check it in a browser.
- [ ] **Rewrite every Observations cell after the final run**: all current drafts quote gpt-4o-mini dev numbers (recall, scores, GEPA outcome, per-question results).
- [ ] No `%pip install` cells needed (packages already in `mit-env`; the user removed them on purpose).

## 7. Open questions / to discuss

- ~~Where to run / credentials~~ → local, `mit-env`, `../config.json` (see §5).
- ~~Budget~~ → ~10 USD, austere (see §5).
- ~~Eval model~~ → `gpt-4o` (see §5).
- ~~Clean the SEC XBRL noise or index raw?~~ → cleaned (see §5).
- Should price rows be aggregated (e.g., per ticker per week) to make trend questions answerable, or keep one row per document as in the template?

## 8. Log

- **2026-11-15** – Project kickoff. Read the brief, inspected datasets and both template notebooks, created these notes.
- **2026-11-15** – Checked `ey-sec29172-251us-12-04-2025.pdf`: it's EY's "SEC Financial Reporting Series – Form 10-Q" guide (80 pages, Dec 2025), a how-to for *preparing* 10-Qs. No company financials (no Apple/Alphabet/Tesla data) → **not** a substitute for `sec_filings_10q.pdf`. Not used; we stick with `sec_filings_10k.txt`.
- **2026-11-15** – Forum answer: the `.txt` 10-K file is intentional (10-Ks are often distributed as plain text). Discrepancy closed → `FILINGS_TXT = DATA_DIR / "sec_filings_10k.txt"`, loaded with `TextLoader` as in the template.
  - ~~To do in 4.3 (test case 1): say no 10-Q is available~~ → **superseded**: the file does include 10-Qs (see §2 correction).
- **2026-11-15** – Run locally in conda env `mit-env`; credentials from `../config.json`; budget ~10 USD → austerity rules in §5.
- **2026-11-15** – Course API guidelines added to §5 ($20 fixed credit for the whole program; only gpt-4o / gpt-4o-mini; fixed API base). Smoke-tested the proxy: embeddings + both chat models OK. Decided `ANSWER_MODEL = gpt-4o-mini`, `EVAL_MODEL = gpt-4o`.
- **2026-11-15** – Changed: use gpt-4o wherever possible → `ANSWER_MODEL = EVAL_MODEL = "gpt-4o"`, gpt-4o-mini as fallback for answers if budget gets tight.
- **2026-11-15** – Wrote Environment Setup + 1.1–1.3 (code cells only). Tested on a copy, then inserted. **Found that the SEC file has 27 filings incl. 10-Qs** (corrected earlier note: test case 1 *is* answerable). Embedded and persisted the baseline collection `financial_research_cs1200_co200` (9,714 docs, ~$0.039). The user removed the `%pip install` / `%pip list` / restart-note cells from the notebook (packages already in `mit-env`).
- **2026-11-15** – Added `DEV_MODE` switch: gpt-4o-mini while developing, gpt-4o for the final run. Spend monitor and DEV_MODE go away before submitting (§6). `_tmp_test_s1.ipynb` stays (user's call). No pip-install cells needed.
- **2026-11-15** – Inserted draft markdown cells (explanation after each heading, **Observations** after the code) for Environment Setup and 1.1–1.3. The user will review and edit them.
- **2026-11-19** – Wrote 1.4 (baseline RAG, k=5), tested on a scratch copy, inserted with outputs + draft intro/observations. Added the LVC 8 RAG slides PDF as course reference.
- **2026-11-19** – 1.4 observations rewritten after verifying the answer against the chunks (citation slips: 10-Q given the 10-K period; 10-K statement attributed to 10-Q; 10-Q chunk = table of contents; temp=0 still not fully deterministic). Wrote 1.5 (load goldens, 15/5 split, seed 42), tested and inserted with outputs + draft observations.
- **2026-11-19** – Wrote 1.6 (criteria, thresholds 0.7/0.8/0.7, all three metrics), tested + one-golden GEval smoke test through the proxy OK. Inserted with draft observations.
- **2026-11-19** – Found Chroma HNSW recall problem while running 1.7; switched to exact search (user approved). Re-ran 1.4–1.7, inserted 1.7 with outputs and draft observations. Dev spend for the whole Section 1 run ≈ $0.007.
- **2026-11-19** – Section 2 written and tested twice on scratch copies (GEPA dev runs ~11 min each). Inserted with outputs of run 2 + draft observations; Section 1 outputs refreshed (no more `Output()` widgets).
- **2026-11-20** – Answered timing (run 1: 25 min, run 2: 15 min, GEPA cell 10.7 min). Wrote Section 3; found spurious proxy 401s → added retry patch in setup. Re-ran (GEPA stubbed) and inserted Section 3 + refreshed Sections 1–2 outputs (except GEPA cells) and observation numbers.
- **2026-11-20** – Wrote Section 4, tested, inserted with outputs + observations based on a fact-check of each answer.

### 2026-11-20 — Conclusion drafted
- Wrote draft Actionable Insights and Recommendations (from Sections 1.7–4 findings). Numbers (0.73 → 0.80 → 0.84, ~0.91 GEPA validation, ±0.02 noise) must be checked against the final gpt-4o run.
- Decision: keep the pipeline as is (option 1); Section 4 failures are reported as findings.
- Option 2 kept as a possible extra before the final run: one price-summary document per ticker (latest close, monthly closes, 1/3/6-month change) added to a new Chroma collection. Fixes trend questions (TC4, partly TC2); does not fix TC1/TC5 (needs query decomposition/filters).

### 2026-11-20 — Cleanup for the final run
- Removed the spend monitor (tracker cell, track_usage/spend_summary/judge_cost calls). Backup: scratchpad/backup_before_cleanup.ipynb.
- DEV_MODE kept as a documented switch, set to False (gpt-4o); intro markdown says development used gpt-4o-mini.
- baseline_answer now returns `usage`; the 1.4 sample prints its token count (supports the "tokens per answer" observation).
- Recommendations split into "For GlobalEdge" and "Technical improvements I would test next" (filters/decomposition, price summaries, table parsing, hybrid search + re-ranking, bigger benchmark/GEPA budget), framed as not done because of the fixed course credit.
- Pending: final clean gpt-4o run, rewrite all numbers, export HTML.

### 2026-11-20 — Final gpt-4o run reviewed
- Run by the user (restart + run all). No errors, no stderr, no widget noise.
- Results: baseline 0.851; GEPA 5.0 min, returned original prompt (0.854); Config_2 0.880 (wins, driven by oil-question Relevance 0.77 vs ~0.40), Config_3 0.856, Config_1 0.841. Approx-search recall this run 0.49 (13/20). Response ~2.0–2.8 s.
- Oil question: JP Morgan outlook is truncated in the news data -> low Relevance is a data limit.
- Rewrote all observations (1.4, 1.7, 2.2, 2.4, 3, 4) and the Conclusion; aligned Objective text with the metrics/parameters actually used; removed "Power Ahead".
- Exported HTML (nbconvert, no re-execution). Backup before edits: scratchpad/backup_final_run_before_obs.ipynb.

## 9. Grade and grader feedback (received 2026-12-15)

**Grade: 60/60.**

Grader feedback (verbatim):

> The notebook reports preparation counts and issues for a persisted Chroma index built from 27 filings, and it provides grounded QA, five-case evaluation, three tuned configurations, and GlobalEdge recommendations. The preparation step loads `sec_filings_10k.txt` rather than the specified `sec_filings_10q.pdf`. In the data-loading section, point the filings path to `sec_filings_10q.pdf` and load that required source. Then rerun filing cleaning, chunking, and vector-store creation, and update the preparation counts and observations to reflect the required PDF.

**Notes:**
- Full marks despite the comment: it did not cost points.
- The only issue raised is the `.txt` vs `.pdf` source (see §2). We used `sec_filings_10k.txt` because it was the only filings file in the dataset folder, and the course forum confirmed on 2026-11-15 that the `.txt` was intentional (§8 log). The grader still expected `sec_filings_10q.pdf`, which we never had.
- Lesson for future projects: when the instructions name a file that differs from the one provided, say so in the notebook itself (data-loading markdown), including the forum confirmation, so the grader sees why.
