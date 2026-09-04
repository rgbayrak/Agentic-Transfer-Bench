# Onboarding

Everything a new contributor needs, from "just joined" to "ready to work."
See `README.md` for the reading order — read those first.

**Phase 1 needs no setup beyond a text editor and git.** The environment below is only for the Phase-2 code prototype.

---

## What an "agentic pipeline" is

Start with these reads: 
**Anthropic — "How we built our multi-agent research system"**, <https://www.anthropic.com/engineering/multi-agent-research-system>.
**Building a Scalable, Production-Grade Agentic RAG Pipeline**
https://levelup.gitconnected.com/building-a-scalable-production-grade-agentic-rag-pipeline-1168dcd36260

Three roles:

- **Orchestrator (lead agent).** Takes a high-level question or hypothesis and
  breaks it into smaller, well-defined subtasks. Tracks what's been done and
  what each piece needs, hands subtasks out, and collects the results back.
- **Specialized sub-agents (workers).** Separate agent instances, each pointed
  at one narrow job — find relevant papers, parse a dataset, run an analysis
  script. They can run in parallel when their jobs don't depend on each other.
- **Deterministic tools & APIs.** Plain hard-coded functions or outside services — a literature search, a database query, a script runner, sometimes wired in through MCP (Model Context Protocol). The agents *decide* to call these; the tools *do* the work and return real data, which is what stops the system from making things up.

**Rule of thumb for the whole project: the agent decides, the tool does.**

---

## 1. Accounts and access (do the slow ones first)

- **GitHub account** — required for everyone. You do **not** need write access
  to the main repo; the default workflow is fork → branch → pull request
  (§6 below). Core maintainers who are given write access can branch directly
  instead. If git is rusty: https://docs.github.com/en/get-started/using-git
- **LLM API key** (Phase 2, only the 1–2 people building the agentic decision
  points, e.g. task inference and shift triage) — an Anthropic or OpenAI key.
  Put it in `.env`, never commit it.
- **AI coding assistant** (optional, recommended) — use whatever you already
  have; no need to buy anything for this:
  - **GitHub Copilot** — free tier is thin; Copilot Student is unlimited if you
    qualify via GitHub Education.
  - **OpenAI Codex**, **Cursor**, or **Claude Code** — any of these work.
  - Only the agent-orchestration authors need Claude Code specifically; everyone
    else can use any assistant or none.

---

## 2. PPG datasets

We will work with two open PPG sources with different amounts of domain shift. Which one serves as the lower-shift reference and which as the harder target is a Phase-1 decision (see `docs/case-study-ppg.md` §1). Register each in `configs/datasets.yaml` (created in Phase 2).

| Dataset | Access | Role | Notes |
|---|---|---|---|
| **WildPPG** | [siplab.org](https://siplab.org/projects/WildPPG) (ETH Zurich), open, manual download | wearable PPG, in the wild | Wrist PPG collected outside the lab, ECG reference for HR. Download manually from the project page and inspect the format before assuming anything about it. |
| **OpenNeuro `ds006644`** | OpenNeuro, open, via **DataLad** | scanner-session physiological recordings | Ships `*_physio` files (cardiac / pulse-ox channel) alongside neuroimaging. Far from wearable-PPG pretraining data → potential strong shift. Download only some of the `*physio*` files (§2.1) — the full dataset is VERY large. |

Agentify: When picking up a dataset: fetch it, then inspect the raw format (sampling rate, channel naming, whether labels are sample-aligned or a separate lower-rate stream) **before** writing a parser. PPG datasets vary a lot.

### 2.1 Downloading the OpenNeuro physio data with DataLad

`ds006644` is large, so we don't clone the whole thing. `datalad clone` pulls
only the file tree and metadata; then `datalad get` fetches just the paths you
ask for — here, the BIDS `*_physio.tsv.gz` + `.json` files. **Never run
`datalad get .`** (that pulls the entire dataset, imaging included).

Full step-by-step -  install, clone, locate the physio files, get only those, free space afterward — is in **`docs/public-data-download.md`**.

### 2.2 Downloading the WildPPG physio data

WildPPG has no DataLad/API path: download the archive from the project page by hand into `data/`, then run the inspect step before writing its parser.

---

## 3. Local environment (Phase 2 only)

There is no `requirements.txt` yet — it's added in Phase 2 once we know which
libraries the chosen decision points actually need. Expected core:
`numpy scipy scikit-learn pandas matplotlib`, plus `datalad` (+ system `git` and
`git-annex`) for the OpenNeuro data, `torch` + `huggingface_hub` for the foundation model, an LLM SDK (`anthropic` / `openai`), and `pytest`. The `_physio.tsv.gz` files are plain gzipped TSV — `pandas.read_csv(..., sep="\t")` reads them directly.

```bash
git clone https://github.com/rgbayrak/Agentic-Transfer-Bench
cd Agentic-Transfer-Bench
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
# pip install -r requirements.txt      # once it exists (Phase 2)
# cp .env.example .env                 # once it exists (Phase 2); add your LLM API key if you're building an agentic decision point
```

Python 3.10+ . GPU is optional — PaPaGei-S is small (~5M params); CPU is fine
for a hackathon-scale run, just slower.

---

## 4. Google Colab option (no local GPU)

Also Phase 2 only. `requirements.txt` and any notebooks referenced below are
added once the prototype scope is set.

1. Open a notebook from GitHub via `File > Open notebook > GitHub` and paste the
   repo URL, or upload it.
2. `Runtime > Change runtime type > GPU` (T4 is enough).
3. First cell:
   ```python
   !git clone https://github.com/rgbayrak/Agentic-Transfer-Bench
   %cd Agentic-Transfer-Bench
   !pip install -r requirements.txt
   ```
4. Put secrets in Colab's **Secrets** panel (key icon), read via `os.environ` —
   don't hardcode.
5. DataLad from Colab: `!apt-get -qq install git-annex && pip install datalad`,
   then follow `docs/public-data-download.md`. Save fetched data to mounted
   Drive so it survives a disconnect.
6. Colab free tier disconnects after ~90 min idle — checkpoint long jobs to
   Drive.

---

## 5. Data and model licensing

- **OpenNeuro `ds006644`**: OpenNeuro datasets are released under CC0 (public domain dedication) unless the dataset's own README says otherwise — check it. Data is de-identified by OpenNeuro's terms; still keep derived outputs aggregate and don't try to re-identify participants.
- **WildPPG**: check the ETH SIPLAB terms on the project page before redistributing anything derived.

NEVER commit raw dataset content to the repo (it's gitignored under `data/`); share via a drive link in the team channel.

- **PaPaGei weights**: released by Nokia Bell Labs under the terms in their repo fine for research use; check LICENSE before any commercial use.

---

## 6. Git workflow (fork → branch → pull request)

We never push straight to `main`. Every change — docs or code — arrives as a pull request (PR) that someone else reviews and merges. This is the "2 branches + PRs" level of git; if you've done it once you're fine, and the steps below are the whole thing.

### One-time setup

1. On GitHub, open https://github.com/rgbayrak/Agentic-Transfer-Bench and click
   **Fork** (top right). You now have
   `https://github.com/<you>/Agentic-Transfer-Bench`.
2. Clone **your fork** and point it at the shared repo as `upstream`:
   ```bash
   git clone https://github.com/<you>/Agentic-Transfer-Bench
   cd Agentic-Transfer-Bench
   git remote add upstream https://github.com/rgbayrak/Agentic-Transfer-Bench
   git remote -v          # origin = your fork, upstream = shared repo
   ```

*(Core maintainers with write access can skip the fork: clone the main repo directly, and `origin` is the shared repo. Everything else below is identical, just replace `origin` where it says to push.)*

### Rules that keep this smooth

- **Small PRs.** One task, ideally under ~300 changed lines. A giant PR is hard
  to review and blocks others.
- **Never commit** large files (datasets, checkpoints, model weights) or
  secrets (`.env`, API keys). Large files are gitignored; share them via a
  drive link in the team channel.
- **Rebase or merge `upstream/main`** into a long-running branch if it drifts,
  so the PR stays mergeable:
  ```bash
  git fetch upstream && git merge upstream/main   # (or: git rebase upstream/main)
  ```
- **Config in `configs/`**, never hardcoded (Phase 2).
- Everyone who lands a PR gets a `CONTRIBUTORS.md` entry and co-authorship.
