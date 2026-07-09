# Working Log

## Changelog

### 2026-07-09

- Scaffolded the repo: skills/ (root + 2 pipelines), axioms/ (10 axioms), experiments/, AGENTS.md, LICENSE (MIT), .gitignore. Nested git on `master`.
- Wrote `skills/innovation_assistant.md` (router, hard rules, human-in-the-loop nodes, acceptance criteria, output spec), `skills/sit_pipeline.md` (schema → operators → 5 templates → dependency matrix → function-follows-form → qualification), `skills/think_bigger_pipeline.md` (6 steps with numeric validators), `axioms/axioms.md` (10 evidence-backed axioms).
- Source basis: full-text reads of Goldenberg et al. 1999 (JMR), Goldenberg/Lehmann/Mazursky 2001 (Management Science), Sagiv et al. 2010 (JOB), plus a multi-source verified digest of Iyengar's *Think Bigger* (2023).
- Set up A/B experiment `experiments/ai_interface_innovation/`: same task ("what interface innovations are still possible for AI agents?", seeded with a published article), one agent without the skill, one with. Both Claude Opus, identical tool access.

- Ran the A/B experiment (baseline vs. with-skill, both Claude Opus). Wrote `experiments/ai_interface_innovation/evaluation.md`. Verdict: baseline = excellent trend synthesis; skill = buildable candidates with derivation chains and cross-domain mechanisms; both converged on the same market gap (trust as an interface primitive).
- Applied 7 fixes to the skill from the executor agent's feedback: embedded-solution demotion + passion re-check (TB Step 1), in/out-of-domain carrier test + ≥2 hard out-of-domain per row (TB Step 4), status-quo combination = bar not candidate (TB Step 5), programmatic RNG with recorded seed (TB Step 5), wants-vs-7-point scoring division of labor (root), assumption-table format for simulated HITL (root), mechanism-level closed-world check for software targets (root). Populated Known Pitfalls with the four real ones.
- Wrote README, AGENTS.md, LICENSE (MIT). Privacy review before first push.

## Lessons Learned

- LLM "random selection" is not random: the executor itself flagged that a model asked to "pick randomly" will pick what looks good, proactively used a seeded programmatic RNG, and recommended making it mandatory. The skill now mandates seed recording; treat any unseeded "random round" in a report as not run.
- The skill's process overhead is real (~2× tokens/time vs. baseline on the same task). Worth it when the deliverable is innovation candidates; overkill for "explain this landscape" asks. The router should keep sending survey-type questions away from the pipelines.
- When the input material argues for a specific solution, the demotion-to-precedent move (now codified) is what keeps the run from just re-deriving the input. Watch for passion attached to the demoted solution.
