# CIMON Harness Common Plugin

`common`은 제품 프로젝트 전반에 공유되는 AI 협업 도구 모음이다.

## 설치

```text
/plugin marketplace add https://git.cimon.dev/kappa/harness.git
/plugin install common@cimon-harness --scope project
```

업데이트:

```text
/plugin marketplace update cimon-harness
/plugin update common@cimon-harness --scope project
```

## 커맨드

| 커맨드 | 설명 |
|---|---|
| `/common:commit` | 스테이징된 변경사항을 분석해 Conventional Commits 형식 커밋 메시지 생성 |
| `/common:mr <타겟브랜치>` | 타겟 브랜치 대비 diff를 분석해 MR 제목 + 본문 생성 |
| `/common:caveman [lite\|full\|ultra\|off]` | 출력 압축 모드 토글 (기본값: full) |
| `/common:issue-analyze <요청>` | 모호한 요구사항을 인터뷰해 구현 범위와 검증 기준 정리 |
| `/common:qa-spec <기능 설명>` | 기능/커밋 분석 → TC 기반 QA 스펙 문서 생성 |
| `/common:review [범위]` | MR 전 변경사항의 blocking issue 검토 |

## Skills

커맨드 호출 없이 자연어 요청에도 자동 적용된다.

| 스킬 | 트리거 |
|---|---|
| `commit` | "커밋 메시지", "write a commit" |
| `mr` | "MR 작성", "머지 리퀘스트" |
| `caveman` | "caveman", "압축 모드", "/caveman" |
| `issue-analyze` | "이슈 분석", "요구사항 분석", "인터뷰", "모호한 부분", "ouroboros" |
| `qa-spec` | "QA 스펙", "테스트 명세", "QA 항목" |
| `review` | "review", "리뷰", "검토", "코드 리뷰" |
| `karpathy-guidelines` | 모든 구현 작업에 패시브 적용 |
| `brief` | 구현된 변경사항을 짧게 요약 |
| `quick` | 변경사항과 예외 처리를 사용자 관점에서 요약 |
| `order` | 개발 전 작업지시서 작성 |
| `report` | 개발 완료 후 작업 결과와 검증 내용 보고 |

## 운영 원칙

- 제품 도메인 지식은 각 제품 프로젝트에 둔다. Common은 범용 자산만.
- Private 유지. fork, public mirror 금지. 민감정보 커밋 절대 금지.
- Common 변경은 전 제품 프로젝트에 영향. MR 전 반드시 검토.
