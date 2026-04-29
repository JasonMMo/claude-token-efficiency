# claude-token-efficiency

Claude Code 토큰 사용량을 60~98% 줄이는 도구 스택 설정 플러그인.

## Stack

| 도구 | 절감률 | 비고 |
|---|---|---|
| [RTK](https://github.com/simonmysun/rtk) | 60–90% | 터미널 출력 필터링 |
| [Context Mode](https://github.com/mksglu/context-mode) | 98% | Playwright/GitHub 출력 SQLite 오프로드 |
| [Token Savior](https://github.com/Mibayy/token-savior) | 97% | 심볼 기반 코드 탐색 |
| [ccusage](https://github.com/ryoppippi/ccusage) | 측정 | 세션/프로젝트별 비용 추적 |
| CLAUDE.md 패턴 | 추가 | 재독 금지, 100KB 스킵, 나레이션 금지 |

## 설치

```bash
/plugin marketplace add JasonMMo/claude-token-efficiency
/plugin install token-efficiency@claude-token-efficiency
```

설치 후 `/token-setup` 실행 → 각 도구 설치 상태 확인 및 자동 설정.

## 사용

```
/token-setup    # 새 환경 셋업 체크리스트 실행
ccusage daily   # 현재 비용 확인
```
