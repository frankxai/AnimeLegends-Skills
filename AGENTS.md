# AnimeLegends-Skills — AGENTS.md

Skill-pack repository for AnimeLegends workflows.

## Harness

- Manifest: `.agent-harness.json`
- Risk: library
- Deploy policy: none
- Health: `git status`
- Agent files: `AGENTS.md`, `CLAUDE.md`
- Global hooks: disabled.

## Operating Rules

1. Do not generate, imitate, or request copyrighted anime characters, studio styles, or protected franchise assets.
2. Keep skills reusable and explicit about required inputs.
3. Avoid embedding provider credentials or private workspace paths.
4. Verify changes with `git status` and any local tests present in the repo.

<!-- STARLIGHT-EDITORIAL:START -->
## Editorial contract

Brand: **Anime Legends** (`anime-legends`)

- Read `CREATOR.md` before changing public or customer-facing copy.
- Apply the registered brand voice and the shared editorial gate.
- Reject generated prestige language, rhetorical contrast formulas, invented claims, and abstract labels that hide simple facts.
- Keep public labels in sentence case.
- Run the changed-copy editorial audit before release.

Pinned source: https://github.com/Starlight-Intelligence/starlight-design-intelligence/blob/851a11be31a0640df64baabcf2b1fc1afb9ce849/brand-packs/animelegends/COPY.md
<!-- STARLIGHT-EDITORIAL:END -->

## Skill spine

Four owned skills are canonical in this repo's skill directory: `ambition` (Altitude/Depth/Range), `spec-spine` (only spec entry point), `outside-judge` (only authority on done; evidence ladder 0-5), `agent-loop` (PLAN -> BUILD -> VERIFY -> RECORD, state at `.loop/<slug>.md`).

Upstream is vendored and pinned, not copied: `addyosmani/agent-skills` 0.6.19 and `cursor/plugins/pstack`. Routers `pstack` and `agent-skills` index them.