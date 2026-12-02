---
name: scene-writer
description: "Write 7-second phrase-teaching video scripts for the review site (Spanish, Korean, French) with Creative Operators, an independent critic pass and one revision, and output paste-ready text for the site's manual script input. Use for 'scene-writer', '대본 만들어줘', '스크립트 써줘', 'write scripts/scenes for <phrase>', or a list of phrases that need video prompts."
---

# Scene writer

Generator → Critic → Revise for one phrase or a list of phrases. The output is text the user pastes into the site's manual script input. This skill never writes to the site or its database.

The knowledge here came from 709 real reviewer verdicts (2026-11-30). Two limits:
- The operators and gates are **hypotheses** the reviewer's history supports, not proven rules.
- The critic is a **lint for known failure patterns**, not a predictor of KEEP. On held-out data a content-only critic separated KEEP from the rest at chance level (AUC 0.55). Never present critic output as "this will be kept".

## Inputs

- `lang`: es, ko or fr.
- One or more phrases. Add the meaning if the user gave it; otherwise infer it and state your reading.
- Optional: number of scripts per phrase (default 3, site accepts 2–10), characters to use or avoid.

Never stop to ask when a sensible default exists. Proceed and state what you assumed.

## Procedure (per phrase)

1. **Phrase gate.** Classify the phrase with `references/phrase-gate.md`. If it is weak (not visible), say so in one line, then still write scripts, using the gate's strategies for weak phrases. Never refuse a phrase.
2. **Choose operators.** Read `references/operators.md`. Pick a different operator for each script, fitting the language and phrase type. Use different lead characters across the scripts. Then read the matching sections of `references/examples/<lang>.md`: the KEEP examples for the operators you picked, and the anti-operator section. Calibrate on them; never copy a scene, joke or line.
3. **Draft.** Write each script in the house format in `references/house-style.md`. Before moving on, run the fill-in-the-blank check on each: "after seeing the trigger, is this phrase the one thing anyone would say?" Rewrite any that fail.
4. **Critic.** Spawn ONE fresh subagent (`general-purpose`). Give it the path `references/critic.md` (absolute), `lang`, the phrase, its meaning, and the numbered drafts. Do not give it your operator choices or reasoning; it must judge the text cold. It returns one JSON line per draft.
5. **Loop until every draft passes (max 4 critic rounds).**
   - Round 1 `revise`: apply the critic's fix.
   - Any later failure, and every `drop`: do not patch again. Write a fresh script with a different operator and a new concept, not a variant of the failed one, and keep it different from the phrase's other scripts and from any killed scripts.
   - Send only the changed drafts to the next critic call, a new subagent each round, so it judges cold.
   - Stop when all drafts pass, or after round 4. A draft still failing after round 4 goes in the output marked `unresolved` with the critic's last note. Report that the phrase may need a different reading or a human call.
   - Record the round a draft passed in (`critic`: `pass r1` … `pass r4`, or `unresolved`).
6. **Output.**
   - A fenced code block, ready to paste, per phrase: `1. <Title>` on its own line, then the prompt text, a blank line between scripts. Titles follow the site pattern `<Character> — <Short Scene Name>`.
   - Below it, a short table: title, operator, critic result (pass, or the remaining defect).
7. **Log.** Append one JSON line per final script to `.claude/skills/scene-writer/runs/log.jsonl` (create the folder if needed): `{"date","lang","phrase","meaning","title","operator","critic","prompt"}`. Later, joining this log with site verdicts on exact prompt text tells which operators the reviewer actually keeps. This log is the data for the next critic; do not skip it.

For a list of phrases, one critic call may cover up to 6 phrases. Label each draft with its phrase so the critic judges each draft against its own phrase. For more than 6 phrases, split them across parallel subagents that each follow this file.

When remaking a phrase that was killed, collect its killed scripts first and pass them to the drafting step as "do not reuse these scenes, central jokes or mechanisms". Also check whether another video for the same meaning was already kept, and avoid duplicating its concept.

## Gotchas

- Exactly one spoken line: the target phrase, once, lip-synced. No other speech, narration, subtitles or text.
- The line must come after a visible trigger, and something must happen after it. The most common failure pattern is a scene with neither.
- Spectacle is welcome when it is one clean action done by the character's own body. Gadgets, transformations, magic and hidden mechanisms solving the problem are the strongest kill pattern (0 keep / 30 kill scripts).
- Recent batches show template fatigue: the same character trio in the same shape got killed in bulk. Vary characters and settings across a batch.
