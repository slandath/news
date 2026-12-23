# Active spec

This file points to the feature spec that governs the current task's scope. Workers read this file first. How the change ships (branch, PR, review, merge, deploy) is always `specs/agent-pr-workflow.md`, whichever spec is active here.

- Active: `specs/ui-polish-spec.md` (best current guess — see note below)
- NOTE (2026-12-16): add-feed (#69→#73/#75) and the Harbor redesign (#66→#67) look implemented and merged; generic-extractor (#70) is closed. ui-polish has no matching implementation commit, so it is the most likely remaining work — but this is inferred from git history, not confirmed. Correct this pointer if another spec governs.
- To switch tasks: replace the Active line above with the new spec path. No other file governs until pointed here.
