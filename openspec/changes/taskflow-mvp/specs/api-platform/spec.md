## ADDED Requirements

### Requirement: 표준 에러 응답 형태
시스템은 모든 4xx/5xx 응답을 `{ "error": { "code", "message", "meta"? } }` 형태로 반환해야 한다(SHALL). `code`는 SCREAMING_SNAKE_CASE, `message`는 한국어여야 한다(MUST).

#### Scenario: 일관된 에러 본문
- **WHEN** 임의의 요청이 4xx 또는 5xx로 실패하면
- **THEN** 응답 본문은 `error.code`(기계 판독용)와 `error.message`(한국어)를 포함하며, 필요 시 `error.meta`(예: `limit`, `actual`)를 포함한다

#### Scenario: 정의된 에러 코드 집합
- **WHEN** 표준 실패 케이스가 발생하면
- **THEN** `code`는 다음 중 하나다: `VALIDATION_ERROR`, `TOO_LONG`, `INVALID_CREDENTIALS`, `TOKEN_EXPIRED`, `FORBIDDEN`, `NOT_OWNER`, `NOT_FOUND`, `EMAIL_TAKEN`, `CANNOT_LEAVE_AS_OWNER`

### Requirement: JWT 인증 및 팀 멤버십 인가
시스템은 보호된 엔드포인트에서 `Authorization: Bearer` JWT를 검증하고, 모든 `/teams/{id}/*` 경로에서 `current_user.team_id == id`를 확인해야 한다(SHALL). 검증 실패는 `401`, 멤버십 불일치는 `403`으로 처리해야 한다(MUST).

#### Scenario: 토큰 누락/만료
- **WHEN** 보호된 엔드포인트에 토큰 없이 또는 만료된 토큰으로 접근하면
- **THEN** 시스템은 `401 TOKEN_EXPIRED`를 반환한다

#### Scenario: 팀 멤버십 격리
- **WHEN** team=1 사용자가 `GET /teams/2/tasks` 등 다른 팀 경로에 접근하면
- **THEN** 시스템은 `403 FORBIDDEN`을 반환한다(읽기/쓰기 모두 동일)

### Requirement: OpenAPI / Swagger 문서
시스템은 FastAPI 내장 OpenAPI 문서(`/docs` Swagger UI)를 활성화하고, 18개 엔드포인트 전부에 요청/응답 스키마·예시·표준 에러 응답을 문서화해야 한다(SHALL). Swagger UI에서 JWT 인증 후 보호 엔드포인트를 직접 호출할 수 있어야 한다(MUST).

#### Scenario: Swagger UI 접근
- **WHEN** 사용자가 브라우저로 `/docs`에 접근하면
- **THEN** 18개 엔드포인트가 그룹(Auth/Team/Task/Chat)별로 스키마·예시와 함께 표시된다

#### Scenario: 문서에서 인증된 호출
- **WHEN** 사용자가 Swagger UI의 "Authorize"에 JWT를 입력하고 보호 엔드포인트를 실행하면
- **THEN** 요청에 `Authorization: Bearer` 헤더가 첨부되어 실제 응답을 받는다

### Requirement: 환경 분리 (로컬 SQLite ↔ 운영 Neon)
시스템은 동일 코드베이스에서 `DATABASE_URL` 환경변수만으로 로컬 SQLite와 운영 Neon PostgreSQL을 전환해야 한다(SHALL). 시각은 UTC로 저장하고 ISO 8601 `Z`로 직렬화해야 한다(MUST).

#### Scenario: 로컬 SQLite 기동
- **WHEN** `DATABASE_URL`이 `sqlite:///...`로 설정되어 앱이 기동하면
- **THEN** 시스템은 SQLite에 4테이블을 생성하고 정상 동작한다

#### Scenario: 운영 Neon 기동
- **WHEN** `DATABASE_URL`이 Neon PostgreSQL(pooled)로 설정되어 배포되면
- **THEN** 시스템은 동일 코드로 PostgreSQL에 연결해 동작한다

#### Scenario: 시각 직렬화
- **WHEN** `created_at`을 포함한 리소스를 직렬화하면
- **THEN** 값은 UTC 기준 ISO 8601 `Z` 형식(예: `2026-05-13T14:30:00Z`)으로 반환된다
