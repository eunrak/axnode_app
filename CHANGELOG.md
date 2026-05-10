# CHANGELOG

## 2026-05-07 — White redesign + AI adapter + DB workflow patch

기존 9,592 lines 위에 패치만 누적 (BUILD ORDER (c) 옵션). 5단계까지의 모든 기능은 그대로 유지.

### Step 1 — 화이트 디자인 + 폰트 + 상태 좌측 보더
- `:root` CSS 변수를 화이트 베이스로 교체 (`--color-bg #FFFFFF`, `--color-primary #0A0A0A`, `--color-accent #2563EB` 등). `--bg-primary/secondary/tertiary`, `--text-primary/secondary/muted`, `--border-default/strong` 토큰 추가.
- Google Fonts CDN으로 Fraunces / Inter Tight / Inter / JetBrains Mono import. `--font-display / --font-heading / --font-body / --font-mono` 분리. h1은 Fraunces, h2~h4는 Inter Tight, body는 Inter, 코드는 JetBrains Mono.
- 카드 그림자 제거, 1px 보더만으로 분할 (`--shadow-card: none`). 모달과 hover 시에만 1단계 그림자.
- 상태 배지(`.status-badge`)를 배경 채움 → 좌측 2px 보더 + 텍스트 컬러 스타일로 전환. 6개 상태 모두 적용.
- 다크 모드 토큰도 같은 화이트 디자인 톤다운(검정 캔버스 + 1px 보더) 세트로 갱신.

### Step 2 — AI 어댑터 (Claude + Gemini)
- `callClaude` → `callAI(systemPrompt, userPrompt, expectJson, opts)` 단일 진입점으로 일반화. 기존 `callClaude`는 alias로 남겨 phase 1~5 호출자 호환.
- Provider 분기: Claude는 `api.anthropic.com/v1/messages` (기존 헤더 유지), Gemini는 `generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key=...` (systemInstruction + contents 구조).
- 공통 후처리: `\`\`\`json\`\`\`` 펜스 우선 → 실패 시 첫 `{`/`[` ~ 마지막 `}`/`]` 슬라이스 후 `JSON.parse`.
- API 키 객체 마이그레이션: `localStorage['pbchub_apiKey']`가 단일 문자열 → `{ claude: "...", gemini: "..." }`로 자동 전환. `getApiKey(provider)` / `setApiKey(provider, key)` / `getAllApiKeys()`.
- AI 설정 분리: `localStorage['pbchub_aiConfig'] = { provider, models: { claude, gemini } }`. `getAiConfig` / `setAiConfig` 헬퍼.
- `testAiConnection(provider)` — provider별 1회 핑 호출로 연결 검증.

### Step 3 — Store.replaceAll + 30s 디바운스 + IndexedDB 자동 백업
- `Store.update`의 `save()`를 30초 디바운스로 변경. `Store.flush()`로 즉시 저장 가능.
- `beforeunload` / `pagehide` / `visibilitychange(hidden)` 시점에는 자동 flush로 손실 방지.
- `Store.replaceAll(newState)` 추가 — 외부 데이터(데모 시드, DB 복원)를 통째 교체. `defaultState` 누락 키 자동 보강 + 즉시 flush + notify + cross-tab broadcast.
- IndexedDB `pbchub_backup` DB의 `snapshots` object store에 5분 간격 자동 백업, 직전 3개만 보존.
- `Store.listSnapshots()` / `Store.getSnapshot(id)` 노출 → 설정 [자동 백업 보기] 모달에서 복원 흐름 진입.

### Step 4 — DB 파일 export/import + demo_data.json + 데모 로드
- DB 파일 envelope: `{ schemaVersion: 1, exportedAt, app: 'pbchub', checksum: 'fnv1a-xxx', data }`. `computeChecksum`은 외부 의존성 없는 FNV-1a 32-bit.
- `downloadDbFile()` — `pbchub_db_YYYYMMDD_HHmm.json`으로 다운로드.
- `importDbFromFile(file)` → JSON 파싱 → envelope/raw 자동 감지 (`unwrapImported`) → diff 미리보기 모달(컬렉션별 현재/파일/변동 표) → [덮어쓰기 / 병합 / 취소].
- 병합 모드: 항목 ID 기준 누락분만 추가. 덮어쓰기는 `Store.replaceAll`.
- `demo_data.json` 신규 생성 (사용자 6명, 프로젝트 1, 항목 30건, 채팅 1, 코멘트 3, 메시지 4, 알림 3 등).
- `loadDemoData()` — `fetch('demo_data.json')` → 현재 데이터 자동 백업 다운로드 → `Store.replaceAll` → #dashboard 이동.
- 진입점: setup 화면 [데모 데이터로 시작] 버튼, 빈 대시보드 placeholder 안 버튼, 설정 [데모 데이터 로드] 버튼.

### Step 5 — 설정 화면 확장
- API 키 카드 전면 재작성. Provider 라디오 카드 2개 (Claude / Gemini), 활성은 1.5px 검정 보더.
- Claude / Gemini 키 인풋 양쪽 — password type + [표시 토글] + [저장] + [삭제] + 마스킹 표시(`maskApiKey`).
- 모델 드롭다운 양쪽 (Claude: opus-4-5/sonnet-4-6/haiku-4-5, Gemini: 2.0-flash/1.5-pro/1.5-flash).
- [연결 테스트] 버튼 — 현재 Provider에 핑 → 결과 인라인 표시 (성공/실패/테스트중 각 컬러 좌측 보더).
- 데이터 관리 카드: [DB 파일 내보내기] / [DB 파일 복원] / [데모 데이터 로드] / [자동 백업 보기] / [전체 데이터 초기화].

### 신규/변경 파일
- `index.html` — phase 1~5 골격은 보존, 위 5개 영역만 패치.
- `demo_data.json` — 신규 생성.
- `CHANGELOG.md` — 본 문서.
- `README.md` — 새 디자인 시스템·AI 어댑터·DB 파일 워크플로우·데모 데이터 섹션 갱신.

### 의도적 트레이드오프 (`// TODO(decision)`)
- priority/role 배지는 phase 1~5의 pill 스타일을 유지 (status만 좌측 보더 적용). 일관성 위해 추후 함께 변환 가능.
- 30초 디바운스는 `beforeunload` flush로 손실 위험 완화했지만, 강제 종료(브라우저 크래시) 시 최대 30초 분량 잃을 수 있음.
- `loadDemoData`는 `file://` 환경에서 fetch 차단됨. 그 경우 안내 토스트 + 설정의 [DB 파일 복원]으로 폴백 안내.

### 브라우저 검증
- 첫 진입 → setup 화면에 [데모 데이터로 시작] 버튼 노출, 화이트 캔버스 + Fraunces/Inter 렌더링 OK.
- 설정 → Provider 전환 → Claude/Gemini 키 입력 → 연결 테스트 → 인라인 결과 표시.
- 설정 → DB 파일 내보내기 → 다운로드된 JSON에 schemaVersion + checksum 포함.
- 설정 → DB 파일 복원 → diff 미리보기 모달 → 덮어쓰기/병합 동작.
- 5분 후 IndexedDB에 자동 백업 누적 → [자동 백업 보기]로 복원 흐름 진입 가능.
