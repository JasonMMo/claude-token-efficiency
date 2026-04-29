---
name: token-setup
description: Use when setting up token efficiency tools in a new Claude Code environment. Checks and installs RTK, Context Mode, Token Savior, and ccusage, then applies CLAUDE.md patterns.
model: haiku
user-invocable: true
allowed-tools: Read, Edit, Bash, Glob
---

# Token Setup

새 환경에서 Claude Code 토큰 절감 스택을 설치·설정합니다.

## Stack

| 도구 | 절감률 | 방식 |
|---|---|---|
| RTK (Rust Token Killer) | 60–90% | PreToolUse hook — 터미널 출력 필터링 |
| Context Mode | 98% | Plugin — Playwright/GitHub 출력을 SQLite로 오프로드 |
| Token Savior | 97% | MCP — 심볼 기반 코드 탐색 (파일 전체 대신 포인터) |
| ccusage | 측정 | CLI — 세션/프로젝트별 비용 추적 |
| CLAUDE.md 패턴 | 추가 | 파일 재독 금지, 100KB 스킵, 나레이션 금지 |

## Checklist

각 항목을 순서대로 확인하고, 없으면 설치합니다.

### 1. RTK

**확인:**
```bash
bash "$HOME/.claude/hooks/rtk-rewrite.sh" --version 2>/dev/null
```
없으면: https://github.com/simonmysun/rtk 참고하여 설치 후 `~/.claude/hooks/rtk-rewrite.sh` 배치.

**settings.json hook 등록 확인** — PreToolUse → Bash matcher에 아래 있어야 함:
```json
{
  "matcher": "Bash",
  "hooks": [{ "type": "command", "command": "bash \"$HOME/.claude/hooks/rtk-rewrite.sh\"" }]
}
```

### 2. Context Mode

**확인:** `settings.json`의 `enabledPlugins`에 `"context-mode@context-mode": true` 존재 여부.

없으면 `settings.json`에 추가:
```json
"enabledPlugins": { "context-mode@context-mode": true },
"extraKnownMarketplaces": {
  "context-mode": {
    "source": { "source": "github", "repo": "mksglu/context-mode" },
    "autoUpdate": true
  }
}
```

### 3. Token Savior

**확인:**
```bash
token-savior --version 2>/dev/null
```

없으면:
```bash
pip install "token-savior-recall[mcp]"
```

**settings.json MCP 등록:**
```json
"mcpServers": {
  "token-savior-recall": {
    "command": "<path-to-token-savior.exe>",
    "env": {
      "TOKEN_SAVIOR_CLIENT": "claude-code",
      "TOKEN_SAVIOR_PROFILE": "lean"
    }
  }
}
```
- Windows: `C:\Users\<USER>\AppData\Roaming\Python\<version>\Scripts\token-savior.exe`
- Mac/Linux: `~/.local/bin/token-savior`

### 4. ccusage

**확인:**
```bash
ccusage --version 2>/dev/null
```

없으면:
```bash
npm install -g ccusage
```

**기본 사용:**
```bash
ccusage daily     # 일별 사용량
ccusage monthly   # 월별 합산
ccusage session   # 세션별
ccusage blocks    # 5시간 빌링 윈도우
```

### 5. CLAUDE.md 패턴

프로젝트 또는 글로벌 `CLAUDE.md`에 아래 패턴이 있는지 확인하고 없으면 추가:

```markdown
- Don't re-read files unless they have changed since last read.
- Skip files over 100KB unless explicitly required.
- Execute tasks directly. Do not narrate steps or give status updates like "Now I will..." or "I have completed..."
```

## 완료 확인

모든 항목 설치 후 Claude Code 재시작, `ccusage daily`로 베이스라인 비용 기록.
