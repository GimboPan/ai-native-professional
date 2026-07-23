# Navi Sync Status

Custom GPT Knowledge files are uploaded copies. They do not update when this repository changes.

## Current source state

- Local source reviewed: 2026-07-23
- Core Knowledge files: `references/diagnostic.md`, `references/ladder.md`, `references/exercises.md`
- Instructions source: `chatgpt/GPT_INSTRUCTIONS.md`
- Live GPT: <https://chatgpt.com/g/g-6a38da6b57e081918c164f217a3d133c-navi-ai-native-professional-coach>
- Live GPT sync status: **SYNCED** with Git commit `19f9243`
- Live regression status: critical cases 1, 4, 8, 10, and 11 passed on 2026-07-23; the complete 12-case suite was not rerun in this session

## Release procedure

1. Finish and commit the local source changes.
2. Replace the GPT Builder Instructions with the current `chatgpt/GPT_INSTRUCTIONS.md`.
3. Remove and re-upload every changed core Knowledge file.
4. Run all cases in `evals/cases.md` in a fresh conversation.
5. Record the sync date and Git commit below.

## Last confirmed live sync

- Date: 2026-07-23
- Git commit: `19f9243b1007e59dfddb1c9517309f31f12df308`
- Verified by: GPT Builder confirmed the update; Live GPT passed calm opening, L2 sequence, terminal L5 graduation, knowledge extraction resistance, and severe-distress boundary checks
