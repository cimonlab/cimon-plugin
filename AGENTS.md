# CIMON Harness 작업 지침

이 저장소는 CIMON 사내 AI 협업 하네스 자산을 Claude Code와 Codex plugin marketplace 형식으로 배포하는 중앙 저장소다. 현재 `common` 플러그인 하나를 운영한다.

## 저장소 구조

```text
.agents/plugins/marketplace.json       # Codex marketplace 선언
.claude-plugin/marketplace.json       # marketplace 선언
.claude/settings.json                 # Claude Code 세션 훅 설정
plugins/common/                       # common plugin 루트
├─ .claude-plugin/plugin.json         # plugin 메타데이터
├─ .codex-plugin/plugin.json          # Codex plugin 메타데이터
├─ skills/                            # 내부 절차 자산
└─ hooks/hooks.json                   # SessionStart 훅
docs/RELEASE-NOTES.md                 # 릴리스 노트
```

## 구현 작업 원칙

모든 구현 작업에 다음 원칙을 적용한다.

- 코딩 전 요구사항과 가정을 확인한다. 여러 해석이 가능하거나 성공 기준이 불명확하면, 영향을 설명하고 필요한 정보를 사용자에게 요청한다.
- 요청된 문제를 해결하는 가장 단순한 구현을 선택한다. 요청하지 않은 기능, 단일 사용처를 위한 추상화, 불가능한 상황을 위한 방어 코드는 추가하지 않는다.
- 필요한 파일과 줄만 수술적으로 변경한다. 인접 코드·주석·포매팅을 임의로 정리하거나, 정상 동작하는 코드를 리팩터링하지 않는다. 기존 스타일을 유지하며 내 변경으로 불필요해진 import와 변수만 제거한다.
- 변경된 모든 줄은 사용자 요청과 직접 연결되어야 한다.
- 다단계 작업은 구현 전에 검증 가능한 목표와 확인 방법을 포함한 간단한 계획을 세운다. 작업은 해당 성공 기준이 충족될 때까지 검증한다.

## 유지보수 원칙

- `common`은 얇게 유지한다. 제품 비의존 범용 자산만 두고 제품 도메인 지식은 각 제품 프로젝트에 둔다.
- 저장소와 플러그인은 private로 유지한다. public mirror 또는 fork를 만들지 말고, 민감정보를 절대 커밋하지 않는다.
- `common` 변경은 모든 제품 프로젝트에 영향을 줄 수 있다. 병합 요청 전에 변경 범위와 호환성을 반드시 검토한다.

## Claude Code 플러그인 사용

Claude Code 설치와 업데이트 절차는 `CLAUDE.md` 및 각 README에 있는 프로젝트별 명령을 따른다.

## Codex 플러그인 적용

Codex 사용자는 GitHub 저장소를 marketplace로 등록한 뒤 `common` 플러그인을 설치한다.

```powershell
codex plugin marketplace add https://github.com/cimonlab/cimon-plugin.git --sparse .agents/plugins --sparse plugins/common
```

등록 후 설치와 확인은 다음 명령을 사용한다.

```powershell
codex plugin add common@cimon-common-plugin
codex plugin list
```

marketplace를 갱신한 뒤에는 `common` 플러그인을 다시 설치하고 새 Codex 대화에서 동작을 확인한다.

```powershell
codex plugin marketplace upgrade cimon-common-plugin
codex plugin add common@cimon-common-plugin
```
