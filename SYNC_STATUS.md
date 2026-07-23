# Navi Sync Status

Custom GPT Knowledge files are uploaded copies. They do not update when this repository changes.

## Current source state

- Local source reviewed: 2026-07-12
- Core Knowledge files: `references/diagnostic.md`, `references/ladder.md`, `references/exercises.md`
- Instructions source: `chatgpt/GPT_INSTRUCTIONS.md`
- Live GPT: <https://chatgpt.com/g/g-6a38da6b57e081918c164f217a3d133c-navi-ai-native-professional-coach>
- Live GPT sync status: **SYNCED** with the 2026-07-12 protocol fixes

## Release procedure

1. Finish and commit the local source changes.
2. Replace the GPT Builder Instructions with the current `chatgpt/GPT_INSTRUCTIONS.md`.
3. Remove and re-upload every changed core Knowledge file.
4. Run all cases in `evals/cases.md` in a fresh conversation.
5. Record the sync date and Git commit below.

## Last confirmed live sync

- Date: 2026-07-12
- Git commit: 1d8135e plus the current uncommitted protocol fixes
- Verified by: GPT Builder returned to My GPTs and listed Navi · AI Native Professional Coach
