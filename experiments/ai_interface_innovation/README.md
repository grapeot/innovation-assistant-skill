# Experiment: AI Interface Innovation, With vs. Without the Skill

## Question

Does loading the Innovation Assistant skill measurably change what an AI agent produces on a real innovation task, compared to the same agent thinking freely?

## Setup

- **Task** (identical for both agents): "What interface innovations are still possible for AI agents?" seeded with a published article arguing that chat boxes are the wrong interface for agentic AI ([original publication](https://yage.ai/share/chat-box-illusion-agent-interface-20260710.html); repo copies: [input/input_article_zh.md](./input/input_article_zh.md), [English version](./input/input_article_en.md)).
- **Baseline agent**: Claude Opus, given the article and the task, free to structure the analysis however it likes. Wrote [report_baseline.md](./report_baseline.md).
- **Skill agent**: Claude Opus, same article, same task, same tool access (including web search), plus the instruction to load and follow this repo's skill files. Wrote [report_with_skill.md](./report_with_skill.md).
- **Controls**: same model, same day, same input material, same output language (Chinese), symmetric prompts except for the skill instruction. Neither agent saw the other's output. Human-in-the-loop nodes were simulated: the skill agent recorded explicit assumptions in place of user answers, as the skill requires.
- **Evaluation**: [evaluation.md](./evaluation.md) — written by a third party (the session's main agent) after reading both reports, covering idea quality, auditability, and what the skill did and did not change.

## Why this design

The skill's central claim is that structured innovation beats free ideation *for the same underlying model*. The cleanest first test is a paired run where the only variable is the skill itself. One pair proves little statistically; it is included because it makes the difference concrete and inspectable — every idea in the skill report carries its derivation chain, so readers can audit exactly where the structure helped or got in the way.
