# Task List

**This is a research-and-documentation project first, a coding project second.**
None of us can currently define "agentic pipeline" — Phase 1 fixes that and writes it down. Phase 2 is a small code prototype whose only job is to produce evidence for the questions Phase 1 raises.

Deliverables, in priority order:
1. `docs/agentic-pipelines.md` — the concept, in our own words (primer).
2. `docs/case-study-ppg.md` — decision map: where does agency belong in our PPG pipeline, and why?
3. A findings write-up — after the prototype: did agency beat the deterministic baseline at each point we tested? at what cost? (file/format TBD in Phase 1)
4. Annotated bibliography (inside `agentic-pipelines.md` §8).
5. Code prototype: a minimal pipeline with 1–2 steps built **both ways** + a decision log + a tiny eval harness. 

---

## Phase 1 — Understand & document

### Day 1 AM — read and draft (everyone, in parallel)

- [ ] Split the reading list (`agentic-pipelines.md` §8): each person takes 2–3 sources
- [ ] Each person writes their bibliography entries (2–3 sentences: what did we learn from this source?)
- [ ] Each person drafts one section of `agentic-pipelines.md`:
  - [ ] §1 the script→agent spectrum
  - [ ] §2 anatomy of an agent
  - [ ] §3 vocabulary (tool / skill / agent / orchestrator)
  - [ ] §4 when agency helps vs hurts
  - [ ] §5-6 patterns and anti-patterns
  - [ ] §7 how to evaluate an agentic pipeline
- [ ] **Midday sync (30 min):** reconcile definitions, agree on §9 the one-sentence definition, list §10 open questions

### Day 1 AM — the case study (as a group)

- [ ] Walk `docs/case-study-ppg.md` §2 decision map row by row. For each step:
      deterministic or agentic? Write the **hypothesis** and **how we'd test
      it**
- [ ] Pin down the two rows we most want to test (currently #5 task inference,
      #8 shift triage — the "agentic or just a rule?" cases)
- [ ] Agree the **eval criteria** we'll use tomorrow (outcome metric, decision-
      quality check, cost accounting) — sketch the summary table these results
      will land in
- [ ] Decide the minimal prototype scope: which 1–2 decision points, which 2
      datasets, deterministic backbone needed to support them

### Day 1 PM — Phase 1 checkpoint (this is the fallback deliverable)

- [ ] `agentic-pipelines.md` v1 committed — readable, in our words
- [ ] `case-study-ppg.md` decision map filled in (hypotheses + test plans)
- [ ] Findings summary table sketched — rows and columns defined
- [ ] **Commit + tag `phase1-docs`.** Even with zero code, the project has
      produced something defensible.

---

## Phase 2 — Validate with a code prototype

Scope is deliberately small. The code exists to produce the findings write-up.

### Day 1 PM — deterministic backbone (scaffolding, not the contribution)

- [ ] Shared contract: `pipeline/types.py` + `pipeline/tools.py` stubs
- [ ] Synthetic-data fixture so everything runs offline
- [ ] `fetch_dataset` + `parse_dataset` for WildPPG and OpenNeuro `ds006644`
      (DataLad; see `docs/ONBOARDING.md` §2.1)
- [ ] `preprocess` (resample / window / normalize)
- [ ] `load_fm("papagei-s")` + `Encoder.embed`
- [ ] `compute_shift` (MMD + proxy-A-distance + PSI + label-KL) + sanity suite
- [ ] `train_linear_probe` with **subject-wise** CV — PPG windows from the same
      person leak identity, so every split/fold must key on subject id, never
      row index

### Day 2 EOD — build the tested steps both ways

- [ ] Decision log: every step writes `{step, choice, rationale, inputs_seen}`
      to `RunState.decisions`
- [ ] **Decision point #5 (task inference):** deterministic rule *and* an LLM
      skill; run both on a set of datasets with a human-labelled correct answer
- [ ] **Decision point #8 (shift triage):** threshold table *and* an LLM skill;
      score each recipe choice by final metric per unit compute
- [ ] (If time) #3 format discovery — agentic only, measure retries / failures

### Post-BrainHack — verification checkpoint (gates the write-up)

Do not start writing up findings until every tested decision point (#5, #8,
and #3 if attempted) clears this list. A run that fails a box gets fixed, or
its result is marked provisional below rather than reported as a clean win.

- [ ] Shift-metric sanity suite green
- [ ] Decision log has a complete `{step, choice, rationale, inputs_seen}`
      entry for every agentic call — no silent gaps
- [ ] Reproducibility: reran each tested point ≥2× on the same input, decision
      variance recorded
- [ ] No group leakage: `train_linear_probe` calls verified to split on
      subject `groups`, not row index
- [ ] Cost accounting (tokens / $ / wall-clock) logged for every agentic run
- [ ] Robustness: one fault-injection run per agentic step confirms the
      deterministic fallback actually fires

### Post-BrainHack — findings + write-up

- [ ] Run both variants on 2 datasets; record outcome, decision quality, cost
- [ ] Write up findings — one section per tested decision point
- [ ] Write the run report (`render_report`) with the decision log included
- [ ] 3 slides: **"what we learned about when a pipeline should be agentic"** —
      lead with the finding, PPG is the example
- [ ] Backup demo GIF (live downloads / API can fail during judging)
- [ ] Confirm the `phase1-docs` tag is still intact and presentable

