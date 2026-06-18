# CIMON COMMON Plugin

CIMON 공용 플러그인 저장소.

## 설치

Claude Code에서 marketplace를 등록하고 제품 repo에 plugin을 설치한다.

```text
/plugin marketplace add https://git.cimon.dev/kappa/harness.git
/plugin install common@cimon-common-plugin --scope project
```

업데이트:

```text
/plugin marketplace update cimon-common-plugin
/plugin update common@cimon-common-plugin --scope project
```


## 저장소 구조

```text
Harness/
├─ .claude-plugin/marketplace.json
├─ plugins/common/
│  ├─ .claude-plugin/plugin.json
│  ├─ commands/
│  ├─ skills/
│  ├─ agents/
│  └─ hooks/
└─ docs/
```
