# Harness — Claude Code 작업 지침

이 저장소는 CIMON 사내 AI 협업 하네스 자산을 Claude Code plugin marketplace 형식으로 배포하는 중앙 레포다.
현재 v0.1.0: `common` plugin 1개 운영 중.

## 저장소 구조

```text
Harness/
├─ .claude-plugin/marketplace.json      # marketplace 선언 (v0.1.0)
├─ .claude/settings.json                # Claude Code 세션 훅 설정
├─ plugins/common/                      # common plugin 루트
│  ├─ .claude-plugin/plugin.json       # plugin 메타 (v0.1.0)
│  ├─ skills/                          # 내부 절차 자산
│  │  └─ karpathy-guidelines/SKILL.md  # 코딩 원칙 (SessionStart 자동 로드)
│  ├─ hooks/
│  │  └─ hooks.json                    # SessionStart → karpathy-guidelines 로드
│  └─ README.md
└─ docs/
   └─ RELEASE-NOTES.md                 # v0.1.0 Release note
```

## Skills

자연어 요청에도 자동 적용된다. 사용자가 직접 호출할 필요 없음.

| 스킬 | 역할 |
|---|---|
| `karpathy-guidelines` | 코딩 원칙 — 모든 구현 작업에 패시브 적용 |

## Hooks

세션 이벤트에 자동 실행된다.

| 이벤트 | 동작 |
|---|---|
| `SessionStart` | `karpathy-guidelines/SKILL.md` 로드 |

## 설치 명령

```text
/plugin marketplace add https://github.com/cimonlab/cimon-plugin.git
/plugin install common@cimon-common-plugin --scope project
```

업데이트:

```text
/plugin marketplace update cimon-common-plugin
/plugin update common@cimon-common-plugin --scope project
```


## 유지보수 원칙

- **Common은 얇게**: 제품 비의존 범용 자산만. 도메인 지식은 각 제품 프로젝트에.
- **Private 유지**: visibility, fork, public mirror 금지. 민감정보 커밋 절대 금지.
- **변경 범위 통제**: common plugin 변경은 전 제품 프로젝트에 영향. MR 전 반드시 검토.
