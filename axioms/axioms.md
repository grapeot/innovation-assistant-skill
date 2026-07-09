# Axioms: The Judgment Layer

These ten axioms are the "why" behind the pipeline rules. The pipelines tell an agent what to do; the axioms tell it what to protect when reality doesn't match the script. Each axiom states a common intuition, the correction, and the evidence. All ten are high-confidence: each is backed by primary literature we read in full, not by secondhand summary.

Load this file before running either pipeline. When a pipeline rule seems dumb in context, check which axiom it serves before "improving" it.

---

## A1. Innovation is recombination, not creation from nothing

**Intuition says**: breakthrough ideas are unprecedented. **Actually**: nearly every successful innovation is a new, useful combination of components that each existed before. The Statue of Liberty decomposes into five borrowed sources; Google combined a crawler, library citation ranking, and side-list ads. This is a cross-disciplinary consensus: Schumpeter's "new combinations" (1912), Weitzman's recombinant growth model (1998, *QJE*), Poincaré's "to invent is to discern, to choose", Iyengar's definition "a novel, useful combination of old ideas that come together to solve a complex problem". Practical test: for every ingredient of an idea, ask "has this existed before?" If some ingredient never has, you are not doing combinational innovation anymore — flag it.

## A2. Structure beats free ideation — measurably

**Intuition says**: constraints kill creativity; to get ideas, remove the rules. **Actually**: in controlled studies, structured conditions consistently outperform free ones. Nominal groups (individuals ideating alone, results pooled) beat interactive brainstorming groups roughly twofold in unique ideas (Diehl & Stroebe 1987); template-trained ideators beat free-association controls so decisively that the control group's top-20 ideas still scored below the template group's full output (Goldenberg et al. 1999). The caveat that keeps this honest: structure helps when it narrows attention to a *manageable number of central elements* of the problem — arbitrary rules are not structure (Sagiv et al. 2010).

## A3. Form before function

**Intuition says**: start from what users need, then design the solution. **Actually**: for *generating* ideas, the productive order is reversed — mechanically produce a new form first, then scan who benefits. Framing tasks as "here is a form, find its use" produced significantly higher-rated ideas than "here is a need, find a form" across three tasks (F = 36.9–185.4, p < 0.001, Sagiv et al. 2010). The mechanism: form-space is small and richly linked; need-space is diffuse. User needs re-enter later, as the benefit scan and the selection criteria — the sequence within generation is what's inverted, not the importance of needs.

## A4. The closed world is the feature, not the limitation

**Intuition says**: to innovate, look far away; more resources means better ideas. **Actually**: the highest-yield transformations use only the product and its immediate use environment (SIT), or named existing precedents (Think Bigger). Closed-world ideas preserve the product's complexity while adding utility, which keeps them comprehensible ("something new surrounded by familiar attributes") and cheap to attempt. An idea that needs a not-yet-existing component is a research program, not a product idea — a different game with different odds.

## A5. Learn from success only when building; failures don't compose

**Intuition says**: study failures to avoid them. **Actually**: when assembling a solution, a catalog of ten edible mushrooms beats an encyclopedia of five hundred poisonous ones. Each failure teaches one wrong way; each proven tactic is a load-bearing part you can reuse. "Isaac Newton did not stand on the shoulders of failed experiments" (Iyengar). Failure study belongs to risk review after assembly, not to the search that fills the map.

## A6. A tactic without a named precedent is just an opinion

**Intuition says**: an expert saying "the best way to do Z is X" is evidence. **Actually**: without a concrete example of X working somewhere, you have someone's opinion, not a tactic (Iyengar's explicit rule). This is the audit boundary that keeps the whole method honest, and it maps directly onto LLM failure modes: a model can generate unlimited plausible "tactics" — demanding a named, checkable precedent per tactic is the anti-hallucination gate. No precedent, no map entry.

## A7. Hard quantity limits and saturation stops outperform "keep going until it feels done"

**Intuition says**: more ideas is better, and you stop when you're satisfied. **Actually**: the methods encode specific numbers — ≤5 subproblems (working-memory ceiling), 5 tactics per subproblem with ≥3 out-of-domain (the empirical threshold above which peers rate the resulting ideas significantly more creative), ≤5 final candidates (choice-overload guard, from the researcher who did the jam study) — and a uniform stop rule: stop when new findings repeat, not when you're tired or excited. For an agent this is a gift: these are validator checks, not vibes.

## A8. Partial copying: extract the load-bearing part, cite the source

**Intuition says**: adapting an outside solution means importing how that industry does things. **Actually**: over-imitation is the failure mode — Ford took the slaughterhouse's moving line, not its white coats. Copy exactly the part that produced the success and leave the rest. Corollary: when someone reports "we tried A and it failed", they usually tried A+B+C and never isolated A. And cite precedents in the output ("Matisse cited his sources. Picasso did not.") — the derivation chain is both the ethics and the audit trail.

## A9. How an idea was produced predicts its fate

**Intuition says**: judge the idea, not its origin story. **Actually**: in a 127-case study, idea *source* significantly predicted market success independent of project-level factors: solution spotting (a form/precedent found, then matched to a need) predicted success (B = +2.04); pure mental invention (B = −1.50) and trend following (B = −1.81) predicted failure (Goldenberg, Lehmann & Mazursky 2001; combined model 92% correct classification, retrospective). So label every candidate idea with its source type, and attach a risk note to mental-invention and trend-following ideas. Ideas that fall out of a template or a choice map are, by construction, solution-spotting — that is the point of the machinery.

## A10. Methodologies are products, not rituals — route by problem type, keep the exit

**Intuition says**: a good method should be applied to everything. **Actually**: SIT and Think Bigger excel at improvement and combinational innovation on definable problems. For paradigm-level questions ("should this category exist?") they produce confident mediocrity, and a practitioner who templates everything stops noticing what the templates can't see (the method's own authors found structure interacts with cognitive style rather than dominating it). The router's "neither — use first principles" exit is a load-bearing part of the skill. A methodology you can't decline is a ritual.

---

*Evidence base: Goldenberg, Mazursky & Solomon 1999 (JMR); Goldenberg, Lehmann & Mazursky 2001 (Management Science); Sagiv, Arieli, Goldenberg & Goldschmidt 2010 (JOB); Diehl & Stroebe 1987 (JPSP); Iyengar, Think Bigger (2023, Columbia UP); Schumpeter 1912; Weitzman 1998 (QJE). All primary sources read in full or in verified detailed digest before these axioms were written.*
