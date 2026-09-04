# Case Study: Adapting a PPG Foundation Model to a New Dataset

> We use this pipeline as a concrete testbed for the concepts in
> `agentic-pipelines.md`. The point is not to ship the pipeline — it's to find
> out, step by step, **where it's worth using an AI agent and where a plain
> rule would do just as well.**

---

## 1. The task

We have an open PPG foundation model called PaPaGei, and a new dataset it hasn't seen. The question: how much retraining does the model need, based on how different this new dataset looks from what it originally learned on? And does that choice actually pay off compared to just using the model as-is?

You first run PaPaGei on the new dataset as-is, then compare that with progressively stronger adaptation strategies. For example, for each dataset:
  
  - Baseline: frozen PaPaGei, no fine-tuning
  - Light adaptation: train only a small prediction head or adapter
  - Stronger adaptation: partial or full fine-tuning

We're using two datasets that differ in how close they are to the wrist-worn PPG data the model was trained on: **WildPPG** (a wristband, recorded out in the real world) and **OpenNeuro `ds006644`** (recordings taken during an MRI session, from a pulse-oximeter clipped on a finger). One of the first things we need to decide is which of these two counts as the "easy, close to home" case and which counts as the "hard, further away" case.

---

## 2. EXAMPLE Decision map

For each step below: should a human-written rule handle it, or does it need an AI agent making a judgment call? We write down our guess (**hypothesis**) and how we'd actually check it. The last column gets filled in after we've built and run the thing (Phase 2).

| # | Step | Our call | Our guess, and why | How we'd check it | Verdict (after building it) |
|---|---|---|---|---|---|
| 1 | Download the dataset (an automated tool for `ds006644`; downloaded by hand for WildPPG) | Plain rule | We already know exactly where the file lives — nothing to decide | n/a | |
| 2 | Look at the raw files and figure out what's in them | Rule for scanning, judgment for interpreting | Telling what *type* of file something is, is mechanical; making sense of an unfamiliar layout takes judgment | Try it on both datasets — one comes with a description file explaining its columns, the other doesn't. Can a simple rule-based scan figure out the layout on its own, or does it need the LLM? | |
| 3 | Write the code that reads a given dataset's format | **AI agent** | You can't list every possible file format ahead of time; the LLM can look at what a scan found and write the reading rules itself, then fix its own mistakes if something doesn't check out | Test it on WildPPG, which it hasn't seen before. Does it come up with a working way to read the file, and does the result pass basic sanity checks (values in a realistic physiological range), within a few tries? | |
| 4 | Clean up the signal (fix the sample rate, cut it into windows, normalize it) | Plain rule | Standard signal-processing math — once we know the sample rate and window size, there's nothing left to decide | n/a | |
| 5 | Figure out what kind of prediction task this is (a number to predict, or a category) | **AI agent, or just a rule?** | A short rule that just looks at what kind of label the data has should cover nearly every case; the LLM probably doesn't add anything here | Build both versions. Test them on datasets where we already know the right answer by hand. If the plain rule keeps up, the AI agent isn't earning its keep here | |
| 6 | Run the data through the model to get its internal representation | Plain rule | Just running data through the model once — nothing to decide | n/a | |
| 7 | Measure how different the two datasets are | Plain rule | Standard statistical formulas for comparing two datasets — no judgment calls, just math | n/a | |
| 8 | Decide how much retraining the model needs, based on that difference | **AI agent, or a lookup table?** | A simple lookup table (if the difference score is this high, do that) probably works as well as the LLM, and it's easier to double-check | Build both. Which one picks the approach that gets the best result for the compute it spends? Does the LLM's explanation ever catch a case the lookup table gets wrong? | |
| 9 | Plan the retraining details (how long to train, how fast to learn, how much to adjust) | **AI agent** | Balancing "how different is the data," "how much compute do we have," and "how much time is left" is a fuzzy enough call that judgment helps | Try it under two different budgets; see if the plan makes sense, and whether a one-size-fits-all recipe would have done worse | |
| 10 | Actually run the retraining | Plain rule | Just running the training loop — nothing left to decide once the plan is set | n/a | |
| 11 | Write up what happened | **AI agent** | Writing a plain-English summary of a run is exactly what LLMs are good at | Read it. Is it accurate? Does it get any number wrong? | |

---

## 3. Safety nets we'll build no matter what

- Every step where an AI agent makes a call writes down what it decided, why, and what it was looking at when it decided — so nothing is a silent, unexplained choice.
- Every AI-agent step has a plain-rule backup that kicks in automatically if the agent errors out or takes too long.
- The whole run has a hard limit on how many steps, how much LLM usage, and how much real time it's allowed to take.
- A small test suite double-checks the "how different are these datasets" math makes sense (e.g., comparing a dataset to itself should show ~zero difference; scrambling the labels should look like random guessing), this runs automatically and has to pass before any related change is accepted.

## 4. What "done" looks like for this case study

The verdict column above filled in, plus a short findings write-up covering steps #3, #5, #8, and #9: what we expected, what actually happened, and what we'd recommend to someone else building a similar pipeline.
