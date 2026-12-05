# Part 2 · Day 2 — AI Evaluation Frameworks Beyond Accuracy Thresholds

**Date completed:** 2026-11-28 · **Time spent:** ~5 hours

## Success criteria

| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| Understands why AI evals differ from traditional QA | Yes | [Why AI evals differ from QA](#why-ai-evals-differ-from-traditional-qa) |
| Knows the core evaluation approaches and when each fits | Yes | [Core evaluation approaches](#core-evaluation-approaches-and-when-each-fits) · [Exercise 2](#exercise-2-component-wise-evaluation-of-the-pipeline) |
| Builds a test set from real inputs including edge cases | Yes | [Exercise 3](#exercise-3-golden-test-set-and-review-cadence) |
| Understands component-wise evaluation for pipelines | Yes | [Component-wise evaluation](#component-wise-evaluation-for-multi-step-pipelines) · [Exercise 2](#exercise-2-component-wise-evaluation-of-the-pipeline) |
| Knows the common evaluation failure modes | Yes | [Common evaluation failure modes](#common-evaluation-failure-modes) |
| Shows what a single accuracy figure hides in a real product | Yes | [Exercise 1](#exercise-1-what-a-single-headline-accuracy-figure-hides) |
| Defines a golden test set and review cadence | Yes | [Exercise 3](#exercise-3-golden-test-set-and-review-cadence) |
| Presents both days' work with reasoning | Partly | [Exercise 5](#exercise-5-presenting-day-1-and-day-2-to-my-buddy): talk track ready, to be presented to my buddy |

## Key learnings

### Why AI evals differ from traditional QA

*Sources: AI Evals for Product Managers (Productboard), A Guide on Implementing Effective AI Evaluations (Mind the Product)*

| Traditional QA | AI evals |
| --- | --- |
| Deterministic: input X always gives Y | **Probabilistic:** the same input can give different outputs |
| Clear pass or fail | Quality on several dimensions (accuracy, relevance, tone, safety) on a **scale** |
| Tests follow fixed paths | Models can take many paths. Improvement relies on data. |
| Written once, re-run | **Evolve continuously** as models, prompts and users change |

- **AI fails in subtle ways:** hallucinations, drift, and a prompt that works today breaking after a model update.
- **Productboard's analogy:** testing software is checking a train stays on its tracks. Evaluating an LLM is judging a driver in a busy city.
- **Evals are about decisions, not just QA.** Every AI feature makes decisions on the business's behalf, so the PM must define what "good" means. That's product judgement, not just engineering.
- **A single accuracy number hides *where* and *why* a system fails.** It averages strong and weak segments into one comforting figure.

### Core evaluation approaches, and when each fits

| Approach | What it is | Best for | Watch out for |
| --- | --- | --- | --- |
| **Human evaluation** | Experts or users rate outputs (ratings, thumbs up or down) | High-stakes decisions, gold-standard labels, judging tone | Slow, costly, inconsistent between raters |
| **LLM-as-judge** | Another LLM scores outputs against a rubric | Scaling judgement-based checks consistently | Must be calibrated against humans regularly |
| **Grounded evaluation** | Compare outputs with a source of truth (documents, databases, known answers) | Factual accuracy, citations, summaries | Needs a reliable source of truth |
| **Code-based assertions** | Programmatic checks of format, validity, required fields | Structured outputs, such as valid SQL or JSON schemas | Can't judge meaning or tone |

**The 4-part eval prompt (Aman Khan):** **role** (who judges) → **context** (product, users, brand, data) → **goal** (exactly what to assess) → **labels** (what each score means). Labels are where consistency comes from.

### Component-wise evaluation for multi-step pipelines

- **Evaluate each step, not just the end result.** If only the final output is checked, a failure is visible but its *step* isn't, so the team can't fix it.
- **Productboard's framing:** evals apply "at every layer: retrieval, generation, tone, compliance."
- **Mind the Product's approach:** different dimensions get different auto-raters. Intent and relevance use LLM judges, product accuracy uses database checks, and conversation flow combines humans and automation.

### Common evaluation failure modes

1. **Over-reliance on automated metrics or LLM judges:** they drift from what users care about unless validated against human judgement.
2. **Stale test data:** a test set that no longer reflects real usage keeps passing while customers struggle.
3. **Evaluating only the end-to-end result:** you see that it failed, but not where.
4. **Synthetic-only test cases:** they miss real users' typos, ambiguity and unexpected inputs.
5. **Vague criteria:** without a rubric with defined labels, scores aren't consistent.
6. **Neglecting edge cases:** easy cases inflate the score.
7. **"All evals pass, but customers aren't happy"** (Ian Cairns): evals designed in a room, not from observed failures.

**What to do instead:** start from production data, write evals for each *observed* failure type, include hard cases on purpose, and keep updating the set (Productboard's 5 steps: find failure modes → define "good" → write the eval → test on real data → iterate weekly).

## Exercises

### Exercise 1: What a single headline accuracy figure hides

**The product:** at my previous company, I architected LLM workflows for **AI-led ledger interpretation** in a QuickBooks-integrated financial analytics product. It classifies ledger lines into the categories the KPIs depend on, and we reported it with **a single headline accuracy figure**.

*The real figure is internal to my previous company, so it isn't shown here. Everything below, including the 91.6% headline, is an illustrative reconstruction of the kinds of segments such a figure averages, not the original data.*

**1. By input type**

![Classification accuracy by input type: standard accounts 97%, renamed accounts 82%, vague journal entries 80%, intercompany and multi-currency 60%. Headline 91.6%, dollar-weighted 86.6%.](assets/day-02-accuracy-breakdown.png)

| Input type | Lines | Accuracy | Dollar value of lines *(illustrative)* | Dollar value classified correctly | Why it fails |
| --- | --- | --- | --- | --- | --- |
| Standard chart of accounts | 7,000 | 97% | $5.5M | $5.335M | Rarely fails |
| Renamed or custom accounts | 1,500 | 82% | $1.5M | $1.23M | Account names that differ from standard terms ("Owner Draws – Misc") |
| Journal entries with vague memos | 1,200 | 80% | $1.5M | $1.2M | Little text for the model to use ("adj," "reclass") |
| Intercompany and multi-currency | 300 | 60% | $1.5M | $0.9M | The same transaction can look like revenue *or* a transfer |
| **Headline (by line count)** | **10,000** | **91.6%** | **$10.0M** | **$8.665M** | 9,160 of 10,000 lines correct |
| **Weighted by dollar value** | | | | **86.6%** | $8.665M ÷ $10.0M. The weak segments hold 45% of the value but only 30% of the lines. |

**2. By step:** the 91.6% only measured the *classification* step. Nothing measured whether the **final KPI** was right, or whether the **written insight** stated the numbers correctly. A correct classification can still produce a wrong KPI if an earlier mapping step dropped a sub-account.

**3. By customer:** a healthy average can hide one company at 70%. For that company, *every* dashboard is wrong, and that's the customer most likely to churn.

**What the number hides, in one line:** it averages away the hard cases, ignores money at stake, measures one step of a five-step pipeline, and hides the worst-served customers.

**What I'd report instead:**

- accuracy by input type and by customer (worst decile)
- dollar-weighted accuracy
- per-step scores
- end-to-end KPI correctness against expected values (Part 2 Day 1's root-cause fix)

### Exercise 2: Component-wise evaluation of the pipeline

**What I did:** broke the ledger-to-insight pipeline into steps and chose an evaluation approach for each.

```mermaid
flowchart LR
    S1["1. Ingest QuickBooks<br/>ledger"] --> S2["2. Map chart of<br/>accounts"]
    S2 --> S3["3. Classify ledger<br/>lines (LLM)"]
    S3 --> S4["4. Calculate<br/>KPIs"]
    S4 --> S5["5. Write insight<br/>narrative (LLM)"]
    S1 -.- E1["Code: row counts and<br/>totals match the source"]
    S2 -.- E2["Grounded: mapping vs<br/>finance-verified map"]
    S3 -.- E3["Grounded + human:<br/>golden labels, by segment"]
    S4 -.- E4["Code: KPI vs<br/>expected values"]
    S5 -.- E5["LLM-as-judge + human:<br/>faithful to the numbers"]
```

| Step | What can go wrong | Approach | Metric |
| --- | --- | --- | --- |
| 1. Ingest | Missing rows or wrong totals | **Code assertion** | Row count and debit/credit totals match the source, 100% required |
| 2. Map accounts | Sub-accounts dropped or mis-mapped | **Grounded** against a finance-verified mapping | % of accounts correctly mapped, per customer |
| 3. Classify lines | Wrong category on unusual lines | **Grounded** against golden labels, plus **human** review of disagreements | Accuracy by segment, dollar-weighted accuracy |
| 4. Calculate KPIs | Formula or data errors | **Code assertion** against expected values | % of KPIs exactly matching expected values |
| 5. Write narrative | States a number that's not on the dashboard, or overclaims | **LLM-as-judge**, calibrated monthly with **human** review | Faithfulness score (rubric below) |

**LLM-as-judge prompt for step 5 (4-part framework):**

> **Role:** You are a senior financial analyst who reviews written KPI insights for CFOs.
>
> **Context:** Our product writes short insights for CFOs and finance teams from their QuickBooks data. Users rely on them to brief leadership, so every number must match the dashboard, and the insight must not overstate causes. Data: [KPI table] [Generated insight]
>
> **Goal:** Assess whether the insight (1) states only numbers that appear in the KPI table, (2) describes the direction of change correctly, (3) avoids claiming causes that the data doesn't show, and (4) is clear to a non-technical CFO.
>
> **Labels:**
> - 5 = all numbers exact, directions correct, no unsupported causes, clear
> - 3 = numbers correct, but wording overstates certainty or is unclear
> - 1 = any number not in the KPI table, or a wrong direction of change (an unforgivable error)
>
> Answer with a single number.

**Why each step needs its own eval:** if step 2 drops a sub-account, steps 3–5 can all "pass" on what they receive, and the CFO still sees a wrong number. Only a step-level check shows *where* to fix.

### Exercise 3: Golden test set and review cadence

**Golden test set:** built from **real, anonymized production ledger lines**, not synthetic examples, and stratified so the hard cases are deliberately over-represented.

| Slice | Share of set | Lines | Why it's included |
| --- | --- | --- | --- |
| Standard accounts | 40% | 400 | Catches regressions on the common case |
| Renamed or custom accounts | 20% | 200 | A known weak segment |
| Vague journal entries ("adj," "reclass") | 15% | 150 | A known weak segment |
| Intercompany and multi-currency | 10% | 100 | High value, highest error rate |
| Negative amounts, refunds and reversals | 5% | 50 | An easy-to-miss **edge case** |
| Year-end adjustments | 5% | 50 | Rare, but they distort annual KPIs |
| Out-of-scope or malformed input (an export from another tool) | 5% | 50 | Checks the system says "can't classify" instead of guessing |
| **Total** | **100%** | **1,000** | |

**How it's built and kept fresh:**

- **Size:** about 1,000 lines from around 30 real customers, so even the smallest slice has 50 examples, the minimum Mind the Product suggests (50–100 per dimension). To keep labelling manageable, the weak and edge-case slices are labelled first, and the standard slice grows over time.
- **Labels:** each line labelled by two finance reviewers. Disagreements are resolved by a senior reviewer and kept as "hard cases."
- **End-to-end set:** 10 customers' full ledgers, with finance-verified expected KPI values and the key facts each insight should state.
- **Growing from failures:** every production error that gets past us becomes a new golden case within a week (Ian Cairns: build evals from observed failures).
- **Versioning:** the set is versioned. Results are always reported with the set version, so a "better score" can't simply mean an easier set.
- **Keeping it current:** stale cases are retired each quarter, and a small hold-out set is never used for prompt tuning.
- **Privacy:** no personal or company-identifying data in the set.

**Review cadence:**

| When | What | Who |
| --- | --- | --- |
| **Every prompt or model change** | All automated evals (code checks, grounded checks, LLM judge) on the golden set. A drop in any segment blocks the release. | Engineers (automated in CI) |
| **Weekly** | Human review of 50 production samples, weighted to low-confidence and high-value lines. New failures are added to the set. | PM + finance reviewer + engineer |
| **Monthly** | Calibrate the LLM judge: compare 50 of its scores with human scores, and adjust the rubric if they diverge | PM + engineer |
| **Monthly** | Golden set refresh with new production cases | PM + finance reviewer |
| **Before each major release** | A full end-to-end review against expected KPI values and narrative facts | Whole team |
| **Quarterly** | Rubric review with finance: is "good" still the right definition? | PM + finance lead |
| **Ad hoc** | Any spike in user corrections or support tickets triggers an investigation and a root-cause analysis (Part 2 Day 1) | PM |

### Exercise 4: How evals connect to the Day 1 root-cause work

| Day 1 finding | Day 2 eval that prevents it recurring |
| --- | --- |
| Root cause: financial verification was a final stage | Step 4 code assertions run on every change, so verification happens continuously |
| Root cause: no worked examples with expected values | The end-to-end golden set *is* the worked examples, finance-verified |
| Contributing factor: QuickBooks account variety found late | The "renamed or custom accounts" slice is deliberately over-represented |
| Contributing factor: all KPIs tested as one batch | Per-step, per-KPI scores make each piece independently checkable |

### Exercise 5: Presenting Day 1 and Day 2 to my buddy

**What I did:** prepared a 12-minute walkthrough of both days' work, focused on the reasoning.

| # | Topic | The reasoning I'll give |
| --- | --- | --- |
| 1 | The recurring problem | KPI errors found late is a **symptom**. I show why I didn't stop there. |
| 2 | 5 Whys | Each answer has evidence, and the chain stops at something the team controls: the Definition of Done |
| 3 | Fishbone | What I *left out* (the "wishbone" check) matters as much as what's in |
| 4 | Escalation | Facts → impact → options → recommendation, sent jointly. Why option B beats a risky overnight fix. |
| 5 | What one headline figure hides | Segments, dollar-weighting, steps and customers, all in one chart |
| 6 | Per-step evals | Why each pipeline step needs its own eval and approach |
| 7 | Golden set and cadence | Built from real failures, versioned, and reviewed weekly. How it closes Day 1's root cause. |

**Questions I expect:**

- *"Isn't 91.6% good enough?"* → Not when the 10% clusters in the highest-value lines and a few customers. That's where trust and renewals are lost.
- *"Why not just use an LLM judge for everything?"* → Judges drift. Where a source of truth exists (totals, KPIs), code and grounded checks are cheaper and exact.

## Reflection

On my current client engagement, root-cause rigour will matter most when something looks like an "AI problem." A dip in output quality can come from how the source data arrives just as easily as from the AI step itself, and Day 1 taught me not to report the symptom as the cause. Evaluation rigour will matter most in exactly the kind of multi-step pipeline Exercise 2 describes, where data passes through several steps before a result is produced. A healthy overall figure could hide a weak data source, an unusual input format, or a step that quietly drops information. And where low-confidence results go to human review, the evals also need to check that the confidence scores themselves can be trusted, not just the results. As I'm still early on the product, my first step is to learn which steps the team already evaluates and how, then suggest per-segment and per-step views where a single figure is used today.

## AI use

- **Tools:** Claude.
- **Used for:**
  - structuring my notes into this template and drafting tables
  - drafting the accuracy breakdown, pipeline evals, judge prompt, golden set and cadence from my own product context
  - **generating the Mermaid pipeline diagram in Exercise 2**
  - **generating the accuracy-breakdown chart image in Exercise 1** (made with Python from illustrative numbers)
  - checking that every success criterion has evidence
- **What I checked and corrected:**
  - Checked the evaluation approaches, the 4-part eval prompt and the failure modes against Productboard and Mind the Product.
  - Re-checked the arithmetic (91.6% headline, 86.6% dollar-weighted).
  - The ledger-interpretation context is from my own previous work. The real accuracy figure is left out because it's internal. All numbers here, including the dollar values, are illustrative.
  - The reflection is kept generic, with no client details.
- **What I changed in Claude's output:** after review, I added the missing dollar values behind the weighted figure, resized the golden set so each slice meets the 50-example minimum, and removed the employer, product, internal figure and client details.

## Open questions

1. On my current client engagement, which pipeline steps already have their own evaluation, and is there a golden set today?
2. Who would own the weekly human review of production samples: the pod, the client's subject-matter experts, or both?
3. Is LLM-as-judge acceptable for a client in a regulated industry, or are human and grounded evals preferred for compliance?

## Changes after review

- 2026-11-30: Added the illustrative dollar values behind the 86.6% dollar-weighted figure, with the calculation.
- 2026-11-30: Enlarged the golden test set to 1,000 lines so every slice has at least 50 examples, in line with the 50–100 I cite.
- 2026-11-30: Removed my previous employer and product names, the internal accuracy figure, and details of my current client, since this repo is public.
