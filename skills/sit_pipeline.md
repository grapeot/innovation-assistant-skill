# SIT Pipeline: Template-Driven Innovation on an Existing Product

## Metadata

- **Type**: Workflow (focused; loaded via [innovation_assistant.md](./innovation_assistant.md))
- **Use when**: The router selected SIT — there is an existing product, service, or interface to transform.
- **Source basis**: Goldenberg, Mazursky & Solomon (1999, *JMR*); Goldenberg, Lehmann & Mazursky (2001, *Management Science*); Sagiv et al. (2010, *J. Organizational Behavior*). Terminology below follows the academic papers; the commercial SIT naming (Subtraction, Task Unification, Multiplication...) is a later evolution of the same operators.
- **Created**: 2026-07-09

## Goal

Produce candidate product ideas by mechanically transforming the product's configuration with fixed templates, then scanning each new form for benefits. The deliverable is a set of ideas with full derivation chains (template → operator sequence → new configuration → benefit).

## Stage 1 — Declare the use context, then decompose

The same product has different configurations in different use contexts (a glass on a dinner table vs. at the beach), so first state the context you are analyzing. If the user's context is ambiguous, ask.

Decompose the product into a four-quadrant schema plus links:

- **Internal components**: physical parts the maker controls (chair: legs, seat).
- **Internal attributes**: variables the maker controls (color, height). Use factual attributes only at this stage; save aesthetic/inferred attributes for benefit scanning.
- **External components**: objects in the product's routine use environment that the maker does not control (floor, table, the sitter).
- **External attributes**: environmental variables (sitter's weight, room temperature).
- **Links**: a component-component link exists only if BOTH hold: (a) a change in one directly changes the other, and (b) that influence is an intentionally assigned function. (A seat buckling the legs is influence without assigned function — not a link.) Attribute-attribute links are dependencies.

This schema is the closed world: every transformation below draws only from this pool.

## Stage 2 — Apply templates (fixed operator sequences)

The six elementary operators: **exclusion** (remove an unlinked component), **inclusion** (bring an external component inside), **unlinking**, **linking**, **splitting** (detach a component from its link, leaving a *dangling link* — the function persists without a carrier), **joining** (attach a component to a dangling link).

Apply each of the five templates below to the configuration. A dangling link is a legitimate intermediate state; do not rush to "fix" the inconsistency — resolving it deliberately is where the ideas come from.

| Template | Operator sequence | What it does | Canonical example |
|---|---|---|---|
| **Attribute Dependency** | inclusion + linking (on attributes) | Create a new dependency between two previously independent variables, usually via a step function | Pizza price drops if delivery exceeds 30 min |
| **Component Control** | inclusion + linking (on components) | An internal component gains control over another internal/external component | Mouse shell shaped to the hand to reduce fatigue |
| **Replacement** | splitting → excluding → including → joining | Remove an essential component but keep its link; an *existing external* component takes over the function | Car radio antenna removed; defroster grid receives the signal |
| **Displacement** | splitting → excluding → unlinking | Remove a component *together with* its function; the product must survive on a new appeal | Roof removed → convertible |
| **Division** | splitting + linking | Split one component into several, each carrying part of the function | Shampoo splits out conditioner as a product |

For **Attribute Dependency** (empirically the highest-yield template, 40–68% of template-matching products across studied categories), use the dependency-matrix procedure:

1. Build a matrix: columns = internal attributes; rows = internal + external attributes.
2. Mark existing dependencies as nonzero, independent pairs as 0.
3. Pick a zero cell and invent a concrete dependency (a step function is the default form: "when temperature crosses T, color flips"). This step needs domain knowledge — draw on yours, and ask the user for domain constraints you cannot infer.
4. Each new dependency can yield several distinct ideas, including transfers to adjacent categories (a temperature-color glass suggests a milk-temperature bottle for infants).

## Stage 3 — Function follows form

For each transformed configuration, run the four-part scan (in this order): what emergent features does the new form have → what functional properties could they provide → imagine someone actually using this form → elaborate the context where it would be found. Only now bring in market knowledge. A form with no meaningful benefit after an honest scan is discarded — record it in the generation log with the reason.

## Stage 4 — Qualify and score

An idea qualifies only if all four structural checks pass:

1. **Closed world**: no components/attributes introduced beyond the product and its use environment.
2. **Complexity preserved or reduced**: the change touches one or a few attributes/components; the product did not become more complicated.
3. **Concrete benefit**: the function-follows-form scan landed on a specific beneficiary and scenario.
4. **Derivable**: you can write the chain "original configuration → template X (operator sequence) → new configuration → benefit" without hand-waving.

Then score originality and value on the 7-point scales defined in the root skill, and label the idea source (template-derived ideas are typically `solution_spotting`).

## Boundary notes

- Displacement is not unbundling: removing a component-with-function to create a new appeal differs from splitting a product into sellable parts.
- The "~70% of successful products match a template" figure is a retrospective classification (patent and retail-shelf samples, mechanical/consumer bias). Use it to justify the method's coverage, never as a success promise.
- Precedent for machine execution: the Replacement template was implemented as a computer program in 1999; its blind-reviewed ad ideas scored on par with advertising professionals. You are not doing something speculative — you are the general-purpose successor of that program.
