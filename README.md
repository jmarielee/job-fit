# Job Fit Operator

**An operator that decides whether you should apply for a job — and shows you exactly why.**

Bad job-search decisions waste more than time. They burn tailoring effort, referral capital, and hope on roles where the screen-out was visible before the application ever went in — or talk you out of winnable offers. This operator replaces the gut-check with a computed verdict and an adversarial pressure-test.

**The folder is the operator.** Drop the `operator/` folder into a Claude Project and Claude runs the whole triage from the markdown alone: the files aren't documentation *about* the operator, they **are** the operator. The hosted version (live demo below) is that folder's hardened deployment, with upgrades that need code: the scoring runs in code, so the number is reproducible math rather than the model's judgment; every match the model claims must quote your resume, and code checks that the quote is really there; and you can review and correct every label the math scored. Same rules, same report, sturdier spine.

Paste a job description and a resume. The operator returns one of three calls — **Apply / Apply with Caution / Do Not Apply** — plus a 0–100 survivability score, the single gate most likely to screen you out, the objections each gatekeeper will raise, and the highest-leverage fixes. It decides and routes. It never kicks the question back.

**Before:** "I think I'm probably qualified? Should I apply, or rewrite my resume first?"

**After** (the demo's actual output): "Apply with Caution — 64/100. You clear the backend-systems bar; the gate is independent decision-making evidence. Rewrite your top 3 bullets to ownership language, get a referral before applying cold — and the outreach message is already drafted."

**▶ Try it in 2 minutes: [jmarielee.github.io/job-fit](https://jmarielee.github.io/job-fit)** — hit **Load Demo** (no key needed) or paste your own Anthropic API key (BYOK, browser-only, nothing stored) and run it against your own job search.

## Verify the operator in 90 seconds

Open the [live demo](https://jmarielee.github.io/job-fit) → **Load Demo**. No key, no setup. The engine must return exactly:

- **Score: 64/100 — Viable but Exposed** · Recommendation: **Apply with Caution**
- **The Gate:** "Drives independent technical decisions at scale" — required, supporting to the role, no resume evidence
- **Committee split:** recruiter would advance (68), hiring manager on the fence (58), internal peer would cut (43)
- **First move:** referral before a cold application — with the outreach opener **already drafted** (the p99-latency hook)
- **The Score Receipt** (expand it under the verdict): gap mass 1.52, strength mass 1.80, base 62, edge dominance test *balanced* — strengths don't dominate gaps, and the gate is live: two independent reasons the clean "Apply" is withheld
- **The Evidence Ledger** (open it just below the score): change "Drives independent technical decisions at scale" from missing to meets. The score moves from 64 to 78 instantly, in code, the gate moves to the next requirement, and the row is marked YOUR EDIT. **Undo My Edits** puts it back to 64.

None of this is canned. The demo labels route through the same deterministic engine as a real run — change a label, the number moves; same labels, same number, every time. The honest claim is exactly that: **same labels always produce the same score.** On live runs the labels themselves come from an LLM, so the operator keeps them honest and stable three ways: every match must be backed by a quote from your resume, and code scores any quote it can't find there as missing; an editable **Evidence Ledger** inside every report shows each label with its proof, so you can see and correct exactly what the math scored; and each audited report is saved per JD and resume, so resubmitting the same pair reuses the same labels. Guardrail-by-guardrail verification with paste-ready test inputs: [`JUDGE_GUIDE.md`](JUDGE_GUIDE.md).

---

## The architecture in 30 seconds

This is not "ask the LLM for a score." The score is **computed, not generated** — the model is only allowed to label evidence, code checks the model's proof, and the human can audit and correct every label, with the math re-running on each change. Five separated layers, each with one job:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. NEUTRAL ANALYST (Claude, labeling mode)                      │
│    Labels every JD line-item: required/preferred · core/        │
│    supporting/peripheral · meets/partial/missing · obtainable   │
│    Every meets/partial must quote the resume as proof, word     │
│    for word, found BEFORE the label is chosen. Kept apart       │
│    from the adversarial persona by explicit mode rules; the     │
│    persona's words never reach the score.                       │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. EVIDENCE LEDGER (proof check + human-in-the-loop audit)      │
│    Code checks every proof quote against the resume; a quote    │
│    that isn't there turns the label to missing (NO PROOF).      │
│    Every label ships inside the report with its proof, one      │
│    tap open, and every label is editable: edits re-score the    │
│    live report instantly in code and are marked YOUR EDIT.      │
│    The ledger, edits included, is saved per JD+resume pair:     │
│    same inputs, same ledger, same number. The user is never     │
│    made to wait on it.                                          │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. DETERMINISTIC SCORING BRAIN (scoring.js — pure math)         │
│    Weighted gap analysis + four hard guardrails:                │
│    · Realism ceiling (90) — the room is never a sure thing      │
│    · Required-gate cap (45) — strengths can't buy past 2+       │
│      missing hard requirements                                  │
│    · Confidence floor — thin inputs can't produce extreme       │
│      verdicts (clamped 40–65, flagged low-confidence)           │
│    · The Gate — the single likeliest screen-out item, named;    │
│      a live core gate caps the score below Strong Candidate     │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. ADVERSARIAL COMMITTEE (Claude, narrative pass)               │
│    Three evaluator personas with conflicting incentives:        │
│    · Recruiter — legibility, checklist safety                   │
│    · Hiring manager — ramp time, execution risk                 │
│    · Internal peer — territory, technical bar                   │
│    Titles/vocabulary adapt to the role's actual domain.         │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. NEUTRAL OBSERVER (committee read)                            │
│    Held OUTSIDE the vote. Synthesizes the room, names the       │
│    split, and flags divergence — e.g. "on paper you clear the   │
│    bar, but the room reads you as unproven."                    │
└─────────────────────────────────────────────────────────────────┘
```

The separation is the point: the cynical voice that makes the report useful **cannot touch the number**. Auditable scoring, explicit behavioral guardrails, AI system behavior as product design.

## What the operator decides

Every run ends in one of three routed outcomes — never a shrug:

| Call | When |
|---|---|
| **Apply** | Score ≥ 55, committee majority would advance, strengths dominate gaps, no live gate |
| **Apply with Caution** | Viable but exposed — the report tells you exactly what to fix first |
| **Do Not Apply** | Score below the floor, or 2+ hard requirements genuinely unmet |

Uncertainty is handled, not hidden: thin inputs trigger a documented low-confidence flag instead of a fake-precise verdict. That's the escalation rule — the operator tells you when its own evidence is too weak to trust.

And the operator finishes the job: every report ends with the first move **already drafted** — a ready-to-send outreach opener executing the best path in. You come back to completed work, not a to-do list.

## Edge cases the rules actually handle

- **"Or eligibility to obtain"** — a license the JD offers as acquirable is *not* a disqualifier; the act of obtaining it routes to priority actions instead.
- **Duties vs. prerequisites** — responsibilities performed on the job don't gate a candidate who hasn't done them yet; hard day-one credentials do.
- **Preferred gaps never gate** — only `required` items can trigger the score cap or be named the gate, by construction.
- **The Gate** — the single unmet required item most likely to screen you out is identified deterministically and shown up front; a live core gate caps the score below "Strong Candidate," and any live gate blocks a clean "Apply" until neutralized.
- **Entry-level calibration** — career-changer-friendly JDs get benchmarked against realistic peers, not senior lateral hires.
- **Paper-clear / room-skeptical divergence** — when labels say "qualified" but evaluators lean skip, the observer is required to name it. It's the highest-value read in the report.

Full logic with the actual constants: [`operator/rules.md`](operator/rules.md). Worked decisions including edge cases: [`operator/examples.md`](operator/examples.md).

## Folder map

```
job-fit/
├── README.md              ← you are here
├── JUDGE_GUIDE.md         ← verify every guardrail in 5 minutes, paste-ready tests
├── operator/              ← the deliverable: drop this folder into a Claude Project
│   ├── identity.md            ← what this operator owns, and what it doesn't
│   ├── rules.md               ← the decision logic: weights, guards, verdict bands
│   ├── examples.md            ← three worked decisions, including two edge cases
│   ├── report-template.md     ← output format for the folder-as-operator version
│   └── reference/
│       ├── scoring-rubric.md      ← the math, line by line
│       └── evaluator-personas.md  ← the three incentive models + observer
├── index.html             ← the live web operator (single-page, zero build step)
├── scoring.js             ← scoring brain + proof check + Evidence Ledger + saved results + API call
├── render.js              ← report rendering + Ledger display
├── app.js                 ← init, BYOK key handling, demo mode
└── styles.css
```

## How to run it

1. **As a folder (this is the deliverable).** Open a Claude Project, add the `operator/` folder (`identity.md`, `rules.md`, `examples.md`, `report-template.md`, and `reference/`), then paste a job description and a resume. Claude runs the same triage and returns the full routed report, with the scoring shown step by step so you can check it by hand.
2. **Zero-setup web demo.** Open the [live demo](https://jmarielee.github.io/job-fit) → **Load Demo**. No key. The sample runs through the real scoring engine, so the number is computed, not canned. Open the Evidence Ledger and change a label to watch the number move.
3. **Real web run.** Paste your [Anthropic API key](https://console.anthropic.com/) (stored in your browser's localStorage only, sent directly to the API — no server, no proxy), then paste a JD and resume. ~40–60 seconds. The report includes the Evidence Ledger — the exact labels the math scored, editable, with the score recomputing live. Run the same JD and resume again and the saved report opens instantly, edits included; **Run Fresh Analysis** asks Claude for a new reading.
4. **Self-host.** Clone, open `index.html`. No build, no dependencies.

## Trust boundaries

Two classes of untrusted input, each contained by design:

- **The API key never leaves the browser.** BYOK means the key lives in `localStorage` and goes directly to the Anthropic API — no server, no proxy, nothing logged or stored anywhere else. On a shared machine, clear the key with one click when you're done. While it's stored, the key is readable by code running on the page, as with any browser-based BYOK tool.
- **Your reports stay in your browser too.** To make repeat runs instant and keep your Ledger edits, finished reports (the 20 most recent) are saved in this browser's storage, filed under a fingerprint of the JD and resume. The pasted JD and resume text aren't saved, and nothing goes to a server: the JD and resume are sent only to the Anthropic API, with your key, to run the analysis. To remove saved reports on a shared machine, clear this site's data in your browser settings.
- **The JD and resume are the only untrusted text**, and they reach only the model call that labels the evidence and writes the report. A prompt injection planted in a job posting can at worst distort the labels and the written analysis — it cannot reach the scoring math, fabricate a number, or trigger any action, because the score is computed in code from the labels and the operator takes no actions beyond rendering a report. Every rendered field is HTML-escaped and a strict Content-Security-Policy restricts the page to a single connection (the Anthropic API), so a poisoned posting can't run code in your browser or send your key anywhere. Distorted labels also remain visible and auditable, in the Evidence Ledger, where you can review and correct every label with its proof, and in the report, so a poisoned run looks wrong instead of silently lying. To push the number up, an injection would have to back each false match with words that really appear in the resume *and* get past your review in the Ledger.

## Out of scope

This operator decides *whether and how* to pursue one role. It does not write your resume, rank multiple openings against each other, or submit applications. One workflow, owned end-to-end.

---

*Built by [Jodi Paige-Lee](https://www.linkedin.com/in/jodipl) for Clief Notes Weekly Competition #7. Vanilla JS + Claude API.*

---

© 2026 Jodi Paige-Lee / Interstitial Studios. All rights reserved.
