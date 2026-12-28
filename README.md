# Logistics Operations RAG Assistant (`vajra`)

Cross-platform **Retrieval-Augmented Generation (RAG)** assistant built for **AeroVelo Logistics Global** operational documents (`dataset/`), completed in [Logistics_Operations_RAG_Assistant_VAJRA.ipynb](Logistics_Operations_RAG_Assistant_VAJRA.ipynb).

The notebook loads and cleans 10 Markdown/PDF documents, runs exploratory analysis, splits content into overlapping chunks, builds a persistent Chroma vector database with `sentence-transformers/all-MiniLM-L6-v2`, answers questions using a grounded LangChain LCEL pipeline (default local **Ollama `llama3.2:3b`**, with one-line **BYOK Gemini API** switching), and evaluates retrieval, answer similarity, and unsupported-query handling.

---

## Project Structure

```text
practice_capstone/
├── Logistics_Operations_RAG_Assistant_VAJRA.ipynb  # Completed & executed solution notebook (Group: vajra)
├── STARTER_Logistics_Operations_RAG_Assistant_Starter.ipynb # Original starter notebook (untouched)
├── RAG Assignment-Logistics Operations Assistant.pdf # Assignment brief & rubric (100 marks)
├── requirements.txt                              # Cross-platform dependencies (PEP 508 Intel Mac pins)
├── .env.example                                  # Safe template for optional GOOGLE_API_KEY
├── report.md                                     # Full checkpoint mapping (5.1 & 5) and test results
├── README.md                                     # This guide
├── chroma_db/                                    # Generated at runtime (rebuilt cleanly on run; do not commit)
└── dataset/                                      # 10 documents across 8 folders (9 .md, 1 .pdf)
    ├── compliance/SOP-COM-015_Regulatory_Breach_Report.md
    ├── finance/FIN-AUTH-101_Authorization_Framework.md
    ├── governance/RGM-2026_Regional_Governance_Matrix.md
    ├── hr/HR-POL-030_Remote_Work_US.md
    ├── hr/HR-POL-030-EMEA_Remote_Work.md
    ├── legal/LEG-GDPR-007_Supplier_Data_Processing.md
    ├── operations/OP-204_Incident_Management_v4.md
    ├── pdfs/RGM-2026_Regional_Governance_Matrix.pdf
    └── supply_chain/
        ├── AVL-PUR-012_Supplier_Qualification.md
        └── BOM-FLT-H2NEX.md
```

---

## Cross-Platform Setup (macOS, Windows, Linux / WSL)

### Prerequisites
- **Python 3.11 or 3.12** (recommended over 3.13 for PyTorch/Chroma wheel compatibility)
- **Ollama** (default local LLM): install from <https://ollama.com> and pull `llama3.2:3b`:
  ```bash
  ollama pull llama3.2:3b
  ```
- **Git / Jupyter** (VS Code Jupyter extension or `jupyter lab` / `notebook`)

### 1. Create a virtual environment & install packages (`requirements.txt`)

All dependencies are listed in [requirements.txt](requirements.txt) using PEP 508 platform markers so one file works across macOS Intel, Apple Silicon, Linux/WSL, and Windows.

#### macOS — Intel (`x86_64`)
PyPI stopped publishing `torch > 2.2.2` wheels for Intel Macs, and `bcrypt 5.x` lacks `x86_64` wheels (requiring Rust to build). `requirements.txt` automatically applies the compatible Intel Mac pins; pass `--only-binary=bcrypt` so pip grabs the prebuilt wheel:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install --only-binary=bcrypt -r requirements.txt
```

#### macOS — Apple Silicon (`arm64`) & Linux / WSL (Ubuntu)
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

> **WSL tip:** Keep the repo inside your WSL filesystem (e.g., `~/practice_capstone`) for faster Chroma/SQLite I/O than `/mnt/c/...`. If Ollama runs on the Windows host instead of inside WSL, either install Ollama directly inside WSL or configure `OLLAMA_HOST` to point to the Windows host address.

#### Windows (PowerShell)
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```
*(If PowerShell blocks script activation, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use Command Prompt: `.venv\Scripts\activate.bat`.)*

### 2. Register the Jupyter kernel & download NLTK stopwords
Run inside the activated `.venv` on any OS:

```bash
python -m ipykernel install --user --name=practice_capstone --display-name "Python (practice_capstone)"
python -c "import nltk; nltk.download('stopwords')"
```

### 3. Optional: Switch to Google Gemini API (BYOK)
1. Install the optional Gemini package in `.venv`:
   ```bash
   pip install -U langchain-google-genai
   ```
2. In the **Configuration** cell of `Logistics_Operations_RAG_Assistant_VAJRA.ipynb`, comment out Ollama and uncomment Gemini:
   ```python
   # LLM_PROVIDER = "ollama"
   LLM_PROVIDER = "gemini"
   ```
3. Provide your key **without ever saving it inside the notebook** (checked in this order):
   - **Local env var:**
     - macOS / Linux / WSL: `export GOOGLE_API_KEY="your-key-here"`
     - Windows PowerShell: `$env:GOOGLE_API_KEY="your-key-here"`
   - **Local `.env` file:** copy `.env.example` to `.env` and fill in `GOOGLE_API_KEY` (loaded automatically by `python-dotenv` in `build_llm()`).
   - **Google Colab:** add `GOOGLE_API_KEY` in Colab **Secrets** (key icon, enable **Notebook access**), then uncomment the **Colab-only** cell right below the Configuration cell.
   - **Interactive prompt:** if none of the above is set, the notebook falls back to `getpass.getpass()`.

> **Never commit `.env`, API keys, or `chroma_db/`** to version control.

### 4. Running on Google Colab

The notebook now **auto-detects Google Colab** (`IN_COLAB`) and automatically installs missing packages (from `requirements.txt` if present, or inline — no manual cell edits needed, and no effect on local runs).

1. **Get the notebook and `dataset/` folder into Colab** (keep the 8 subfolders intact beside the notebook):
   - **Recommended (clone the repo in a new top cell):**
     ```python
     !git clone https://github.com/vaibhavroyste/practice_capstone.git
     %cd practice_capstone
     ```
   - **Or upload manually:** open `Logistics_Operations_RAG_Assistant_VAJRA.ipynb` in Colab and upload `dataset/` (e.g., upload `dataset.zip` and run `!unzip -q dataset.zip -d /content/` so `/content/dataset/` sits beside the notebook). Uploading `requirements.txt` is optional on Colab — the install cell falls back to installing the required packages inline.
2. **Choose your LLM on Colab:**
   - **Gemini BYOK (recommended — Ollama is not pre-installed on Colab):**
     - Click the **key icon (`Secrets`)** in the left sidebar, add **`GOOGLE_API_KEY`**, and toggle **Notebook access** **ON**.
     - In the **Configuration** cell, comment out `LLM_PROVIDER = "ollama"` and uncomment `LLM_PROVIDER = "gemini"`.
     - The **Colab-only Secrets** cell and `langchain-google-genai` installation both run automatically.
   - **Local Ollama (optional):** if you leave `LLM_PROVIDER = "ollama"` on Colab without an active server at `localhost:11434`, `build_llm()` raises a clear message telling you to either switch to Gemini or install/start Ollama (`ollama serve` + `ollama pull llama3.2:3b`).
3. **Run:** Click **Runtime → Run all**. (On Colab GPU runtimes, you may optionally set `EMBEDDING_DEVICE = "cuda"`; `"cpu"` is already fast on this 10-document dataset.)

*(Reminder: keep API keys out of cell code and outputs before submitting.)*

---

## Usage & Reproducible Testing

### Quick Environment Smoke Test
Run inside the activated `.venv` from the `practice_capstone/` root folder:

```bash
ollama list
python -c "import pandas, numpy, matplotlib, tqdm, pypdf, nltk, sklearn, torch, transformers, sentence_transformers, langchain, langchain_core, langchain_community, langchain_text_splitters, langchain_huggingface, langchain_chroma, langchain_ollama, chromadb; print('torch->numpy:', torch.tensor([1.0,2.0]).numpy()); print('ALL IMPORTS OK')"
```

### Cross-Platform Notebook Test Checklist (macOS / Windows / Linux-WSL)
1. Open [Logistics_Operations_RAG_Assistant_VAJRA.ipynb](Logistics_Operations_RAG_Assistant_VAJRA.ipynb) with kernel **`Python (practice_capstone)`**.
2. Click **Restart Kernel & Run All Cells**.
3. Verify each checkpoint passes:
   - [ ] **Config cell** prints the right OS (`Darwin` / `Windows` / `Linux`), Python version, `LLM Provider`, and `Exists: True` for `dataset`.
   - [ ] **Section 1.2.1–1.2.2:** Loads all **10 documents** (9 `.md`, 1 `.pdf`), `metadata_preserved == True` for all 10, zero empty docs, no encoding errors on `€`, `—`, or `ã` (especially on Windows).
   - [ ] **Section 1.3.1–1.3.3:** Prints min/max/avg lengths, 20 most/least frequent non-stop words, 10×10 TF-IDF similarity matrix, and renders all 3 matplotlib charts.
   - [ ] **Section 1.4.1:** Creates **68 chunks**, all `<= 800` chars, unique `chunk_id`s, and prints sample chunk overlap (`75` chars for `SOP-COM-015` chunk 0 → 1).
   - [ ] **Section 2.1.1–2.1.2:** Loads `all-MiniLM-L6-v2` (dim `384`, norm `1.000000`), resets `logistics_rag` cleanly (no Windows SQLite file-lock errors), and asserts **`68` vectors stored**.
   - [ ] **Re-run test:** Re-run Section 2.1.2 once more and confirm the vector count stays **`68`** (not `136`) — verifies no duplicate vectors.
   - [ ] **Section 2.2.1–2.2.2:** Answers the Hydraulic Valve-B demo question with `2,800 psi` and `Tier-3` override, displaying retrieved source filenames.
   - [ ] **Section 3.1.1–3.1.3:** Evaluates all 5 paired questions, prints summary stats + grouped bar chart, and returns the exact abstention message for the unsupported Q4 2025 revenue / aircraft fleet size query.
4. *(Optional BYOK test)* Switch `LLM_PROVIDER = "gemini"`, set `GOOGLE_API_KEY` in the shell (or enter at the `getpass` prompt), re-run from Section 2.2.1 onward, and verify answers & evaluation complete. Remember to switch back to `"ollama"` and clear any sensitive output before submitting.

### Expected Troubleshooting Notes
- **`TqdmWarning: IProgress not found`:** Cosmetic only (occurs when `ipywidgets` isn't installed). Safe to ignore or run `pip install ipywidgets`.
- **Ollama connection error:** Ensure the Ollama service is running (`ollama serve` or launch the desktop app) and `llama3.2:3b` is pulled (`ollama list`).
- **`kernels` pip conflict warning on Intel macOS:** Harmless leftover from resolving `transformers 5.x` before pinning `transformers<4.50` / `huggingface-hub<1.0`; it is unused by this notebook.
- **Submission filename:** The PDF brief suggests `Logisitic_Operation_RAG <your_group_name>.ipynb` (containing a typo for `Logistics`). This repo uses `Logistics_Operations_RAG_Assistant_VAJRA.ipynb` to match the starter naming convention; rename only if your submission portal requires the literal prefix.

---

## Observed Results (Verified on macOS `x86_64`, Python `3.12.10`, `llama3.2:3b`)

All **28 code cells** ran end-to-end on a fresh kernel in ~3 min 6 s (local CPU inference took ~19–22 s per evaluation query):

| Stage | Observed Result |
|---|---|
| **Dataset Loaded & Cleaned** | 10 docs (9 `.md`, 1 `.pdf` / 2 pages), 8 categories, 1–13 chars whitespace removed per file |
| **Document Length (chars)** | Min: `1,394` (`RGM-2026.pdf`) \| Max: `5,599` (`HR-POL-030-EMEA.md`) \| Avg: `4,073.2` \| Total: `40,732` |
| **Document Length (words)** | Min: `186` \| Max: `785` \| Avg: `557.9` \| Total: `5,579` |
| **Non-Stop Word Vocab** | `3,830` tokens, `937` unique words (`372` tied at count `1`; top word: `regional` at `67`) |
| **Top TF-IDF Pairs** | `HR-POL-030-EMEA` vs `US` (`0.8840`); `RGM-2026.md` vs `.pdf` (`0.6412`); `AVL-PUR-012` vs `BOM-FLT-H2NEX` (`0.5113`) |
| **Chunking** | `68` chunks (`chunk_size=800`, `chunk_overlap=120`), lengths `112`–`798` chars (avg `624.8`) |
| **Embeddings & Chroma** | `all-MiniLM-L6-v2` (dim `384`, L2 norm `1.000000`), `68` vectors in `logistics_rag` |
| **Eval: Avg Answer Similarity** | **`0.8397`** (min `0.7411`, max `0.9149`, std `0.0740`) |
| **Eval: Avg Retrieval Similarity** | **`0.6718`** (min `0.4852`, max `0.9151`, std `0.1702`) |
| **Eval: Source Hit Rate (top-4)** | **`100% (5/5)`** |
| **Unsupported Query Handling** | Correctly abstained (*"I could not find sufficient information..."*); top-1 chunk sim was `0.6110` vs supported range `0.5281`–`0.8596` |

### Per-Question Evaluation Breakdown (`ollama: llama3.2:3b`, `temperature=0`)

| # | Topic | Expected Source Hit | Best Matched Chunk Source | Answer Sim | Retrieval Sim |
|---|---|---|---|---:|---:|
| 1 | Supplier Performance | Yes | `AVL-PUR-012_Supplier_Qualification.md` | `0.7978` | `0.4852` |
| 2 | Incident Management | Yes | `RGM-2026_Regional_Governance_Matrix.pdf` | `0.7411` | `0.7699` |
| 3 | Regulatory Reporting | Yes | `SOP-COM-015_Regulatory_Breach_Report.md` | `0.8362` | `0.5826` |
| 4 | Supplier Data Processing | Yes | `LEG-GDPR-007_Supplier_Data_Processing.md` | `0.9149` | `0.9151` |
| 5 | Financial Authorisation | Yes | `FIN-AUTH-101_Authorization_Framework.md` | `0.9086` | `0.6063` |

### Key Limitations Found
- `RGM-2026` exists in both `.md` (`v2026.1`) and `.pdf` (`v1.4`) with differing Americas hubs and Table 2B contents.
- Minor source inconsistencies noted in the conclusion of the notebook (`FIN-AUTH-101` vs `RGM-2026.md` monthly caps, US/EMEA HR stipend arithmetic/currency typos, `LEG-GDPR-007` cross-reference to `FIN-AUTH-101 Section 3`).
- Naive cosine-similarity thresholding alone cannot separate unsupported entity-named queries (`0.6110`) from supported ones (`0.5281`–`0.8596`); the grounded system prompt prevents hallucination.
- Embedding cosine similarity is a diagnostic proxy, not proof of factual accuracy or completeness.
