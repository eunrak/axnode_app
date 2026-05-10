# PBC HUB

감사 자료 요청·수집·검토를 자동화하는 단일 페이지 웹 애플리케이션.

브라우저에서 `index.html`을 직접 열면 동작합니다. **빌드 도구·번들러·프레임워크·서버 없이** 순수 바닐라 JavaScript + 단일 HTML 파일로 구현되어 있습니다.

---

## 빠른 시작

```
C:\RuleX\ITGC\index.html
```

위 파일을 더블클릭하거나 브라우저로 직접 엽니다. 설치 단계는 없습니다.

1. 첫 진입 시 **setup 화면**에서 두 가지 중 하나를 선택:
   - **관리자 계정 생성** — 이름·이메일·부서 입력 후 빈 상태로 시작
   - **데모 데이터로 시작** — `demo_data.json`(사용자 6명·프로젝트 1·항목 30건)을 즉시 로드
2. 설정 화면에서 **AI Provider**를 선택하고 키를 등록하면 AI 파싱·검토·톤 보정이 활성화됩니다.
   - Claude (Anthropic) 또는 Gemini (Google) 양쪽 모두 지원, [연결 테스트] 버튼으로 즉시 검증.
3. 프로젝트와 팀원을 추가하고 요청자료를 등록하세요.

지원 브라우저: 최신 Chrome / Edge / Firefox / Safari (BroadcastChannel·crypto.subtle·IndexedDB 사용).

---

## 기술 구조

| 항목 | 내용 |
|---|---|
| 파일 | `index.html` 한 개 (~10,300 lines) + `demo_data.json` 시드 |
| 영속 저장 | `localStorage['pbchub_v1']` 단일 JSON, **30s 디바운스** 저장 (unload 시 즉시 flush) |
| 자동 백업 | IndexedDB `pbchub_backup` — 5분 간격, 직전 3개 스냅샷 |
| API 키 | `localStorage['pbchub_apiKey'] = { claude, gemini }` (provider별 분리, 메인 데이터와 격리) |
| AI 설정 | `localStorage['pbchub_aiConfig'] = { provider, models }` |
| 탭별 상태 | `sessionStorage` (현재 프로젝트·현재 채팅방·필터) |
| 외부 의존성 | lazy load CDN: SheetJS 0.18.5, PDF.js 3.11.174, JSZip 3.10.1 + Google Fonts |
| AI | **Claude + Gemini 어댑터** (`callAI` 단일 진입점) |
| 다른 탭 동기화 | BroadcastChannel + `storage` 이벤트 폴백 |

코드 구성 순서 (IIFE 안):
```
모듈 변수 → Store IIFE (load/replaceAll/flush/IDB 백업) → Utils
→ AI 어댑터 (callAI Claude+Gemini) → DB 파일 워크플로우 → Phase 2~5 helpers
→ Permissions → Toast/Modal → Router → Screens → Init
```

### 디자인 시스템 (화이트)

- **캔버스**: `--bg-primary: #FFFFFF`, 카드는 1px 보더만 (`--shadow-card: none`)
- **그림자**: 모달과 hover 시에만 1단계 (`--shadow-modal`, `--shadow-hover`)
- **폰트**: Fraunces (h1·display) / Inter Tight (h2~h4·heading) / Inter (body) / JetBrains Mono (code) — Google Fonts CDN
- **상태 표시**: 배경 채움 금지. 좌측 1~2px 보더 + 텍스트 컬러로만 표현 (`.status-badge`)
- **활성 강조**: 1.5px 검정 보더 (`--border-strong: #0A0A0A`) — Provider 라디오 등
- **다크 모드**: `body.dark` 클래스 + 같은 디자인 톤다운 (검정 캔버스 + 1px 보더)

---

## 데이터 모델

`localStorage['pbchub_v1']`에 단일 JSON으로 저장되는 9개 컬렉션:

```json
{
  "currentUserId": "user_xxx",
  "users":         [{ id, name, email, role, department, createdAt,
                       quietHoursStart?, quietHoursEnd? }],
  "projects":      [{ id, name, description, ownerId, memberIds,
                       createdAt, status }],
  "items":         [{ id, projectId, round, itemNumber, title, description,
                       periodStart, periodEnd, targetSystem, format, guideText,
                       priority, deadline, assigneeId, ccUserIds, reviewerId,
                       status, createdAt, updatedAt, viewedAt, submittedAt,
                       approvedAt, matchConfidence, lastReminders }],
  "files":         [{ id, itemId, uploaderId, filename, size, mimeType,
                       dataUrl, hash, uploadedAt, version,
                       aiReview: { status, issues[], completedAt }, comment }],
  "comments":      [{ id, itemId, parentId, authorId, type, body,
                       mentionedUserIds, attachmentFileIds, round,
                       checklist[], isResolved, createdAt, updatedAt,
                       deletedAt, readByUserIds }],
  "chats":         [{ id, type, name, memberIds, projectId, itemId,
                       createdBy, createdAt, lastMessageAt,
                       pinnedMessageIds, memberSettings }],
  "messages":      [{ id, chatId, authorId, body, mentionedUserIds,
                       quotedItemId, attachmentFileIds, reactions,
                       readByUserIds, createdAt, editedAt, deletedAt,
                       savedAsCommentId }],
  "notifications": [{ id, userId, type, itemId, projectId, title, body, link,
                       channels, isRead, queued, createdAt, deliveredAt,
                       scheduledFor }],
  "auditLog":      [{ id, action, payload, userId, at }],
  "appSettings":   { customHolidays[], timeAccel{}, emailPanelVisible }
}
```

---

## 단계별 구현 내역

### 1단계 — 기반

- 디자인 시스템 (CSS 변수 + 8pt 그리드, primary `#1E3A5F` / accent `#2E75B6` 등)
- Store IIFE: `getState / update / subscribe / audit / reload`
- Hash 기반 라우터 (`#dashboard`, `#items`, `#team`, `#chat`, `#settings` 등)
- 관리자 계정 생성 (#setup), 사용자 선택 로그인 (#login, 비밀번호 데모 생략 안내)
- 토스트 / 모달 (ESC·바깥 클릭 닫기) 컴포넌트
- 팀원 CRUD (역할 4종: ADMIN / REQUESTER / ASSIGNEE / REVIEWER, 본인 삭제 금지)
- 프로젝트 생성·선택 (탭별 `sessionStorage['pbchub_currentProjectId']`)
- 권한 함수 `hasPermission(action, context)`
- JSON 내보내기·전체 초기화

### 2단계 — 요청자료 등록 + AI 파싱

- 요청자료 등록 화면 `#items/new` 3탭: **텍스트 붙여넣기 / 파일 업로드 / 직접 입력**
- 파일 업로드는 SheetJS lazy load로 .xlsx/.xls/.csv 파싱 후 텍스트 변환
- Claude API 호출 (`callClaude(systemPrompt, userPrompt, expectJson=true)`, 모델 `claude-opus-4-5`, JSON 코드블록 추출)
- 파싱 결과 검토 화면 `#items/review`: 인라인 편집·행 추가/삭제·일괄 기한 적용
- 추천 담당자 매칭 — 부서 일치 +50점, 시스템 키워드 일치 +20점 (ASSIGNEE 풀)
- "확정 및 발송" → 라운드 자동 +1, status REQUESTED 일괄 변경
- 항목 리스트 `#items` — 필터(상태·담당자·우선순위·라운드·검색)·체크박스 일괄 액션
- 항목 상세 `#items/:id` — 메타·가이드·활동 이력·이전/다음 화살표
- 가시성 필터: REQUESTER/ADMIN은 전체, ASSIGNEE는 본인 할당, REVIEWER는 본인 검토건만
- 임시 파싱 상태(`_parseDraft`)는 모듈 변수 — 새로고침 시 의도적 소실

### 3단계 — 알림·리마인드·대시보드

- `sendNotification()` 추상화 (INAPP / EMAIL 채널)
- 헤더 종 아이콘 + 미읽음 배지 + 드롭다운 + "모두 읽음"
- 우측 하단 떠있는 **이메일 시뮬레이션 패널** (`#overlay-container`에 마운트하여 라우트 전환에도 보존)
- 영업일 유틸 — `isBusinessDay / addBusinessDays / businessDaysUntil` (한국 공휴일 하드코딩 + 사용자 추가)
- 자동 리마인드 스케줄러 (매 60s): UNVIEWED / D-3 / D-1 / D-Day / OVERDUE
  - 항목별 `lastReminders[type]`로 중복 방지
  - OVERDUE는 프로젝트 owner cc
- 야간 차단(quiet hours, 기본 09–18) — 외 시각이면 `queued=true`로 큐잉, 워킹타임 진입 시 자동 배달
- 시뮬레이션 시각 가속 (1x / 60x / 600x / 3600x) — 좌하단 sim 배너
- 수동 리마인드 모달 (템플릿 4종 + 코멘트 + 4시간 내 중복 경고)
- 역할별 대시보드:
  - **REQUESTER/ADMIN**: KPI 6개 (전체·진행중·완료·지연·AI이슈·미해결코멘트, 클릭 시 항목 리스트 필터 자동 적용) · 30일 누적 제출률 라인차트(Canvas DPR 보정) · 부서별 막대 · 지연위험 Top10
  - **ASSIGNEE**: 상태 탭 · D-day 카드 그리드 · 다가올 7일 마감 분포
  - **REVIEWER**: KPI 4개 + 4단계 워크플로우 부분 활성

### 4단계 — 자료 업로드·인라인 뷰어·AI 1차 검토·코멘트

- **자료 업로드**: 드래그앤드롭 + 다중 + 5MB/파일 + `FileReader.readAsDataURL` `onprogress`
  - "임시 저장"(IN_PROGRESS) / "제출하기"(AI_REVIEWING)
  - 파일 SHA-256 해시 + base64 인라인 저장 + version 자동 부여
- **AI 1차 검토** (`runAiReviewForFiles`)
  - SheetJS 첫 100행 / PDF.js 첫 5페이지 / 텍스트 5KB / 그 외 메타만 추출
  - Claude API 호출 (3회 재시도, 최종 실패 시 PENDING_REVIEW로 우회)
  - 이슈 카드: severity 좌측 컬러바 (HIGH 빨강 / MEDIUM 주황 / LOW 노랑) · 카테고리 배지 · message · evidence (monospace)
  - 처리 버튼 두 개: "수정하여 재업로드"(`[재업로드 예정]` 접두사) · "이상 없음 사유 입력"
  - 모든 이슈 처리 시 [최종 제출] 활성 → PENDING_REVIEW + 검토자 알림
- **인라인 뷰어** (전체 화면 오버레이, `#overlay-container`의 `.slot-viewer` 슬롯)
  - 좌(220px) 메타 + 다른 첨부 / 중(가변) 콘텐츠 / 우(320px) 탭(AI 검토·코멘트·이력)
  - **Excel/CSV**: SheetJS → 시트 탭 + 검색(매칭 셀 노란 배경) + 첫 1000행
  - **PDF**: PDF.js → 페이지별 canvas, 줌 토큰으로 중복 렌더 방지
  - **이미지**: zoom 컨트롤 (+/-/100%)
  - **텍스트**: pre + CSS counter 라인번호
  - 사용자명/일시 30개 대각선 워터마크 (opacity 0.07)
  - ESC / 외부 클릭 닫기, `view_file` 감사
  - `_viewerState` 키 비교로 Store tick 시 재렌더 방지
- **검토자 워크플로우**: 상단 주황 액션바 [승인 / 재요청 / 추가 요청]
  - **재요청**: 모달에 사유 + 체크리스트(줄 단위) + "정중한 톤으로 자동 보정" 토글(Claude 호출, 미리보기) → type=RE_REQUEST 코멘트 생성, status=RE_REQUEST, **round +1, lastReminders 리셋, viewedAt 클리어**
  - 승인 시 담당자·요청자 모두 APPROVED 알림
- **코멘트 시스템**
  - 마크다운 인라인 (`**굵게**`, `*기울임*`, `> 인용`, `@username`)
  - `@` 자동완성 드롭다운 (프로젝트 멤버)
  - 1단계 답글 (`parentId`)
  - 5분 내 본인 작성분 수정 ("(수정됨)" 표시), 소프트 삭제 ("[삭제된 메시지입니다]" 자리 보존)
  - 해결 토글, 미해결만 보기 토글, 영구링크 (`#items/:id?cmt=:cmtId`, 노란 flash 애니메이션)
  - 라운드별 그룹핑 헤더, RE_REQUEST 코멘트는 좌측 주황 + 체크리스트(담당자만 체크 가능, 모두 완료 시 검토자 알림)
- 라우터에 `?key=value` 쿼리 파싱 추가
- 설정 화면에 localStorage 사용량 게이지 (60% 노랑, 80% 빨강 + alert 배너)

### 5단계 — 채팅·일괄 다운로드·검색·다크모드·모바일

- **BroadcastChannel + Store.reload** — 같은 브라우저 다른 탭 실시간 동기화
  - `Store.update`가 `STATE_CHANGED` 브로드캐스트, 수신 측은 `Store.reload`(load + notify, 재브로드캐스트 X)
  - 미지원 브라우저는 `storage` 이벤트로 폴백
- **채팅 화면** `#chat`
  - 2-col: 좌(320px) 채팅방 목록 + 탭 [전체/1:1/그룹/프로젝트/항목] + 검색 + 새채팅
  - 우(가변) 메시지 패널: 헤더(멤버 이름·알림 설정·멤버 추가) + 메시지 + 입력
  - 같은 분·같은 작성자 연속 메시지는 아바타 1번만, "오늘"/"어제"/날짜 divider
  - **호버 액션**: 답장(인용 인서트) / 리액션(빠른 6개 👍 ✅ ❤️ 😀 🎉 🤔) / 코멘트로 저장 / 재요청 사유로 사용 / 복사 / 삭제
  - **항목 인용**: `/` 입력 시 항목 검색 팝업, 선택 시 메시지에 인용 카드
  - **`@`**: 멤버 자동완성 (phase 4 함수 재사용)
  - **음소거** per chat (NONE / MENTIONS_ONLY / ALL)
  - 채팅 종류 4종: DIRECT(자동 dedupe) / GROUP / PROJECT(프로젝트당 1개) / ITEM(항목당 1개)
  - 24개 워터마크 대각선 반복
- **항목 상세 → [채팅 시작 ▾]** 드롭다운: 담당자/요청자/검토자 1:1 또는 항목 그룹 채팅. 자동 findOrCreate + `_chatDrafts.quotedItemId` 자동 설정
- **민감정보 감지** (주민/계좌/카드 패턴) — 채팅 입력 시 인라인 경고 + 전송 시 confirm
- **외부 도메인 사용자 경고** — 채팅 멤버 이메일 도메인 다수파와 다른 사용자 있으면 상단 빨간 배너
- **일괄 다운로드 (JSZip)**
  - 항목 리스트 우상단 [⬇ 일괄 다운로드]
  - 범위(선택/필터/전체) × 포함(APPROVED만/모두) × INDEX.csv 토글
  - 폴더 구조 `/round{N}/{itemNumber_title}/v{V}_{filename}`
  - INDEX.csv는 BOM 포함, 항목번호/제목/담당자/검토자/상태/라운드/기한/승인일자/파일명/크기 컬럼
  - 진행률 바
- **글로벌 검색 Ctrl/Cmd+K** — 항목·코멘트(`?cmt=` 영구링크 포함)·채팅 메시지·파일 통합 검색, 카테고리별 그룹
- **다크 모드** — `body.dark` 클래스 + 전체 CSS 변수 오버라이드 세트 (localStorage `pbchub_darkMode`)
- **JSON 백업/복원** — 설정에서 [데이터 복원] (ADMIN). 파일 picker → 검증 → localStorage 덮어쓰기 → `Store.reload`
- **온보딩 카드** — 프로젝트에 항목 0이고 REQUESTER/ADMIN이면 그라데이션 카드 (1) 팀원 추가 (2) API 키 (3) 요청자료 등록. 첫 항목 등록 시 자동 사라짐
- **모바일 반응형** (≤768px)
  - 사이드바 햄버거 드로어
  - 프로젝트 선택 숨김
  - 채팅 shell 1열에 `show-panel` 클래스로 좌/우 단일 표시
  - viewer 좌/우 패널 숨김
  - 그리드 1열 폴백
- **사이드바 [채팅] 미읽음 배지** (`getTotalChatUnread`)

---

## 라우팅

| Hash | 화면 |
|---|---|
| `#setup` | 관리자 계정 생성 (사용자 0명일 때 강제) |
| `#login` | 사용자 선택 로그인 (로그아웃 상태) |
| `#dashboard` | 역할별 대시보드 |
| `#items` | 요청자료 리스트 + 필터 + 일괄 액션 |
| `#items/new` | 요청자료 추가 (3탭) |
| `#items/review` | 파싱 결과 검토 |
| `#items/:itemId` | 항목 상세 |
| `#items/:itemId?cmt=:cmtId` | 항목 상세 + 코멘트 영구링크 flash |
| `#team` | 팀원 관리 |
| `#chat` | 채팅 |
| `#settings` | 설정 |

---

## 권한 (`hasPermission(action, context)`)

| Action | ADMIN | REQUESTER | ASSIGNEE | REVIEWER |
|---|:-:|:-:|:-:|:-:|
| `view_team` / `view_items` / `view_dashboard` / `comment_create` | O | O | O | O |
| `create_project` / `create_item` / `edit_item` / `delete_item` / `bulk_edit_items` / `use_ai` / `send_reminder` | O | O | – | – |
| `add_user` / `delete_user` / `reset_data` / `manage_app_settings` | O | – | – | – |
| `upload_file` (본인 항목) | O | O | O (본인 할당) | – |
| `review_item` (본인 검토건) | O | – | – | O |
| `comment_resolve` | O | O | 작성자/참여자 | 작성자/참여자 |

가시성: ASSIGNEE는 본인 할당 항목만, REVIEWER는 본인 검토건만 (`getVisibleItems`).

---

## 항목 상태 흐름

```
DRAFT
  → REQUESTED (확정 및 발송)
    → VIEWED (담당자 처음 열람, 자동)
    → IN_PROGRESS (임시 저장 시)
      → AI_REVIEWING (제출하기)
        → AI_FLAGGED (이슈 발견)
            → 모든 이슈 처리 + [최종 제출]
        → PENDING_REVIEW (이슈 없음 또는 모든 이슈 처리 후)
          → APPROVED (검토자 승인) [종료]
          → RE_REQUEST (검토자 재요청, round +1) → 다시 위로
```

상태별 색상 (`status-*` CSS 클래스):
- DRAFT: subtle grey
- REQUESTED / VIEWED: accent blue
- IN_PROGRESS / AI_REVIEWING: warning orange
- AI_FLAGGED / RE_REQUEST: danger red
- PENDING_REVIEW: warning orange (강조)
- APPROVED: success green

---

## AI 호출

단일 어댑터 `callAI`가 활성 provider에 따라 Claude 또는 Gemini로 분기.

```js
callAI(systemPrompt, userPrompt, expectJson = true, opts = {})
  // provider = opts.provider ?? getAiConfig().provider
  // claude: POST api.anthropic.com/v1/messages
  //   headers: x-api-key / anthropic-version 2023-06-01 / anthropic-dangerous-direct-browser-access: true
  //   model: claude-opus-4-5 (default) | sonnet-4-6 | haiku-4-5
  // gemini: POST generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key=KEY
  //   body: { systemInstruction, contents, generationConfig }
  //   model: gemini-2.0-flash (default) | 1.5-pro | 1.5-flash
  // 공통 후처리: ```json``` 펜스 → 첫 { ~ 마지막 } 슬라이스 → JSON.parse
```

`callClaude`는 호환을 위해 `callAI` alias로 유지됨.

`testAiConnection(provider)` — provider별 1회 핑 호출로 연결 확인 (설정 화면 [연결 테스트] 버튼).

용도:
- AI 항목 파싱 (PBC 리스트 텍스트 → 구조화)
- AI 1차 검토 (요청 명세 vs 자료 비교 → 이슈 배열)
- 재요청 사유 톤 보정 (정중한 비즈니스 톤)

### API 키 / 설정 저장 구조

```js
localStorage['pbchub_apiKey']   // { claude: "sk-ant-...", gemini: "AIza..." }
localStorage['pbchub_aiConfig'] // { provider: "claude"|"gemini",
                                //   models: { claude: "claude-opus-4-5", gemini: "gemini-2.0-flash" } }
```

레거시 단일 문자열 키는 자동으로 `{ claude: "...", gemini: "" }`로 마이그레이션됨.

---

## DB 파일 워크플로우

설정 화면에서 4가지 진입점:

| 액션 | 효과 |
|---|---|
| **DB 파일 내보내기** | `pbchub_db_YYYYMMDD_HHmm.json` 다운로드. envelope = `{ schemaVersion: 1, exportedAt, app, checksum, data }` |
| **DB 파일 복원** | 파일 picker → JSON 파싱 → diff 미리보기 모달 (컬렉션별 현재/파일/변동) → [덮어쓰기 / 병합 / 취소] |
| **데모 데이터 로드** | `fetch('demo_data.json')` → 현재 데이터 자동 백업 다운로드 → `Store.replaceAll` |
| **자동 백업 보기** | IndexedDB 5분 간격 스냅샷 (직전 3개) 모달 → 선택 복원 (diff 미리보기 거침) |

체크섬은 외부 의존성 없는 FNV-1a 32-bit (변조 검출용). 불일치 시 진행 전 확인.

복원 모드:
- **덮어쓰기**: `Store.replaceAll(incoming)` — 현재 상태를 파일 내용으로 교체
- **병합**: 컬렉션별로 항목 ID가 현재에 없는 것만 추가 (기존 데이터 보존)

---

## 데모 환경 안내 / 한계

| 항목 | 한계 / 시뮬레이션 |
|---|---|
| 비밀번호 인증 | 데모이므로 생략 — 로그인 화면에 안내 배너 |
| 이메일 발송 | 실제 발송되지 않음 — 우측 하단 패널에 누적 표시 |
| 실시간 채팅 | 서버 없음 — BroadcastChannel로 같은 브라우저 다른 탭 간만 동기화 |
| 파일 저장 | base64 인라인, 5MB/파일 + localStorage ~5MB 총량 한계 |
| 시간 가속 | 데모 모드 (실제 시각 변경 없음) — sim 시각은 영업일/리마인드 평가에만 사용 |

---

## 외부 의존성

| 라이브러리 | 버전 | CDN | 용도 | 로드 방식 |
|---|---|---|---|---|
| SheetJS | 0.18.5 | jsdelivr | Excel/CSV 파싱·뷰어 | Lazy |
| PDF.js | 3.11.174 | cdnjs | PDF 텍스트 추출·뷰어 | Lazy |
| JSZip | 3.10.1 | cdnjs | 일괄 다운로드 ZIP 생성 | Lazy |
| Google Fonts | — | fonts.googleapis.com | Fraunces / Inter Tight / Inter / JetBrains Mono | 초기 로드 |
| Anthropic API | — | api.anthropic.com | AI (Claude provider) | 호출 시 |
| Generative Language API | v1beta | generativelanguage.googleapis.com | AI (Gemini provider) | 호출 시 |

---

## 키보드 단축키

| 키 | 동작 |
|---|---|
| `Ctrl/Cmd + K` | 글로벌 검색 모달 |
| `Esc` | 모달·뷰어·채팅 팝업 닫기 |
| `Enter` | 채팅 메시지 전송 |
| `Shift + Enter` | 채팅 줄바꿈 |

---

## 검증 시나리오

1. 첫 진입 → 관리자 계정 생성 → 자동 로그인
2. 설정에서 Claude API 키 등록 → 다크 모드 토글 확인
3. 팀원 추가 (ASSIGNEE / REVIEWER 1명 이상)
4. 프로젝트 생성 → 요청자료 추가 → 텍스트/엑셀 업로드 → AI 파싱
5. 검토 화면에서 추천 담당자 + 신뢰도 % 확인 → 확정 및 발송
6. ASSIGNEE 로그인 (다른 탭) → 인앱 알림 즉시 도착 확인
7. 자료 드래그앤드롭 → 진행률 → 제출 → AI 1차 검토 → 이슈 응답
8. 파일 미리보기 (Excel 시트탭·검색, PDF 페이지, 이미지 줌)
9. REVIEWER 로그인 → 재요청 (체크리스트 + 톤 보정) → 라운드 +1
10. 채팅 시작 (항목 상세 드롭다운) → `/` 항목 인용 → `@` 멘션
11. 호버 메뉴에서 "코멘트로 저장" + "재요청 사유로 사용" 확인
12. 두 탭 열고 다른 사용자로 로그인 → 채팅 실시간 동기화 확인
13. 항목 리스트 → 일괄 다운로드 → ZIP 폴더 구조 + INDEX.csv 확인
14. `Ctrl+K` 검색 → 항목/코멘트/메시지/파일 통합 결과
15. 모바일 폭(<768px)에서 햄버거 메뉴 + 채팅 풀스크린 확인
16. 새로고침 → 모든 데이터·필터·다크모드·읽음 상태 유지
17. 설정 → JSON 내보내기 → 데이터 복원 → 동일 상태 복귀

---

## 파일 구조

```
C:\RuleX\ITGC\
├── index.html      # 모든 코드 (HTML + CSS + JS, ~10,300 lines)
├── demo_data.json  # 시드 데이터 (사용자 6명·프로젝트 1·항목 30건)
├── README.md       # 이 문서 (PRD)
└── CHANGELOG.md    # 단계별 변경 요약
```

---

## 라이선스 / 저작권

내부 데모 / 학습용 프로젝트. 외부 의존성은 각 라이브러리의 라이선스(MIT)를 따릅니다.
#   a x n o d e _ a p p  
 