# Think Bigger Pipeline: Choice Mapping for Open Problems

## Metadata

- **Type**: Workflow (focused; loaded via [innovation_assistant.md](./innovation_assistant.md))
- **Use when**: The router selected Think Bigger — an open problem without a committed solution shape.
- **Source basis**: Sheena Iyengar, *Think Bigger: How to Innovate* (Columbia University Press, 2023). Terminology follows the book (the load-bearing term is **tactic**, not "strategy").
- **Created**: 2026-07-09

## Goal

Decompose the problem, search for proven solution parts (tactics) inside and outside the domain, combine them systematically, and select with explicit preference criteria. Deliverable: 1–2 winning combinations plus the full Choice Map as an audit trail.

Everything stays in draft until the end: downstream discoveries legitimately revise upstream artifacts (the problem statement, the breakdown, even the wants). Expect and record these revisions rather than resisting them.

## Step 1 — Choose the problem (heavy human involvement)

Target output: one open-ended "How do I/we...?" question at the right altitude, that the user actually cares about.

- Strip embedded solutions and quantities from the draft question ("How do I build an app to reduce food waste?" → "How do I reduce food waste?"; numbers and deadlines belong in implementation plans).
- **If the input arrives with a committed solution** (a pitch, an article arguing for one answer, a favorite idea): demote that solution to a *precedent* — it goes on the Choice Map later as one tactic source among many — and then check whether the user's passion survives the demotion. Passion sometimes attaches to the solution, not the problem; if stripping the solution kills the excitement, the honest problem statement may be the narrower one that contains it. Ask rather than assume.
- **Step analysis**: write the question at its current level, then two wider restatements above and two narrower below. Ask the user where their motivation peaks. Default bias to warn about: people start too high. To think bigger, first think small.
- **Passion check**: the user's excitement about the problem is an observation only they can make. Ask directly; if the user reports boredom, recommend switching problems. Re-ask in shortened form whenever the problem statement changes later.

## Step 2 — Break it down

Target output: **at most 5** subproblems, phrased as questions, passing the Eighty Percent Test.

- Generate a long unfiltered list of subproblem questions first ("the longer this first list, the better"); stop when new questions repeat or become trivial.
- Reduce iteratively: group similar questions, cut the least important, set the list aside, recall which questions feel most compelling, repeat until ≤5 remain.
- **Eighty Percent Test**: "If I solve all these subproblems, have I solved at least 80% of the overall problem?" This is a judgment call, not arithmetic — make it explicitly and record it.
- Validate the breakdown against what practitioners and users actually say (in an agent setting: search for how insiders describe the problem; never ask sources for solutions, only for how the problem decomposes and why it exists).
- Park every stray solution idea in a **sparking lot** file section; do not chase them mid-step.
- Do not substitute MECE, root-cause analysis, SWOT, or similar frameworks for the breakdown: they analyze situations; they do not set up a search for precedents.

## Step 3 — Compare wants (human answers, agent organizes)

Target output: the **Big Picture** — three want-lists of 3–5 items each, later used as selection criteria.

- **The creator's wants** (top of the structure, deliberately paramount — if the innovator doesn't want it, nothing ships): how does the user want to *feel* about the ideal solution? Emotional/qualitative adjectives, not solution specs.
- **Target's wants**: first narrow the target to specific people (a whole demographic is too broad; even for an org, name the people who will use the solution), then capture what they want a solution to do and feel like.
- **Third parties' wants**: allies and potential blockers — what would they hate to see, what ingratiates them.
- Conflicts between the three lists are expected; do NOT resolve them now. They get adjudicated by scoring in Step 5.
- Common error to catch: goals ("win the market") written as wants — push down to the underlying desire.

## Step 4 — Search in and out of the box

Target output: the **Choice Map** filled — rows = subproblems, each row holding **5 tactics with at least 3 from outside the domain** (≥15 tactics total; no row entirely in-domain).

- A **tactic** is the specific extractable part of a named precedent that produced its success, recorded as a short label + a one-line micro-note ("moving line with stationary workers speeds production") + the precedent citation. **No named precedent → it is an opinion, not a tactic → it does not go on the map.**
- **Domain test** (for the in/out classification): a precedent is *in-domain* if its carrier is the same product category you are innovating on; everything else is out-of-domain. Edge cases exist — e.g., a software company's *management practice* when you are innovating on software *tools* — mark these as "out (edge)" and do not let edge items alone satisfy a row's ≥3 out-of-domain quota: each row needs at least 2 unambiguously out-of-domain tactics.
- Ask "who has solved this subproblem successfully in the past?" — anyone, anywhere, anytime. Ask "what has X done?", never "what is X doing?".
- Three out-of-domain search transforms (use all three per subproblem; they are natural LLM rewrite operators):
  1. **Agnostic**: strip the domain word, replace with a generic term ("how do we make [a moderately priced service] cheaper?").
  2. **Partial**: step halfway out ("taxis" → "personal travel").
  3. **Parallel**: go agnostic, then instantiate in a specific unrelated domain (laundromats, theme-park queues, cake transport).
- Copy the part, not the whole: extract only the load-bearing tactic from each precedent. Verify each ingredient has existed before ("if not, it's not a viable component").
- Map only successes. Failure catalogs teach one wrong way each; proven parts raise the odds of the experiment you are assembling.
- Columns 1–2 of each row: non-redundant in-domain best practices (they set the bar any new idea must clear). Columns 3–5: out-of-domain.
- Stop per subproblem at saturation: when newly found tactics repeat existing ones.

## Step 5 — Combine and select

Target output: ≥3 viable combinations → at most 5 Mini Maps → 1–2 winners scored against the Big Picture.

1. **Deliberate round**: pick exactly one tactic per row; ask "what could I create if I put these pieces together?"; write a one-paragraph description per combination (concretizing prompt: "if you had $100,000 to build this by tomorrow, what would it look like — a product? a service?"). Continue until every tactic on the map has been used at least once. Expect this round to anchor near existing ideas — it sets the baseline. With a full 5×5 map the coverage requirement forces exactly five combinations with no degrees of freedom; that is fine — this round exists to set the bar, not to find winners. **If a deliberate combination reproduces the current state of the art, keep it as the explicit baseline bar and exclude it from the candidate list.**
2. **Random round (mandatory even if you already like something)**: select one tactic per row at random, **at least five times**. Use a programmatic random number generator and record the seed in the report — an LLM "choosing randomly" in its head will pick what looks good and defeat the round's purpose. Do not kill weird combinations on sight; let them incubate for a beat before judging.
3. Keep combining until at least 3 combinations feel viable. Build a **Mini Map** for each (problem on top, one chosen tactic per subproblem, one-paragraph description) — **no more than 5** Mini Maps.
4. **Score with the Big Picture**: for each Mini Map, check off which wants (creator's / target's / third parties') it satisfies. The winner should score well across all three lists, not just in total. Use the scores diagnostically: if idea A is weak on third parties and idea B strong, transplant B's relevant tactic into A (combinations of combinations are encouraged).
5. Present the scored shortlist to the user for the taste call. Exit check per winner: it answers all subproblems; it beats the in-domain state of the art on the map; the user genuinely likes it.

## Step 6 — Third eye (rehearsal only, for an agent)

The real Step 6 requires showing the idea to actual humans and observing what image forms in *their* heads (never asking "do you like it?" — likes carry no information; ask what worked, what didn't, why, and have them play the idea back in their own words, ideally after a delay). An agent cannot replace this. What you can do:

- Prepare the user's feedback kit: a ≤5-minute idea narration, the What Works question set ("What worked? Why? What didn't? Why? How would you improve it?"), and a playback protocol (ask the listener to describe the idea back now, and again days later, unprompted).
- Optionally run a simulated playback with diverse personas to catch obvious comprehension failures — and label it clearly as rehearsal, not validation.

## Numeric rules summary (validator checklist)

- Problem: 1 open "How" question, no embedded solution, no numbers/deadlines.
- Subproblems: ≤5, all phrased as questions, Eighty Percent Test recorded.
- Wants: 3 lists × 3–5 items.
- Choice Map: 5 tactics/row, ≥3 out-of-domain/row, ≥15 total, every tactic has a named precedent.
- Combinations: every tactic used ≥1× in the deliberate round; ≥5 random draws; ≥3 viable combinations; ≤5 Mini Maps; 1–2 winners.
- Stops: saturation (repetition) for searches; user's passion drop is a stop signal for the whole run.
