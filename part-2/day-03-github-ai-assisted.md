# Part 2 · Day 3 — GitHub for Product Work: the AI-Assisted Way

**Date completed:** 2026-11-28 · **Time spent:** ~4 hours

## Success criteria

| Criterion (copied from the planner) | Done? | Evidence (link or section below) |
| --- | --- | --- |
| GitHub account created with Incubyte repo access | Yes | My account [ruchit-incubyte](https://github.com/ruchit-incubyte), and this repo in the Incubyte organization: [incubyte/coe-ruchit](https://github.com/incubyte/coe-ruchit) |
| Explains repository branch commit and pull request | Yes | [The four building blocks](#the-four-building-blocks) |
| Completes the Introduction to GitHub exercise | Yes | [Exercise 1](#exercise-1-introduction-to-github-on-github-skills) · [my exercise repo](https://github.com/ruchit-incubyte/skills-introduction-to-github) |
| Explains GitHub flow | Yes | [GitHub flow](#github-flow) |
| Creates a repository and README with AI and reviews the output | Yes | [Exercise 2](#exercise-2-a-practice-repository-and-readme-created-with-claude-code) · [practice repo](https://github.com/ruchit-incubyte/practice-kpi-dashboard) |
| Turns a PRD into reviewed GitHub Issues | Yes | [Exercise 3](#exercise-3-a-prd-turned-into-reviewed-github-issues) · [Issues](https://github.com/ruchit-incubyte/practice-kpi-dashboard/issues?q=is%3Aissue) |
| Opens and merges a pull request after reading the diff | Yes | [Exercise 4](#exercise-4-a-pull-request-opened-by-claude-read-and-merged-by-me) · [merged pull requests](https://github.com/ruchit-incubyte/practice-kpi-dashboard/pulls?q=is%3Apr+is%3Amerged) |
| Checks an AI pull request summary against the actual change | Yes | [Exercise 5](#exercise-5-checking-an-ai-pull-request-summary-against-the-diff) |

## Key learnings

### The four building blocks

*Sources: Introduction to GitHub (GitHub Skills), GitHub flow (GitHub Docs)*

| Term | In plain words | Product analogy |
| --- | --- | --- |
| **Repository (repo)** | A project's folder, with the full history of every change | The single home for a product's code, specs and docs. My COE repo is one. |
| **Branch** | A separate copy where you can make changes without touching the main version | A draft of a spec you can edit freely before it replaces the agreed one |
| **Commit** | One saved change, with a message explaining it and a timestamp | A tracked edit: "what changed, why, when, by whom" |
| **Pull request (PR)** | A request to merge a branch into main, where others review the changes first | A review meeting for a change: comments, approval, then it's official |

**Why engineers work this way:** main always stays working. Every change is small, reviewed and reversible, and history explains *why* something changed. It's the same craft ideas as Part 1 Day 3: small changes, fast feedback, and nobody breaking the shared version.

### GitHub flow

*Source: GitHub flow (GitHub Docs)*

```mermaid
flowchart LR
    B["1. Create a branch<br/>(short, descriptive name)"] --> C["2. Make changes and commit<br/>(one complete change per commit)"]
    C --> P["3. Open a pull request<br/>(summary, linked issue)"]
    P --> R["4. Review and address<br/>comments; checks run"]
    R --> M["5. Merge into main"]
    M --> D["6. Delete the branch"]
    R -->|"more commits"| C
```

- **The flow is useful for everyone, not just developers.** GitHub uses it for its own policies, docs and roadmap.
- **Each commit should be one isolated, complete change,** so it can be reverted on its own.
- **A separate branch for each unrelated change,** so a delay in one doesn't hold up the others.
- **A pull request should say what changed and what problem it solves.** Link the issue (for example "Closes #1") and it closes automatically on merge.
- **Draft PRs** get early feedback. **Status checks** catch errors before merging. **Branch protection** can require approvals.
- **Delete the branch after merging.** History is kept in the PR.

### Markdown for READMEs, specs and Issues

- **Markdown** is plain text with simple symbols (`#` for headings, `-` for bullets, `|` for tables, `- [ ]` for checklists) that GitHub displays neatly.
- It's the format of every file in this COE, of READMEs, and of GitHub Issues and PR descriptions. So **a product spec written in Markdown can live right next to the code it describes.**

### Claude Code

*Source: Claude Code overview (Claude Docs)*

- **Claude Code is an agentic coding tool.** It reads a codebase, edits files, runs commands and can create commits and pull requests.
- **It's available in the terminal, IDEs, a desktop app and the web.**
- **For product work, I use it to** draft READMEs, turn specs into Issues, make documentation changes and summarize pull requests. I always review the output before it's committed or merged.

## Exercises

### Exercise 1: Introduction to GitHub on GitHub Skills

**What I did:** copied the "Introduction to GitHub" template to my account and completed all four steps in the browser:

1. **Created a branch** (`my-first-branch`)
2. **Committed a file** (`PROFILE.md`)
3. **Opened a pull request** from the branch to main
4. **Merged the pull request**

**Evidence:** [ruchit-incubyte/skills-introduction-to-github](https://github.com/ruchit-incubyte/skills-introduction-to-github). The README shows the exercise as finished, and the merged PR is in its history.

**What clicked for me:** I'd already been committing straight to main in my COE repo. The exercise showed the safer way: change on a branch, then merge through a PR, so the main version is never half-edited.

### Exercise 2: A practice repository and README, created with Claude Code

**What I did:** created the practice repo [practice-kpi-dashboard](https://github.com/ruchit-incubyte/practice-kpi-dashboard), connected Claude Code to it, and asked Claude to write the README from a plain-language description.

**My prompt to Claude Code:**

> "Create a README.md for a sample product called KPI Dashboard. It connects to a small business's accounting data and shows finance teams their key KPIs. The first feature is a weekly 'Top 3 changes' panel. Include: what the product does, who it's for, the problem it solves, the first feature, how we'll measure success, and what's out of scope. Keep it short and plain."

**A setup lesson first:** Claude wrote the README, but GitHub refused the push (error 403). The Claude GitHub App was installed on the Incubyte organization, but not on my personal account. I installed it for **this repository only** (not all repositories), and Claude pushed the commit and opened [pull request #1](https://github.com/ruchit-incubyte/practice-kpi-dashboard/pull/1).

**Reviewing the output: what I corrected before merging PR #1**

| What Claude wrote | Problem | My correction |
| --- | --- | --- |
| Five success targets (60% open the panel weekly, 1 hour saved a week, 70% marked useful, 100% spot-check match, 80% still active after 8 weeks) | Invented numbers. Claude itself labelled them placeholders. | Replaced with two metric names and no numbers |
| "A one-line reason why" each KPI changed | An AI-explanation feature I didn't ask for, and AI-written text is out of scope | Removed it, and added "AI-written text" to Out of scope |
| A goal that users would know what needs attention "in under a minute" | An invented goal | Removed the sentence |
| Audience: owners, bookkeepers, finance managers, outside accountants | Contradicted the success metric, which measures *analysts* | Changed to "Finance analysts and finance managers at small businesses" |
| Weekly reporting "takes hours" | An unsupported claim | Replaced with "checking several reports by hand" |
| "Updates automatically" and "we'll start with one or two accounting systems" | Behaviour and a commitment I never decided | Removed. Out of scope now reads "Support for more than one accounting system." |
| A repeated sentence in "The problem" after my edits | Duplication | Removed, then I stopped polishing and merged |

**What I noticed:** once I told Claude to include only what I'd given it, it started **flagging its own guesses** and asking before changing them. The review turned from me hunting for problems into me making decisions.

### Exercise 3: A PRD turned into reviewed GitHub Issues

**The short PRD I gave Claude:**

> **Feature:** weekly "Top 3 changes" panel. **Outcome:** analysts prepare their weekly briefing faster. **Users:** finance analysts. **Scope:** show the three KPIs that changed most this week, with values matching the KPI tiles. KPIs with less than four clean weeks of data are excluded. Show a clear message when nothing changed. **Out of scope:** AI-written text, alerts.

**My prompt:** "Turn this PRD into GitHub Issues: one per user-facing behaviour, each with a user story and Given / When / Then acceptance criteria. Don't include implementation details. Show me the drafts first; don't create them yet."

**What Claude did well:** four drafts, one per behaviour, with no implementation details. It also listed **six open questions** where the PRD didn't decide something, instead of guessing.

**My review before creating them:**

| Draft | What I found | Correction |
| --- | --- | --- |
| Issue 1: top three KPIs | "Given at least three KPIs *can be shown*" is vague, not a concrete example. Out-of-scope items ("no AI text, no alerts") were written as an acceptance criterion. | A concrete example (four KPIs at +8%, +5%, +3%, +2%, with the top three shown in order). Added an "Only N KPIs" criterion. Moved scope to an "Out of scope" line in the description. |
| Issue 2: values match tiles | "When I compare it with the tile" isn't an event | "When the panel is shown, then revenue growth shows +4.2%, the same as its KPI tile" |
| Issue 3: four clean weeks | "Clean week" was undefined, so untestable. "Can be shown" passes either way. | Defined a clean week as one where the KPI passed all its automated data checks. Added a concrete included (4 weeks) and excluded (3 weeks) example. |
| Issue 4: nothing changed | No threshold for "nothing changed" | "No eligible KPI changed by 1% or more compared with last week" |

**Product decisions I made from Claude's open questions:**

- rank by percentage change
- if fewer than three KPIs qualify, show those with "Only N KPIs have enough reliable data this week"
- show change as amount and percentage
- keep the success metric in the README, not in an issue

**Two follow-ups Claude raised after creating the issues, which I decided:**

- **How decreases rank:** by the size of the change in either direction, so −6% ranks above +5%. Added a decrease example to #2.
- **Whether a −1.5% drop counts as a change in #5:** yes. Added "in either direction" so #5 matches #2.

**Evidence:** [Issues #2–#5](https://github.com/ruchit-incubyte/practice-kpi-dashboard/issues?q=is%3Aissue)

### Exercise 4: A pull request opened by Claude, read and merged by me

**My prompt to Claude Code:** "On a new branch called add-success-metrics, add a 'How we measure success' section to the README with the North Star (weekly briefings shared) and two guardrails for the Top 3 changes panel. Open a pull request that explains the change. Don't change anything else in the README."

**Before making any change, Claude asked two questions:**

1. **Which guardrails?** I hadn't named them, and it suggested reusing the two existing metrics.
2. **Where should the section go?** A success section already existed, so a new one would duplicate it.

**My decisions:**

- **Corrected Claude's suggestion:** "share of analysts who open the panel" is an *adoption* metric, not a guardrail. I kept it as a supporting metric.
- **Guardrails:** "KPI values in the panel match their KPI tiles" (protects trust) and a new one, "share of shared briefings that the recipient opens" (stops the North Star being gamed with shares nobody reads).
- **Approved replacing** the existing section instead of duplicating it.

**Reading the diff before merging** (the **Files changed** tab):

| What I checked | What I found |
| --- | --- |
| Only the success section changed? | Yes. +5 −3, all inside that section. The rest of the README is untouched. |
| Exactly what I asked for? | Yes. The heading renamed, the two old lines removed, and four new lines: North Star, supporting metric and two guardrails |
| Any numbers or invented items? | None |

**Result:** I merged the pull request, then deleted the branch. **Evidence:** [merged pull requests](https://github.com/ruchit-incubyte/practice-kpi-dashboard/pulls?q=is%3Apr+is%3Amerged)

### Exercise 5: Checking an AI pull request summary against the diff

**What I did:** opened a **new** Claude chat (not the session that made the change), pasted the diff, and asked: "Summarize this pull request in plain words for a product manager. What changed and why?" Then I checked each claim against **Files changed**.

| Claim in the AI summary | Matches the diff? | Notes |
| --- | --- | --- |
| "This change only touches the README" and rewrites the success section | ✅ Yes | |
| Before: two success measures | ✅ Yes | "Given equal weight" is a fair reading of a flat list |
| After: four measures (North Star, supporting metric, Guardrail 1, Guardrail 2), described correctly | ✅ Yes | Each line matches |
| Guardrail 1 is "the old accuracy check," and Guardrail 2 "is new" | ✅ Yes | |
| The heading change "presents the plan as settled" | ⚠️ Partly | The rename is a fact. "Settled" is the AI's interpretation. |
| "Why" section: the goal moves from viewing to acting, guardrails protect quality, priorities are clear | ⚠️ Interpretation, not verifiable from the diff | The AI **labelled it "my reading"**, and it happens to match my actual reasons |
| "Worth confirming": the North Star assumes a share-briefing feature and open-tracking exist | 💡 Not in the diff, but a **real gap** | The README doesn't describe a sharing feature yet, so this needs a follow-up issue |

**My reasoning:** this summary got every factual claim right and clearly separated facts from interpretation. It even found a real gap: my new North Star depends on a feature the README doesn't mention. The lesson isn't "AI summaries are wrong." It's that **I still check each claim**, and I treat the "why" as a hypothesis to confirm with the author. For the pod's PRs, that check happens on the real **Files changed** tab, and those PRs stay out of this public repo.

## Reflection

AI saved me the most time on the blank page and on structure. Claude Code produced a README, four well-formed Issues, a clean pull request and an accurate summary far faster than I could by hand. But the first README needed seven corrections: five invented targets, an unrequested "reason why" AI feature, an invented goal, an audience that contradicted my own metric, an unsupported "takes hours" claim, behaviour and commitments I'd never decided, and a duplicated sentence. The Issue drafts had vague Givens, a When that wasn't an event, scope written as acceptance criteria, and untestable terms like "clean week." What changed the quality was the instruction I gave: once I told Claude to include only what I'd given it, it started flagging its own guesses and asking before acting. That turned my role from catching errors into making product decisions, like rejecting an adoption metric as a guardrail. My rule now is that AI drafts and asks, and I decide and verify against the source of truth (the PRD, the diff or the data) before anything is created or merged. On my current client engagement, I'll use AI summaries to keep up with the pod's pull requests, while checking every claim that matters against the actual change.

## AI use

- **Tools:** Claude (this chat) and Claude Code.
- **Used for:**
  - Claude Code: drafting the practice README, drafting Issues from the PRD, making the README change, and opening the pull request (Exercises 2–4)
  - a fresh Claude session: summarizing the pull request (Exercise 5)
  - Claude in this chat: structuring this day file and drafting tables
  - **generating the Mermaid GitHub flow diagram**
- **What I checked and corrected:**
  - Every correction and decision is listed in the tables in Exercises 2–5, recorded as it actually happened: invented targets and goals, an unrequested AI feature, contradictions, vague and untestable acceptance criteria, and a guardrail suggestion I rejected.
  - Checked the GitHub flow steps against GitHub Docs, and the Claude Code description against the Claude Code overview.
  - No client repositories or pull requests are shown here.

## Open questions

1. Does my client pod expect product craftspeople to create Issues directly in the client's repos, or in a separate product board?
2. Are there branch protection rules or required reviewers I should know before opening documentation PRs?
3. Is Claude Code approved for use on the client's repositories, or only on internal and practice repos?

## Changes after review

- 2026-11-30: Removed my client's name, since this repo is public.
