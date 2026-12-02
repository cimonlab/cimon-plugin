---
name: brief
description: Summarize implemented code changes concisely after a feature, fix, refactor, or configuration change. Use when the user asks for a brief, change summary, implementation summary, modified-file overview, or a short explanation of what changed. Inspect the current diff and relevant conversation context; do not implement changes or create a report file.
---

# Brief

Summarize confirmed code changes in a short, factual response. This is an inline summary skill; do not create or update a report document.

## Workflow

1. Establish the scope from the current request and conversation.
2. Inspect the relevant working-tree state with `git status --short` and `git diff --stat`. Include staged, unstaged, and relevant untracked files when applicable.
3. Read the relevant diff and surrounding code only as needed to explain the behavior change.
4. Report observed implementation changes only. Separate planned, unverified, and pre-existing items instead of presenting them as completed work.
5. Mention validation only when it was actually run or is explicitly present in the current context. If no validation ran, state `검증 실행 없음`.

## Output format

Use the user's language. Keep the default response to one short summary and three to five bullets:

```text
변경 요약: <무엇을 바꾸었고 어떤 동작이 달라졌는지 1~2문장>

- `<path>`: <핵심 변경>
- `<path>`: <핵심 변경>

검증: <실제로 실행한 빌드·테스트·리뷰 또는 `검증 실행 없음`>
```

Add `주의/후속` only when a meaningful limitation, skipped validation, or follow-up is supported by evidence.

## Boundaries

- Do not modify source files while summarizing.
- Do not claim a change is implemented from a plan, intent, or unverified assumption.
- Do not dump the full diff, logs, or sensitive values.
- If no relevant code change is found, say so explicitly and identify the inspected scope.
