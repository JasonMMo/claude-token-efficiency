# Glob: **/*

## Token Efficiency

아래 도구들이 설치된 환경에서 코드 탐색 및 작업 시 우선 활용하세요.

### 코드 탐색 — Token Savior MCP 우선

파일 전체 읽기 대신 심볼 기반 탐색:
- `find_symbol` — 함수/클래스 위치 검색
- `get_function_source` — 함수 소스만 가져오기
- `get_full_context` — 심볼 주변 컨텍스트

파일 전체 Read는 마지막 수단. 100KB 이상 파일은 반드시 심볼 탐색 사용.

### 비용 모니터링 — ccusage

```bash
ccusage daily     # 현황 확인
ccusage session   # 세션별 비용
```

Cache Read 볼륨이 급증하면 `/compact` 실행.

### 컨텍스트 관리

- 50% 컨텍스트 도달 시 `/compact` 실행
- 이미 읽은 파일 재독 금지 (변경 없을 때)
- 나레이션/상태 업데이트 금지 — 결과만 출력
