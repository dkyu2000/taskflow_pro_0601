## Context

빈 저장소에서 TaskFlow MVP 전체를 구현한다. 입력은 `docs/`의 PDF 2종(프로그램 정의 + 스토리보드 v2)이며, 스택·DB·API·ACME(가정/제약/지표/예시)·범위 외가 사전 확정되어 있다. 따라서 이 design은 "무엇을 만들지"가 아니라 "확정된 스펙을 어떤 구조/라이브러리로 풀지"와 "스토리보드 빈틈을 메운 기술 결정"에 집중한다.

확정된 제약(변경 불가):
- 스택: Backend FastAPI(Python), Frontend Vanilla JS + Tailwind, DB 로컬 SQLite / 운영 Neon PostgreSQL, 배포 Vercel.
- 데이터: 4테이블(users/teams/tasks/messages), API 18개(Auth 4 / Team 5 / Task 6 / Chat 3).
- 보안: bcrypt 해시, JWT 24h stateless, 모든 `/teams/*`에 JWT+멤버십 검증.
- 동시성 가정: 팀당 ≤5명, 전체 동시 ≤50명. 채팅 5초 폴링(`since=` 증분).

## Goals / Non-Goals

**Goals:**
- 18개 엔드포인트를 스토리보드 계약(상태코드·에러 코드·JSON 형태)대로 구현.
- 로컬(SQLite)과 운영(Neon)을 `DATABASE_URL` 하나로 전환 가능한 단일 코드베이스.
- `/docs` Swagger UI에서 18개 엔드포인트를 인증 포함 직접 테스트 가능.
- pytest로 정상/엣지/실패 케이스 + 권한 격리 + 메시지 누락 0건 자동 검증.
- 신규 합류자가 회원가입→칸반/채팅 맥락 파악까지 5분 이내(정성).

**Non-Goals:**
- 알림, 파일 첨부, 전문 검색, 권한 세분화, 다국어, WebSocket(전부 범위 외 유지).
- JWT 갱신 토큰/블랙리스트, 토큰 탈취 대응(24h 만료로 감수).
- 자동 성능 측정(드래그 50ms 등은 정성 검증, 결정 #7).
- 멀티 팀 소속, 팀 추방/역할 변경.

## Decisions

### D1. ORM·드라이버: SQLAlchemy 2.x + `DATABASE_URL` 단일 진입점
- **선택**: SQLAlchemy(Declarative) ORM. 로컬 `sqlite:///./taskflow.db`, 운영 `postgresql+psycopg://...neon`. 엔진은 `DATABASE_URL` 환경변수로만 분기.
- **이유**: SQLite↔PostgreSQL 양쪽 호환이 ORM 레벨에서 가장 매끄럽다. 스토리보드가 "SQLAlchemy로 양쪽 호환"을 명시.
- **대안**: Tortoise ORM(async 친화) — async 일관성은 좋으나 Vercel Serverless + Neon pooled 환경에서 SQLAlchemy 사례/문서가 더 풍부. raw SQL — 양쪽 방언 차이를 직접 떠안아야 해 탈락.
- **마이그레이션**: MVP 단순화를 위해 시작 시 `Base.metadata.create_all()`로 테이블 생성. Alembic은 도입하지 않음(스토리보드가 마이그레이션 도구를 클로드코드 위임으로 둠 → 단순 우선).

### D2. 비밀번호 해시 / JWT
- **해시**: `bcrypt`(passlib의 `CryptContext` 또는 bcrypt 직접). 평문 저장 금지.
- **JWT**: `python-jose`(HS256), `exp` 24h, payload `{ sub: user_id, exp }`. 갱신 없음. 만료/누락 → `401 TOKEN_EXPIRED`.
- **로그아웃**: stateless. `POST /auth/logout`은 `200 {}` 만 반환, 서버 상태 변경 없음(결정 #5). 클라이언트가 localStorage 토큰 폐기.
- **시크릿**: `JWT_SECRET` 환경변수. 로컬은 `.env`(git 제외), 운영은 Vercel 환경변수.

### D3. 인가 모델 — 의존성으로 3단계 가드
FastAPI `Depends`로 계층화한다:
1. `get_current_user`: `Authorization: Bearer` 검증 → 실패 시 `401 TOKEN_EXPIRED`.
2. `require_team_membership(team_id)`: `current_user.team_id == team_id` 확인 → 불일치/미가입 시 `403 FORBIDDEN`. 모든 `/teams/{id}/*`에 적용.
3. 리소스 소유권:
   - `DELETE /tasks/{id}`: `task.creator_id == me` **또는** `team.owner_id == me` → 아니면 `403 FORBIDDEN`(결정 #6).
   - `DELETE /messages/{id}`: `message.user_id == me` 만 → 아니면 `403 NOT_OWNER`. owner여도 타인 메시지 삭제 불가.
- **근거**: 권한 격리 100%(Metric)를 가드 한 곳에 모아 회귀 테스트 용이.

### D4. "내 태스크" = `assignee_id`, 미할당 허용 (결정 #4)
- `tasks.assignee_id` FK→users **nullable**. "내 태스크" 필터 = `WHERE assignee_id = current_user_id`(creator 아님).
- 카드 생성 시 기본 담당자는 생성자(@me), "미할당(null)" 선택 가능.
- 필터 3종: 전체 `WHERE team_id=?` / @me `AND assignee_id=me` / 미할당 `AND assignee_id IS NULL`.

### D5. 상태 변경과 제목 수정 분리 (결정 #3)
- `PATCH /tasks/{id}/status { status }` — 드래그앤드롭 전용. 칸반 컬럼 이동.
- `PUT /tasks/{id} { title, assignee_id }` — 모달에서 제목·담당자 수정.
- **이유**: REST 의미 명확화 + 드래그(고빈도)와 편집(저빈도) 경로 분리.

### D6. 팀 떠나기 / owner 고정 (결정 #9, 신규)
- `DELETE /teams/{id}/leave`:
  - member → `users.team_id = NULL`, `200`. 이후 팀 선택 화면에서 재합류 가능.
  - owner → `409 CANNOT_LEAVE_AS_OWNER`. owner는 MVP에서 팀에 고정(팀 삭제/위임은 범위 외).
- **이유**: `teams.owner_id` NOT NULL 불변식을 지키면서 고아 팀을 원천 차단. C·04의 "떠나기 범위 외"는 폐기되고, "떠난 뒤 재합류" 흐름이 정식 지원됨.
- **트레이드오프**: owner가 영구히 묶임 → MVP 수용. 추후 위임 기능으로 해소 가능.

### D7. 채팅 폴링 + 시각 처리 (결정 ③ 명시)
- `GET /teams/{id}/messages?since=<ISO8601>` — `since` 없으면 최근 50개, 있으면 `created_at > since`만 반환(증분). 빈 배열이면 화면 무변화.
- 폴링 주기: 데스크탑 5초, 모바일 입력 포커스 시 2초(스토리보드 F·02). 네트워크 실패 시 exponential backoff 5→10→20→40→60s, 복구 시 `since=`로 재동기화.
- **시각**: 저장은 UTC aware(`datetime.now(timezone.utc)`), PostgreSQL `timestamptz`/SQLite는 ISO 문자열. 직렬화는 항상 `...Z`. 클라이언트는 `new Date(iso).toLocaleString('ko-KR')`로 KST 표시. → assumption "UTC 변환 X"보다 JSON `Z` 예시 우선.
- **메시지 누락 0건(Metric)**: POST 201 성공 메시지는 이후 모든 GET에 노출. `since` 경계는 `>`(초과)로 두되, 동일 `created_at` 충돌은 `(created_at, id)` 정렬로 방지.

### D8. 초대코드 생성/검증
- 형식 정규식 `^[A-Z]{4}-[0-9]{4}$`(예: `FRNT-2026`). 서버가 생성 시 무작위 발급 + `teams.invite_code` UNIQUE 충돌 시 재시도.
- 합류 시: 형식 오류 `400 VALIDATION_ERROR` / 미존재 `404 NOT_FOUND` / 이미 팀 소속 `409`(결정 #9로 "떠난 뒤 재합류" 안내).
- 클라이언트+서버 양쪽 검증.

### D9. 표준 에러 형태 + 전역 핸들러
- 모든 4xx/5xx: `{ "error": { "code": "<SCREAMING_SNAKE>", "message": "<한국어>", "meta": {…옵션} } }`.
- FastAPI `exception_handler`로 일원화(`HTTPException` 서브클래스 또는 커스텀 `AppError`). code 표(스토리보드 H·02): `VALIDATION_ERROR`, `TOO_LONG`, `INVALID_CREDENTIALS`, `TOKEN_EXPIRED`, `FORBIDDEN`, `NOT_OWNER`, `NOT_FOUND`, `EMAIL_TAKEN`, `CANNOT_LEAVE_AS_OWNER`.
- 보안: 로그인 실패는 이메일 존재 여부 무관 단일 메시지 `INVALID_CREDENTIALS`(timing 일정 지향).

### D10. Swagger / OpenAPI (범위 변경)
- FastAPI 내장 `/docs`(Swagger UI), `/redoc` 활성화. 운영에서도 노출(MVP·학습 목적).
- 모든 라우트에 pydantic `response_model` + `responses={4xx: ...}` + `examples` 부여 → 스키마·예시·표준 에러가 문서에 그대로 표시.
- `HTTPBearer` security scheme 등록 → Swagger UI에서 "Authorize"로 JWT 넣고 보호 엔드포인트 직접 호출 가능.

### D11. 프론트엔드 구조
- **MPA**(다중 HTML 페이지) 채택: 로그인/가입, 팀선택, 칸반, 채팅 등. Vanilla JS + Tailwind(CDN)로 빌드 단계 최소화.
- 공통 `api.js`: fetch 래퍼가 JWT 헤더 자동 첨부, `401` 응답 시 토큰 삭제 + `/login` redirect(route guard).
- 진입 분기: 로그인 응답 `team_id` → NULL이면 팀 선택, 아니면 `/teams/{id}` 칸반.
- 드래그: HTML5 native drag/drop, drop 시 `PATCH .../status`. 모바일은 길게 누르기 메뉴(< 768px).
- **근거**: SPA 라우팅/번들러 없이도 9화면 충분. 학습 단순성 + 스토리보드의 "파일 구조 위임" 범위.

### D12. 배포 (Vercel + Neon)
- Backend FastAPI → Vercel Serverless Functions(파이썬 런타임), Frontend 정적 파일 동일 프로젝트.
- Neon: Vercel Storage 연동으로 `DATABASE_URL`(pooled) 자동 주입. Serverless엔 pooled connection 사용(connection 폭주 방지).
- `main` push → 자동 배포.

## Risks / Trade-offs

- **[Serverless cold start + SQLAlchemy 엔진 재생성]** 폴링이 cold start를 자주 깨울 수 있음 → 엔진/세션을 모듈 전역에 생성해 warm 재사용, Neon **pooled** 엔드포인트 사용으로 connection 한도 보호.
- **[5초 폴링 부하]** 동시 50명 = 분당 ~600 GET → Vercel/ Neon 무료 티어 압박 가능 → `since=` 증분으로 페이로드 최소화, 빈 결과는 304 유사 처리(빈 배열). 한도 초과 시 폴링 주기 상향이 1차 완화책.
- **[SQLite↔PostgreSQL 미묘한 차이]** 자동증가 PK·`timestamptz`·대소문자 → ORM 타입(`Integer` PK, UTC aware `DateTime(timezone=True)`)으로 흡수, pytest를 SQLite로 돌려 회귀 검출. 단, 운영 전 Neon에서 최소 1회 스모크 확인 필요.
- **[JWT localStorage XSS]** assumption으로 수용(검증 안 함). Vanilla JS이므로 사용자 입력 렌더링 시 textContent 사용으로 XSS 표면 축소 권장.
- **[owner 영구 고정(D6)]** 1인 운영 팀에서 owner가 떠날 수 없음 → MVP 수용, 위임 기능은 후속.
- **[/docs 운영 노출]** 학습 목적상 공개하나, 실서비스 전환 시 인증 게이트 또는 비활성화 검토.

## Migration Plan

- 신규 저장소이므로 데이터 마이그레이션 없음. 첫 기동 시 `create_all()`로 스키마 생성.
- 배포: 로컬에서 pytest 전부 통과 → `main` push → Vercel 자동 배포 → Neon에서 회원가입~채팅 스모크 1회.
- 롤백: Vercel 이전 배포로 instant rollback. DB 스키마는 추가만 하므로 호환.

## Open Questions

- Neon 무료 티어 connection 한도가 동시 50명 폴링을 견디는지 — 배포 후 실측 필요(견디지 못하면 폴링 주기/SSE 검토, 단 SSE는 범위 외).
- Vercel Python Serverless에서 FastAPI 전체 앱을 단일 함수로 올릴지 vs 라우트 분할 — 단일 함수(`api/index.py`)로 시작, 콜드스타트 체감 시 재검토.
- 프론트 Tailwind CDN(런타임) vs 빌드 — MVP는 CDN, 번들 크기 이슈 시 빌드 전환.
