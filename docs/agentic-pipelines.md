# What Is an Agentic Pipeline?

> Working document. The goal is for the team to be able to explain this concept
> in our own words, decide where it applies, and know how to tell whether it
> actually helped. Edit freely — replace anything that doesn't match what we
> find.

We will make edits on hackmd and sync it to GitHub
https://hackmd.io/@jnVyRasSS1q3xeyw9GH6TQ/S1WP1WCHJx

<img src="../images/question.png" width="600" alt="Description">


---

## 1. The spectrum: from script to agent

Agentic is not binary. It’s a spectrum of how the system decides what happens next.

For example:

Non-agentic: Fetch data → preprocess → train model → evaluate
The steps are predetermined.
Agentic: Fetch data → inspect results → decide what to do next → take action → inspect again → decide...
Deterministic → Hybrid → Agentic

Deterministic: The workflow decides what happens next.
Hybrid: The workflow fixes some steps, while an agent decides others.
Agentic: The agent has broad control over what happens next.

| Level | What decides control flow | Example | Determinism |
|---|---|---|---|
| **0. Script / DAG** | A human, ahead of time | bash script, Makefile, Airflow DAG, `sklearn.Pipeline` | Total |
| **1. Configurable pipeline** | A human, via flags/config | `--task regression` switches a branch | Total |
| **2. Pipeline with an ML router** | A trained model fills one slot (e.g. classify → route) | a classifier picks which downstream branch | High |
| **3. Agentic step** | An LLM in a loop, at runtime, given a goal + tools | "figure out how to parse this dataset" | Low at that step |
| **4. Multi-agent system** | Several LLM loops coordinating | planner + workers + critic | Low |

**The inversion that matters:** 
> In a script, the human writes the control flow and the computer executes it. 
> In an agentic pipeline, the human writes the **tools, the goal, and the guardrails**, and the *model* writes the control flow.


---

## 2. Anatomy of an agent

An agent = **model + loop + tools + context/memory + stopping condition**.

- **Model** — the LLM doing the reasoning.
- **Loop** — think → act → observe → repeat (the ReAct pattern).
- **Tools** — typed functions the model may call. The tool *does* the work; the model *decides* to call it and with what arguments.
- **Context / memory** — everything the model can see: the goal, prior steps, tool outputs, retrieved documents, a scratchpad or shared state object.
- **Stopping condition** — goal met, budget (steps / tokens / time) exhausted, unrecoverable error, or human interrupt.

Remove the loop and you have a single LLM call. Remove the tools and you have a chatbot. Remove the stopping condition and you have a runaway process.

---

## 3. Vocabulary (use these words consistently)

| Term | Definition | Has an LLM inside? | PPG example |
|---|---|---|---|
| **Tool** | Deterministic function, typed I/O, does one thing | No (usually) | `compute_mmd(a, b) -> float` |
| **Skill** | A capability = prompt + a small bundle of tools + a policy for using them; invoked to reach a sub-goal | Yes | "format-discovery": inspect raw files → propose a parser spec → validate → retry |
| **Agent** | The loop that chooses which skill/tool to invoke next toward the overall goal | Yes | the controller loop |
| **Orchestrator** | Coordinates multiple agents/skills; owns the shared state | Depends | orchestrator–workers setup |

---

## 4. When does agency actually help?

Reach for an agent when the decision is:

- **Open-ended** — you can't enumerate the cases ahead of time (*"parse an arbitrary dataset format you've never seen"*).
- **Context-dependent** — the right choice depends on inspecting intermediate results, not just the initial inputs.
- **Judgment-heavy** — it means fusing several noisy signals into one call (*"is this shift big enough to justify fine-tuning?"*).
- **Language- or knowledge-heavy** — needs world knowledge or natural-language understanding (reading a dataset README, writing a summary).

Agency is a **liability** when:

- The rule is known and stable → just write the `if`.
- The step is numeric / deterministic → write the function.
- Errors are expensive and hard to detect → you want determinism + tests.
- The task is high-volume and latency/cost-sensitive.

**Design principle:** *deterministic by default; agentic only at the decision points that are genuinely open. Every agentic step gets a deterministic fallback.*

A recurring question for our case study: **is this step really open-ended, or
does a 5-line rule cover 95% of cases?** Answering that per step *is* a finding.

---

## 5. Patterns

| Pattern | Shape | When |
|---|---|---|
| **Tool-use loop (ReAct)** | One agent interleaves reasoning + tool calls | Single open-ended sub-task |
| **Router** | Agent classifies input → dispatches to a fixed downstream path | Minimal agency; you mostly know the branches |
| **Plan-then-execute** | Agent writes a plan, then executes it (optionally re-plans) | Multi-step tasks with sub-goals |
| **Orchestrator–workers** | One planner delegates typed sub-tasks to focused workers | Sub-tasks are independent and specialised |
| **Reflection / critic** | A second agent reviews the first's output before it's accepted | Output quality matters, mistakes are subtle |
| **Blackboard** | Agents communicate only through shared state | Loose coupling, easy to add/remove steps |

---

## 6. Anti-patterns

- **Agentic where a rule would do** — nondeterminism with no upside.
- **No fallback** — the pipeline dies when the model errors or times out.
- **Unbounded loops** — no step / cost / time budget.
- **Unobservable decisions** — you can't tell *why* it did what it did. Every decision needs a logged rationale.
- **Tool soup** — 40 tools, the model picks the wrong ones. Keep tool sets small and each description sharp.
- **Agent doing arithmetic** — LLMs are unreliable at math; give it a tool.
- **Model judging its own work** — no independent verification.

---

## 7. How to evaluate an agentic pipeline

Don't just ask "did it work". Measure:

| Dimension | Question | How |
|---|---|---|
| **Outcome** | Did it achieve the goal? | task metric (e.g. HR MAE) |
| **Decision quality** | Were the agent's *choices* right? | compare each decision against a human-labelled "correct choice" per case |
| **Cost** | What did it take? | tokens, $, wall-clock, step count |
| **Reproducibility** | Same input → same decisions? | run N times, measure decision variance |
| **Transparency** | Can a human audit every decision? | is there a rationale log? |

The comparison that makes a finding: **agentic variant vs deterministic baseline** at the same decision point, scored on outcome *and* cost.

---

## 8. Reading list

I added the papers that I found interesting and potentially relevant. Pick 2–3 each. For every item write a 2–3 sentence bibliography entry: *what did this contribute to our understanding, and does it change anything in §1–7?*

### Tier 1a — neuro (skim these first)

| # | Source | Link | Why it's here | Assigned to | Notes |
|---|---|---|---|---|---|
| 1 | NEURA: A proof-carrying framework for hallucination-resistant neuroimaging automation | https://www.biorxiv.org/content/10.64898/2026.04.27.721217v2 | | | |
| 2 | NeuroAgent: LLM Agents for Multimodal Neuroimaging Analysis and Research | https://arxiv.org/abs/2605.06584 | | | |
| 3 | CyberNeuro: A Privacy-Preserving Agentic Workbench for Cohort-Scale Neuroimage and Clinical Data Analysis | https://arxiv.org/pdf/2607.28841 | | | |
| 4 | *Add literature as we find relevant* | | | | |

### Tier 1b — agentic (skim these first)

| # | Source | Link | Why it's here | Assigned to | Notes |
|---|---|---|---|---|---|
| 5 | Building effective agents | https://www.anthropic.com/engineering/building-effective-agents | | | |
| 6 | Claude Code Ultimate Guide | https://github.com/FlorianBruniaux/claude-code-ultimate-guide | | | |
| 7 | *Add literature as we find relevant* | | | | |


### Tier 2 — dataset shift & domain adaptation

| # | Source | Link | Why it's here | Assigned to | Notes |
|---|---|---|---|---|---|
| 1 | Pillai et al. — *PaPaGei: Open Foundation Models for Optical Physiological Signals* (2024) | arxiv.org/abs/2410.20542 | The model we adapt. Read for the expected input spec (sampling rate, window length, normalization) and the frozen-probe evaluation protocol. | | |
| 2 | A continuous real-world dataset comprising wearable-based heart rate variability alongside sleep diaries | https://www.nature.com/articles/s41597-025-05801-3 | To understand what people do when looking at dataset similarity. | | |
| 3 | *Add literature as we find relevant* | | | | |

---

The concrete, numbered version of this pipeline — the one we actually build
and test against — lives in `docs/case-study-ppg.md` §2. That table is the
single source of truth for step order and deterministic/agentic calls; don't
maintain a second diagram here.

## 9. Our one-sentence definition (fill in after Phase 1)

> _An agentic pipeline is ______________________________________________._

## 10. Open questions we still have

- (list them here as they come up)
