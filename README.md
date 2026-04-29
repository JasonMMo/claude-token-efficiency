# claude-token-efficiency

Claude Code 토큰 사용량을 60~98% 줄이는 도구 스택 플러그인.

설치하면 세션 시작 시 운영 규칙이 자동 로드되고, `/token-setup`으로 각 도구를 한 번에 설정할 수 있습니다.

## Stack

| 도구 | 절감률 | 방식 |
|---|---|---|
| [RTK](https://github.com/simonmysun/rtk) | 60–90% | PreToolUse hook — 터미널 출력 필터링 |
| [Context Mode](https://github.com/mksglu/context-mode) | 98% | Plugin — Playwright/GitHub 출력 SQLite 오프로드 |
| [Token Savior](https://github.com/Mibayy/token-savior) | 97% | MCP — 심볼 기반 코드 탐색 |
| [ccusage](https://github.com/ryoppippi/ccusage) | 측정 | CLI — 세션/일별/프로젝트별 비용 추적 |
| CLAUDE.md 패턴 | 추가 | 파일 재독 금지, 100KB 스킵, 나레이션 금지 |

---

## 설치

### 1. 플러그인 등록

```bash
/plugin marketplace add JasonMMo/claude-token-efficiency
/plugin install token-efficiency@claude-token-efficiency
```

또는 `~/.claude/settings.json`에 수동 추가:

```json
{
  "enabledPlugins": {
    "token-efficiency@claude-token-efficiency": true
  },
  "extraKnownMarketplaces": {
    "claude-token-efficiency": {
      "source": { "source": "github", "repo": "JasonMMo/claude-token-efficiency" },
      "autoUpdate": true
    }
  }
}
```

### 2. 도구 설치

Claude Code 재시작 후 `/token-setup` 실행:

```
/token-setup
```

RTK → Context Mode → Token Savior → ccusage 순서로 설치 상태를 확인하고 누락된 항목을 안내합니다.

---

## 사용 가이드

### 코드 탐색 — Token Savior

파일 전체를 읽기 전에 심볼 기반 탐색을 먼저 사용하세요.

| 도구 | 용도 |
|---|---|
| `find_symbol` | 함수/클래스 위치 검색 |
| `get_function_source` | 함수 소스만 가져오기 |
| `get_full_context` | 심볼 주변 컨텍스트 |

> 100KB 이상 파일은 반드시 심볼 탐색 사용. 파일 전체 Read는 마지막 수단.

### 비용 모니터링 — ccusage

```bash
ccusage daily            # 일별 사용량 + 모델별 분류
ccusage monthly          # 월별 합산
ccusage session          # 세션별 비용
ccusage blocks           # 5시간 빌링 윈도우
```

**ccusage 결과 읽는 법:**

| 항목 | 의미 | 대응 |
|---|---|---|
| Cache Read 급증 | 세션이 길어져 전체 컨텍스트 재로드 | `/compact` 실행 |
| Output 토큰 증가 | Claude 응답이 verbose해짐 | CLAUDE.md 패턴 확인 |
| Opus 비중 높음 | 단순 작업에 고비용 모델 사용 | 작업별 모델 역할 재확인 |

### 컨텍스트 관리

- **50% 도달 시** → `/compact` 실행 (Cache Read 비용의 주요 원인)
- **세션 분리** → 긴 작업은 여러 세션으로 나누기
- **파일 재독 금지** → 변경 없는 파일은 다시 읽지 않음

### 운영 규칙 (자동 로드)

플러그인 설치 시 아래 규칙이 세션 시작과 함께 항상 활성화됩니다:

- Token Savior MCP 우선 탐색
- ccusage로 비용 모니터링
- 50% 컨텍스트에서 `/compact`
- 나레이션/상태 업데이트 금지

---

## 모델 역할 (선택)

토큰 비용을 더 줄이려면 작업별로 모델을 분리하세요:

| 역할 | 모델 | 트리거 |
|---|---|---|
| 플래닝/오케스트레이션 | Opus | `/think`, `/orchestration-discipline` |
| 구현 | Codex | `Agent(subagent_type="codex:codex-rescue")` |
| 검증/버그픽스 | Sonnet | `/check`, `/hunt` |
| 문서/기타 | Haiku | `/record-practice`, `/learn` |
| 웹 리서치 | GLM | `glm-web-search` MCP |
