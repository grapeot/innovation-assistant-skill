# AGENTS.md — Innovation Assistant Skill

## What this project is

A pure-Markdown skill that lets an AI agent run structured innovation methods (SIT + Think Bigger) on a user's problem. No code, no build step. The deliverables are the skill files themselves plus experiment evidence.

## Structure

- `skills/innovation_assistant.md` — root skill: router, hard rules, human-in-the-loop nodes, acceptance criteria, output spec. This is the single entry point to expose in a workspace skill index.
- `skills/sit_pipeline.md`, `skills/think_bigger_pipeline.md` — focused pipelines, loaded from the root skill.
- `axioms/axioms.md` — the judgment layer (10 axioms with evidence). Agents load it before running a pipeline.
- `experiments/` — A/B evidence: same task run with and without the skill, plus evaluation.
- `docs/working.md` — changelog and lessons learned. Update it after every substantive change.

## Rules for agents working on this repo

1. This is a **public repo**. No real emails, phone numbers, API keys, internal paths, or private-workspace references in any committed file. Placeholder conventions: `alice@example.com`, `replace-with-your-real-key`.
2. Keep the root skill lean: router + rules + acceptance criteria. Method details belong in the pipeline files; rationale belongs in the axioms.
3. Do not add "known pitfalls" entries speculatively. Only record failures that actually happened, with their fix.
4. Numbers from the source literature (70%, 89%, etc.) are retrospective classification statistics. Never present them as forward success rates, anywhere in this repo.
5. Update `docs/working.md` (Changelog + Lessons Learned) with every substantive change. Commit frequently, on `master`.
6. English for skill/axiom/README content; experiment artifacts may be in the language of their source material (the current experiment is in Chinese).
