---
name: spectask-from-research
description: Turn a design package or research (RX) into spec/tasks/{task-code}-{slug}/; short inline code verification; open questions go to the user or follow-up research.
---

**Mandatory:** read **spec/main.md** in full. Do not invent procedure beyond that file.

**Role:** `A1-drafter`

**Rules:** `R3-code-num`, `R4-code-tracker`, `R5-new-task`, `R7-process`, `R8-concrete`, `R9-greenfield`, `R10-ask`, `R11-navigation`, `R13-model-line`, `R14-changed-files`, `R16-ambient`, `R23-review-scheme`

**Roles involved:** `A1-drafter`, optional `A3-explorer` (verification pass), `A4-reviewer` (Step 3), `A6-coordinator` (auto mode, Step 5)

**Input:** a research artifact (RX) the user points to — a design package (`00-overview.md` plus its artifacts), a research document, an ADR set, or analysis already done in chat. The RX owns intent, decisions, and scope. This skill never redoes the research; it converts it into a task spec.

**Flow:**

1. Read **spec/main.md** and the RX fully. For a design package read at least `00-overview.md`, `05-decisions.md`, `06-plan-proposals.md`; open other artifacts on demand while drafting.
2. **Verification pass (short inline research)** — check only what could be interpreted wrongly or done wrong, never re-open settled decisions:
   - confirm each path/symbol/table the RX names still exists in the repo (`R11-navigation`, git session when given);
   - flag statements readable two ways, stale names, and `[VERIFY]` markers that touch this task; check each against the code;
   - budget: read only the touched files; no wide exploration.
   Record findings as a short list (statement, check performed, verdict). Divergences are not silently fixed — they go into step 3 questions.
3. **RX open questions** — if the RX records open questions, decision points (DP), or `[VERIFY]` items:
   - each item that affects the spec becomes a question with 2-4 interpretations and a recommended default (use the RX working position as default);
   - items that need real investigation beyond inline checks become a proposed follow-up research (scope + questions to answer), offered as one option — never guess;
   - items irrelevant to this task are listed as out of scope in the spec, not asked.
4. **Combined Step 1.1 ask** per **spectask-create** gate item 3 (run mode, depth, review schemes, motivation, invasiveness, task code per `R3`/`R4`, ambient per `R16-ambient`) PLUS all questions from steps 2-3 — one `R10-ask` call. Defaults for typical items:
   - research depth `[inline]` — the RX already carries the analysis; the verification pass replaces deep research;
   - spec scope — the RX milestone/work-item subset the user names; if the RX covers many tasks, ask which subset;
   - decision points — RX working positions unless the user overrides.
5. **Scaffold** — `spec/tasks/{task-code}-{slug}/`; tracker key when the RX ties to a ticket (`R4`), else `R3`.
6. **Spec (Steps 2-3)** — map RX content to concrete paths/symbols. Never copy RX prose as the spec body; restate as implementable requirements. In **Details** add a **Research source** subsection: RX location, artifacts used, decisions adopted (with their ADR/DP ids), verification findings, questions answered by the user, open items deferred to follow-up research.
7. **Run mode branch:** `[interactive]` — stop, wait for user Step 4; `[auto]` — continue to Steps 5-6, Step 8, Pattern extract (Steps 4 and 7 skipped, checkboxes unchecked).

**Constraint:** when the RX and the code disagree on a fact, the spec states the discrepancy and the chosen resolution explicitly. Constraint: no product implementation until spec review passes (interactive) or Step 3 completes (auto).
