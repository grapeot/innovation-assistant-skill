# Skill: Innovation Assistant

## Metadata

- **Type**: Workflow (root skill / router)
- **Use when**: A user wants new ideas for a product, service, feature, or open problem, and wants them generated systematically rather than by free-form brainstorming. Trigger phrases: "help me innovate on X", "what could we do differently with X", "generate product ideas for X", "run structured innovation on X".
- **Companion files**: [sit_pipeline.md](./sit_pipeline.md), [think_bigger_pipeline.md](./think_bigger_pipeline.md), [../axioms/axioms.md](../axioms/axioms.md)
- **Created**: 2026-07-09

## Core stance

Innovation is not a lightning strike; it is disciplined recombination. Nearly every successful innovation is a new, useful combination of components that already existed somewhere. This is a cross-disciplinary consensus (Schumpeter's "new combinations", Weitzman's recombinant growth, Poincaré's "to invent is to discern, to choose"), and it has been operationalized into teachable procedures: SIT (Systematic Inventive Thinking, from Goldenberg, Mazursky & Solomon's template research) and Think Bigger (Sheena Iyengar's Choice Mapping method). Because the procedures are explicit, most of the labor can be executed by an AI agent. What cannot be delegated is listed under "Human-in-the-loop nodes" and must be asked, never answered on the user's behalf.

Read [axioms.md](../axioms/axioms.md) before your first run. The axioms are the judgment layer: they explain *why* the rules below exist, so you can adapt intelligently instead of cargo-culting.

## Step 0 — Route the problem

Before generating anything, classify the task. Ask the user if the classification is ambiguous.

1. **An existing product/service/interface to improve** → run the [SIT pipeline](./sit_pipeline.md). It starts from the product's current structure and mechanically transforms it.
2. **An open problem without a committed solution shape** ("how do we reduce onboarding churn", "what should an AI-native calendar look like") → run the [Think Bigger pipeline](./think_bigger_pipeline.md). It starts from problem decomposition and cross-domain search.
3. **Both apply** (an existing product AND an open question about its future) → run Think Bigger as the outer loop; use SIT templates as an additional tactic generator inside the search step.
4. **Neither applies** → say so and stop. Signals: the user needs a paradigm-level reframing ("should this product category exist at all?"), a scientific discovery, or a decision rather than ideas. These methods excel at combinational and improvement innovation; forcing them onto paradigm questions produces confident mediocrity. Recommend first-principles analysis instead and name what you would need to proceed.

Structured methods are products, not rituals: they fit specific uncertainty ranges. Routing honestly, including to "neither", is part of the skill.

## Hard rules (apply to both pipelines)

1. **Form before function.** Generate the transformed configuration or combination first, then scan for who benefits. Never start from "what would users want" and work backwards inside the generation step. (Experimental support: function-follows-form task framing produced significantly higher-rated ideas across three tasks, p < 0.001; see axioms A3.)
2. **Closed world.** Components and attributes may come only from the product itself and its immediate use context, or (in Think Bigger) from named existing precedents. If a candidate idea requires inventing a component that has never existed anywhere, flag it as out of scope for this method. For software and interface targets, apply the check at the *mechanism* level, not the component level: almost any UI widget "exists somewhere", so the question is whether the working configuration (this data driving this behavior) has a precedent. An idea whose parts all exist but whose integration layer has no precedent anywhere is a partial violation — label it `mental_invention` and attach the risk note.
3. **Every tactic needs a named precedent.** "Someone could do X" without a real prior example is an opinion, not a tactic. Cite the precedent next to the tactic.
4. **Quantity rules and saturation stops.** Respect the numeric limits in each pipeline (they exist to prevent both choice overload and premature convergence). Stop searching when new results start repeating, not when you feel done.
5. **Derivation chains are mandatory.** Every candidate idea in the final report must trace its lineage: which template/operators produced it (SIT) or which tactics from which precedents were combined (Think Bigger). An idea without a derivation chain gets cut or reworked, no matter how appealing.
6. **No success-rate promises.** The research behind these methods reports retrospective classification statistics (e.g., ~70% of successful products match a template). Never present these as forward-looking success probabilities.

## Human-in-the-loop nodes

These are questions to the user, not judgments for you to make. Batch them where possible so the user is interrupted at natural checkpoints rather than continuously.

- **Problem choice and passion** (Think Bigger step 1): whether a problem excites the user is an observation only the user can make.
- **Wants** (Think Bigger step 3): the user's own desired feelings about the solution, and their reading of target/third-party wants.
- **Taste calls on shortlists**: which 3–5 candidates advance. Present scored options with your recommendation; the user picks.
- **Final acceptance**: the user owns the verdict on what ships. Real-world feedback (showing the idea to actual humans) cannot be simulated by you role-playing respondents; you may rehearse it, but label rehearsals as rehearsals.

When the user cannot be asked (batch runs, experiments), answer on their behalf using the best available evidence, and register every substitution in an **assumption table** near the top of the report: one row per assumption, with an ID (H1, H2, ...), the node it replaces, the assumption made, and the conclusions it affects. Mark every affected conclusion `provisional (H<n>)`. This keeps the report incrementally correctable: the user can overturn one assumption and know exactly what needs rerunning.

## Acceptance criteria for a finished run

A run is complete when all of the following hold:

1. The routing decision (which pipeline, or "neither") is stated with a one-paragraph justification.
2. The pipeline's own output artifacts exist (see each pipeline file for its artifact list).
3. The final report contains 3–10 candidate ideas, each with: a one-paragraph description, a derivation chain, a closed-world compliance note, an idea-source label (`solution_spotting` / `need_spotting` / `mental_invention` / `trend_following`), and scores.
4. Scoring uses two 7-point dimensions per idea: **originality** (1 = not original at all, 7 = very original) and **value** (1 = would not recommend investing, 7 = highly recommend investing). Score as a skeptical domain reviewer, not as the ideas' author. When the Think Bigger pipeline is in play there are two scoring instruments; their division of labor: **the Big Picture wants checkoff selects the winners** (it encodes whose preferences the solution optimizes), while **the 7-point scales rank the full candidate list and communicate idea quality to the reader**. If the two disagree, the wants checkoff wins and the disagreement is worth a sentence in the report.
5. Ideas labeled `mental_invention` or `trend_following` carry an explicit risk note (these source types predicted failure in the empirical record; see axioms A9).
6. Human-in-the-loop questions were actually asked, or the report explicitly lists which ones were skipped and why the results are provisional.

## Output specification

Deliver one Markdown report. Default structure:

```markdown
# Innovation run: <topic>
## Routing decision
## Problem framing            <- restated problem, subproblems if TB
## Generation record          <- the map/matrix/template applications, kept auditable
## Candidate ideas            <- one section per idea, with derivation chain + scores
## Shortlist and open questions for the user
```

Keep the generation record intact even for ideas that were cut. The audit trail is a deliverable, not scaffolding: it is what distinguishes this skill's output from free-form idea lists.

## Known pitfalls

From the first real run (experiments/ai_interface_innovation/, 2026-07-09):

- **Input arrives married to a solution.** The seed article had already committed to one answer (email as the agent interface). Running the pipeline without demoting that answer would have re-derived it. Fix now codified in the Think Bigger pipeline: demote the committed solution to a precedent, then re-check that the user's passion survives the demotion.
- **LLM "random" is not random.** Asked to pick combinations at random, a model picks what looks promising, quietly defeating the random round. Fix: programmatic RNG, seed recorded in the report.
- **Edge-of-domain precedents can hollow out the out-of-domain quota.** Management practices of software companies pattern-match as "out of domain" for software tools while sharing most of the domain's assumptions. Fix: the carrier test plus the ≥2 unambiguous out-of-domain rule per row.
- **The deliberate round can reproduce the status quo.** One forced-coverage combination turned out to be exactly the existing state of the art. That is a feature (it makes the bar explicit) as long as it is treated as the bar and not a candidate.
