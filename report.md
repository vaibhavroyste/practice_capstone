# Logistics Operations RAG Assistant — Verification & Test Report (`vajra`)

- **Notebook:** [Logistics_Operations_RAG_Assistant_VAJRA.ipynb](Logistics_Operations_RAG_Assistant_VAJRA.ipynb) (`68` total cells: `28` executed runnable code cells, `0` errors, `4` inline charts; original starter notebook untouched)
- **Assignment Brief:** [RAG Assignment-Logistics Operations Assistant.pdf](RAG%20Assignment-Logistics%20Operations%20Assistant.pdf) (`100` marks total)
- **Verified Environment:** macOS `Darwin (x86_64)`, Python `3.12.10`, kernel `Python (practice_capstone)`
- **Stack:** `sentence-transformers/all-MiniLM-L6-v2` (CPU, normalized), persistent ChromaDB `1.5.9` (`chroma_db/`, collection `logistics_rag`), default LLM Ollama `llama3.2:3b` (`temperature=0`, `k=4`), optional BYOK Gemini toggle (`GOOGLE_API_KEY` via env var, `.env`, Colab Secrets, or `getpass`)
- **Cross-Platform Test Status:** Verified end-to-end on **macOS Intel (`x86_64`)**. Pending manual confirmation on **Windows** and **Linux (WSL)** using [README.md](README.md).
- **Total End-to-End Runtime (macOS CPU):** `~3 min 6 s` (`~19–22 s` per evaluation LLM call; `~101 s` for the 5 evaluation questions)

> **Note on Notebook Evaluation Questions:** Per page 1 of the PDF brief, *"The five evaluation questions and reference answers are defined within the notebook, rather than supplied in a separate benchmark file."* They are implemented in Section `3.1.1` (cell `[53]`, `evaluation_set`) covering the five required topics: supplier performance, incidents, regulatory reporting, supplier data processing, and financial authorisation.

---

## 1. Section 5.1 Assessment Checkpoints and Marks (100 Marks)

| Checkpoint | Expected Work (PDF Section 5.1) | Marks | Notebook Cell(s) | Status & Evidence |
|---|---|---:|---|---|
| **1.2.1** Load Logistics Documents | Load all `.md` and `.pdf` files with filename, category, file type, and source path metadata | 7 | `[14]`, `[15]`, `[16]` | Done — loaded all `10` docs (`9` `.md`, `1` `.pdf` / `2` pages) across `8` folders with `file_name`, `category`, `file_type`, `source_path`, `page_count` |
| **1.2.2** Clean and Normalise Document Text | Remove unnecessary whitespace/formatting noise while preserving meaning and metadata | 5 | `[18]` | Done — normalised line endings/tabs/spaces/blank lines, removed `1–13` chars per file, `metadata_preserved=True` for all `10`, `0` empty docs |
| **1.3.1** Analyse Document Lengths | Calculate average, maximum, and minimum document length | 4 | `[21]` | Done — reported min/max/avg/median/total in both chars and words + horizontal bar chart |
| **1.3.2** Analyse Word Frequencies | Identify most and least frequently occurring words | 6 | `[23]` | Done — `3,830` non-stop tokens (`937` unique), top `20` & bottom `20` tables (`372` tied at count `1`) + bar chart |
| **1.3.3** Compare Document Similarity | Compare documents using TF-IDF vectors and cosine similarity | 6 | `[25]` | Done — `10 x 1,025` TF-IDF matrix, `10 x 10` cosine matrix, top `5` pairs, explicit `RGM-2026` `.md` vs `.pdf` inspection (`0.6412`) + heatmap |
| **1.4.1** Create Overlapping Document Chunks | Split documents into overlapping chunks preserving metadata | 12 | `[28]`, `[29]`, `[30]`, `[31]` | Done — `chunk_size=800`, `chunk_overlap=120`, `68` chunks (`112–798` chars, avg `624.8`), unique `chunk_id`s, `75`-char overlap verified on `SOP-COM-015` chunk `0 → 1` |
| **2.1.1** Initialise the Embedding Model | Initialise embedding function for chunk vectors | 5 | `[35]` | Done — `sentence-transformers/all-MiniLM-L6-v2` (dim `384`, L2 norm `1.000000`) |
| **2.1.2** Create and Populate the Vector Database | Load chunk embeddings into Chroma vector DB | 11 | `[37]`, `[38]`, `[39]` | Done — persistent Chroma collection `logistics_rag` reset via `PersistentClient.delete_collection()`, `68` vectors stored (matches `len(chunks)`), smoke search verified |
| **2.2.1** Build the RAG Pipeline | Connect retriever, prompt, and language model | 12 | `[42]`, `[43]`, `[44]`, `[45]` | Done — `build_llm()` (Ollama default / Gemini BYOK), `format_docs()` with provenance headers, strict grounded prompt, LCEL chain, `k=4`, `temperature=0` |
| **2.2.2** Generate Answers and Display Sources | Function to answer logistics questions with sources | 7 | `[48]`, `[49]` | Done — `ask_logistics_assistant()` retrieves once, answers, and prints unique + per-chunk source filenames; Valve-B demo passed (`2,800 psi`, `Tier-3` override) |
| **3.1.1** Prepare Evaluation Questions and Reference Answers | Small evaluation set with expected ground-truth answers | 4 | `[53]` | Done — `5` paired Q&As covering all 5 brief topics (fixed prior to evaluation) |
| **3.1.2** Evaluate Answer and Retrieval Similarity | Function to evaluate generated answers | 10 | `[56]`, `[57]` | Done — `evaluate_rag_pipeline()` computes embedding cosine similarity for answer similarity & max chunk retrieval similarity + expected source hit tracking |
| **3.1.3** Interpret Results and Test Unsupported Questions | Draw inferences & test unsupported question | 6 | `[60]`, `[61]`, `[62]` (MD) | Done — avg/min/max/std table + grouped bar chart, unsupported query abstained cleanly, top-1 similarity diagnostic (`0.6110`) + written interpretation |
| **4.1.1** Summarise Findings and Limitations | Conclude with EDA, chunking, retrieval, RAG & evaluation insights | 5 | `[66]` (MD) | Done — observed numbers, dual-format `RGM-2026` & corpus discrepancies, diagnostic metric limits, practical improvements |
| **Total** | | **100** | | **All 14 checkpoints complete** |

---

## 2. Section 5: Results Expected from Learners Checklist

| Expected Outcome (PDF Section 5) | Where Documented in Notebook | Verified Result |
|---|---|---|
| Load all 10 documents, preserve metadata, clean whitespace | Cells `[14]`–`[18]` (`cleaning_summary`) | `10` docs loaded (`9` `.md`, `1` `.pdf`), `metadata_preserved=True` on all `10`, `1–13` chars removed |
| Min, max, avg document lengths | Cell `[21]` (`length_df` + bar chart) | Chars: `1,394` / `5,599` / `4,073.2`; Words: `186` / `785` / `557.9` |
| 20 most & least frequent non-stop words | Cell `[23]` (`top_df`, `bottom_df` + bar chart) | Top: `regional` (`67`), `avl` (`55`), `remote` (`54`)...; Bottom: `372` tied at `1` (first 20 alphabetically shown) |
| TF-IDF document similarity matrix | Cell `[25]` (`sim_df`, `pairs_df` + heatmap) | `10 x 10` matrix, `RGM-2026` `.md` vs `.pdf` = `0.6412`, `HR-POL-030` EMEA vs US = `0.8840` |
| Overlapping chunks, embeddings & Chroma DB | Cells `[28]`–`[39]` | `68` chunks (`800/120`), `all-MiniLM-L6-v2` (`384`-dim), `68` vectors in `logistics_rag` |
| Working RAG chain (`k=4`, context-grounded) | Cells `[42]`–`[45]` | LCEL chain with `k=4`, `temperature=0`, grounded prompt |
| Answer operational questions across the 5 topics | Cells `[48]`–`[57]` | Supplier performance, incidents, regulatory reporting, supplier data processing, financial authorisation all answered |
| Display retrieved source filenames & acknowledge missing context | Cells `[48]`, `[49]`, `[57]`, `[61]` | Per-chunk + deduplicated filenames printed; unsupported question abstained |
| Evaluate 5 supported + 1 unsupported question, summarise scores & explain limitations | Cells `[53]`–`[66]` | Avg Answer Sim `0.8397`, Avg Retrieval Sim `0.6718`, Source Hit `5/5`, limitations documented |

---

## 3. Data Analysis, Chunking & Vector Store Results

### 3.1 Document Inventory & Cleaning (`1.2.1`–`1.3.1`)

| File Name | Category | Type | Pages | Chars Before | Chars After | Removed | Words | Chunks |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `HR-POL-030-EMEA_Remote_Work.md` | `hr` | `md` | 1 | 5,612 | 5,599 | 13 | 785 | 9 |
| `FIN-AUTH-101_Authorization_Framework.md` | `finance` | `md` | 1 | 5,087 | 5,074 | 13 | 689 | 9 |
| `BOM-FLT-H2NEX.md` | `supply_chain` | `md` | 1 | 5,069 | 5,058 | 11 | 720 | 8 |
| `RGM-2026_Regional_Governance_Matrix.md` | `governance` | `md` | 1 | 4,979 | 4,968 | 11 | 660 | 8 |
| `LEG-GDPR-007_Supplier_Data_Processing.md` | `legal` | `md` | 1 | 4,738 | 4,737 | 1 | 647 | 7 |
| `OP-204_Incident_Management_v4.md` | `operations` | `md` | 1 | 4,152 | 4,141 | 11 | 559 | 7 |
| `HR-POL-030_Remote_Work_US.md` | `hr` | `md` | 1 | 3,962 | 3,949 | 13 | 542 | 6 |
| `SOP-COM-015_Regulatory_Breach_Report.md` | `compliance` | `md` | 1 | 2,991 | 2,980 | 11 | 396 | 5 |
| `AVL-PUR-012_Supplier_Qualification.md` | `supply_chain` | `md` | 1 | 2,841 | 2,832 | 9 | 395 | 6 |
| `RGM-2026_Regional_Governance_Matrix.pdf` | `pdfs` | `pdf` | 2 | 1,403 | 1,394 | 9 | 186 | 3 |
| **Total / Summary** | **8 folders** | **9 `.md`, 1 `.pdf`** | **11** | — | **40,732** *(avg `4,073.2`)* | — | **5,579** *(avg `557.9`)* | **68** *(avg `624.8` chars/chunk)* |

### 3.2 Word Frequencies & Top TF-IDF Pairs (`1.3.2`–`1.3.3`)
- **Vocabulary:** `3,830` non-stop tokens (`[a-z]{2,}`), `937` unique terms.
- **Top 10 non-stop words:** `regional` (`67`), `avl` (`55`), `remote` (`54`), `document` (`46`), `operations` (`40`), `global` (`36`), `emea` (`34`), `incident` (`34`), `logistics` (`29`), `work` (`29`).
- **Least frequent words:** `372` words tied at count `1` (first 20 alphabetically printed in cell `[23]`, starting with `acceptable`, `acceptance`, `accesses`, ... `angeles`).
- **Top 5 TF-IDF Cosine Similarity Pairs (`10 x 1,025` matrix):**
  1. `HR-POL-030-EMEA_Remote_Work.md` vs `HR-POL-030_Remote_Work_US.md` — **`0.8840`**
  2. `RGM-2026_Regional_Governance_Matrix.md` vs `RGM-2026_Regional_Governance_Matrix.pdf` — **`0.6412`** *(version `2026.1` vs `1.4`; different Americas hubs and Table 2B contents)*
  3. `AVL-PUR-012_Supplier_Qualification.md` vs `BOM-FLT-H2NEX.md` — **`0.5113`**
  4. `FIN-AUTH-101_Authorization_Framework.md` vs `RGM-2026_Regional_Governance_Matrix.md` — **`0.4515`**
  5. `FIN-AUTH-101_Authorization_Framework.md` vs `RGM-2026_Regional_Governance_Matrix.pdf` — **`0.3742`**

### 3.3 Chunking & Vector Database (`1.4.1`, `2.1.1`–`2.1.2`)
- **Chunks:** `68` (`chunk_size=800`, `chunk_overlap=120`; min `112`, max `798`, avg `624.8` chars).
- **Verified overlap:** `SOP-COM-015_Regulatory_Breach_Report.md::chunk_0` → `chunk_1` shared `75` exact characters (`## 2. Breach Classification\n\n### Table 1: Regulatory Breach Severity Levels`).
- **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2` — vector dimension `384`, L2 norm `1.000000`.
- **ChromaDB:** Persistent collection `logistics_rag` at `chroma_db/` — **`68` vectors stored** (`assert vector_count == len(chunks)` passed).

---

## 4. RAG Test & Evaluation Results (`ollama: llama3.2:3b`, `temperature=0`, `k=4`)

### 4.1 Demo Query (`2.2.2`)
- **Question:** *What is the maximum operating pressure for Hydraulic Valve-B, and what happens if a cycle-expired Valve-B unit continues operating above that pressure?*
- **Answer:** Correctly reported **`2,800 psi` (193 bar)** and **`Tier-3` safety event under SOP OP-204**, regardless of calculated financial impact.
- **Retrieved sources (`3` unique across `4` chunks):** `BOM-FLT-H2NEX.md` (chunks `4`, `5`), `OP-204_Incident_Management_v4.md` (chunk `4`), `AVL-PUR-012_Supplier_Qualification.md` (chunk `2`).

### 4.2 Aggregate Evaluation Metrics (`3.1.2`–`3.1.3`)

| Metric | Mean | Min | Max | Std Dev |
|---|---:|---:|---:|---:|
| **Answer Similarity** *(cos sim: generated vs reference)* | **`0.8397`** | `0.7411` | `0.9149` | `0.0740` |
| **Retrieval Similarity** *(max cos sim: reference vs retrieved chunks)* | **`0.6718`** | `0.4852` | `0.9151` | `0.1702` |
| **Expected Source Hit Rate (top-4)** | **`100% (5/5)`** | — | — | — |

### 4.3 Per-Question Evaluation Breakdown

| # | Topic | Expected Source | Hit | Best Matched Chunk Source | Answer Sim | Retrieval Sim | Notes |
|---|---|---|---|---|---:|---:|---|
| 1 | Supplier Performance | `AVL-PUR-012_Supplier_Qualification.md` | Yes | `AVL-PUR-012_Supplier_Qualification.md` | `0.7978` | `0.4852` | All 4 KPIs exact (`>95%`, `>99%`, `±5 days`, `<4 hours`); surrounding Markdown table/refs diluted chunk embedding |
| 2 | Incident Management | `OP-204_Incident_Management_v4.md` | Yes | `RGM-2026_Regional_Governance_Matrix.pdf` | `0.7411` | `0.7699` | Correctly combined `OP-204` + `RGM-2026.pdf` (`Critical Exception`, `Marcus Vance`, written sign-off); omitted GIR filing, verbal-approval note, and 8-hr COO escalation |
| 3 | Regulatory Reporting | `SOP-COM-015_Regulatory_Breach_Report.md` | Yes | `SOP-COM-015_Regulatory_Breach_Report.md` | `0.8362` | `0.5826` | All 3 facts exact (`2 hours`, `Regional VP / General Counsel / relevant regulator`, `7 years`); omitted inline filename in prose |
| 4 | Supplier Data Processing | `LEG-GDPR-007_Supplier_Data_Processing.md` | Yes | `LEG-GDPR-007_Supplier_Data_Processing.md` | `0.9149` | `0.9151` | All 3 EuroVolt MDPA conditions exact + inline citation (`chunk 4`) |
| 5 | Financial Authorisation | `FIN-AUTH-101_Authorization_Framework.md` | Yes | `FIN-AUTH-101_Authorization_Framework.md` | `0.9086` | `0.6063` | Exact (`Regional Operations VP`, `3%` annual contingency); omitted inline filename in prose |

### 4.4 Unsupported Question Test (`3.1.3`)
- **Question:** *What was AeroVelo Logistics Global's exact Q4 2025 net revenue and commercial cargo aircraft fleet size?*
- **Generated Answer:** `I could not find sufficient information in the provided logistics documents to answer this question.` (**PASS — clean abstention**)
- **Retrieved Sources:** `AVL-PUR-012_Supplier_Qualification.md` (`chunk=0`), `FIN-AUTH-101_Authorization_Framework.md` (`chunk=0`), `SOP-COM-015_Regulatory_Breach_Report.md` (`chunk=0`), `RGM-2026_Regional_Governance_Matrix.pdf` (`chunk=0`).
- **Diagnostic Retrieval Confidence (Query vs Top-1 Chunk Cosine Similarity):**
  - Supported questions: Min `0.5281` | Avg `0.6230` | Max `0.8596`
  - Unsupported question: **`0.6110`** *(high because "AeroVelo Logistics Global" matches header chunks `chunk=0` across documents — proves the grounded system prompt, not a naive similarity cutoff, prevented hallucination).*

---

## 5. Limitations & Practical Improvements

### Key Limitations Observed
1. **Dual-format `RGM-2026` divergence:** `.md` (`v2026.1`) and `.pdf` (`v1.4`) differ in owner, Americas hubs (`DFW/LAX/GRU` vs `Dallas/Atlanta/Mexico City`), and Table 2B contents; retrieval pulled `.pdf` on Q2.
2. **Minor internal source-document discrepancies:**
   - `FIN-AUTH-101` vs `RGM-2026.md` Table 2B monthly caps (`$20K` vs `$25K` for Hub Ops Manager; `$500K` vs `$400K` for Regional VP).
   - `HR-POL-030_Remote_Work_US.md` Section 3.5 states `$5,320 ($4,200 base + $1,800 internet)` vs `$80/mo × 12 = $960` (`$5,160`).
   - `HR-POL-030-EMEA_Remote_Work.md` Table 3.1 labels columns `(EUR)` but uses `$`, and Section 3.5 cites `€240` annual on-call vs `€80/month` (`€960/yr`) in Section 3.3.
   - `LEG-GDPR-007` references `FIN-AUTH-101 Section 3` for emergency procurement, which is Section 2 (Table 2).
3. **Chunking & metric caveats:** Fixed character splitting can detach table headers from rows; embedding cosine similarity is a diagnostic proxy rather than proof of factual accuracy or completeness; small local model (`llama3.2:3b`) occasionally skips inline citations or secondary details (Q2, Q3, Q5).
4. **Environment constraints:** CPU inference is `~19–22 s` per query; macOS Intel (`x86_64`) requires pinned packages (captured automatically via PEP 508 markers in [requirements.txt](requirements.txt)).

### Recommended Next Improvements
1. Markdown/table-aware chunking + hybrid retrieval (**BM25 + dense embeddings**) + cross-encoder reranking.
2. Canonical document version tagging & metadata filtering (`effective_date`, `is_canonical`) after reconciling source discrepancies.
3. Expanded benchmark set + LLM-as-judge faithfulness grading + calibrated reranker abstention threshold.
