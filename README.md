# scene-writer

A Claude Code skill that writes 7-second, phrase-teaching video scripts (Spanish, Korean, French) using a
**Generator → Critic → Revise** loop. The output is paste-ready text for a video-generation workflow.

## What it does
1. **Phrase gate** – classifies the phrase: can its meaning be read from the picture alone? (`references/phrase-gate.md`)
2. **Creative operators** – picks a different scene-building operator per script (`references/operators.md`) and calibrates on per-language KEEP examples (`references/examples/`).
3. **Critic** – an independent subagent lints each draft against known failure patterns (`references/critic.md`), up to 4 rounds.
4. **Log** – appends each final script to `scene-writer/runs/log.jsonl` (created locally; git-ignored here).

## Install
Copy the `scene-writer/` folder into your project's `.claude/skills/` (or `~/.claude/skills/`), then ask Claude Code:
`scene-writer: write scripts for "Ya es tarde." (es)`.

## Honest limits
- The operators and gates are **hypotheses** drawn from one reviewer's history (about 700 verdicts), not proven rules.
- The Critic is a **lint for known failure patterns, not a predictor of "keep"**: on held-out data a content-only critic separated KEEP from the rest at chance level (AUC 0.55). A script that passes the Critic can still be bland.
- Phrase type matters more than scene quality: time, logic and "unheard speech" phrases were killed in nearly every version tried.

The examples are written for one project's characters and style; adapt `house-style.md` and the examples to your own.
