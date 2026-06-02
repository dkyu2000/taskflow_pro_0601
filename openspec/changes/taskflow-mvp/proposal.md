## Why

소규모 팀(3~5명)은 진행 상황을 칸반으로 보고, 짧은 대화로 합의하는 두 가지 행동을 끊임없이 오간다. 두 도구를 따로 쓰면 컨텍스트가 분리되고, 신규 합류자는 "지금 무슨 일이 돌아가는지"를 파악하는 데 오래 걸린다. TaskFlow는 칸반 + 팀 채팅(5초 폴링)을 한 화면에 묶어, 합류 후 5분 안에 맥락을 잡고 바로 일할 수 있게 한다.

이 제안은 TaskFlow MVP를 처음부터(빈 저장소) 구현하기 위한 것이다. 입력 컨텍스트는 `docs/TaskFlow_프로그램정의.pdf`와 `docs/TaskFlow_스토리보드.pdf`(v2, 42슬라이드)이며, 스토리보드의 결정 #1~#8을 그대로 반영하고 아래 추가 결정(#9)과 명시 사항을 포함한다.

## What Changes

- **인증**: 회원가입 / 로그인 / 로그아웃(stateless) / 현재 사용자 조회. bcrypt 해시 + JWT(24h, 갱신 없음).
- **팀**: 팀 생성(+초대코드 자동 발급), 초대코드 합류, 팀 정보 조회, 멤버 목록, 팀 떠나기. **1인 1팀** 모델(`users.team_id`, nullable).
- **칸반 태스크**: TODO/DOING/DONE 3컬럼, 카드 생성/조회/제목·담당자 수정/상태 변경(드래그)/삭제. `assignee_id`(nullable)로 "내 태스크" 정의, `created_at` 정렬.
- **팀 채팅**: 팀 단위 메시지 전송/조회(5초 폴링, `since=` 증분)/삭제(본인만). 메시지 1000자 제한.
- **API 플랫폼(횡단)**: JWT+멤버십 검증 미들웨어, 표준 에러 형태 `{ error: { code, message, ...meta } }`, 환경 분리(`DATABASE_URL`로 SQLite↔Neon), Vercel 배포.
- **(범위 변경) Swagger/OpenAPI**: FastAPI 내장 OpenAPI 문서(`/docs` Swagger UI)를 활성화하고, 18개 엔드포인트 전부에 요청/응답 스키마·예시·표준 에러를 문서화해 브라우저에서 직접 테스트 가능하게 한다. — 스토리보드에서 "테스트 자동화 범위 외"였으나 사용자 요청으로 도입.
- **(범위 변경) 자동화 테스트**: pytest 스위트로 기능 5종 + 인증 + 권한 격리(403) + validation(이메일/1000자/형식) + "메시지 누락 0건"을 검증. — 위와 동일하게 사용자 요청으로 도입.

### 결정 사항 (스토리보드 보강)

- **결정 #9 (신규) — 팀 떠나기/owner 처리**: `DELETE /teams/{id}/leave`에서 **member**는 `team_id=NULL`로 떠나고 이후 재합류 가능, **owner**는 `409 CANNOT_LEAVE_AS_OWNER`로 차단(MVP에선 owner는 팀에 고정). 스토리보드 C·04의 "기존 팀을 떠나야 합류 가능(범위 외)" 문구는 **폐기**된다.
- **명시 ② — `GET /teams`(내 팀 목록) 제거**: 1인 1팀 결정의 의도된 결과. `team_id` 하나로 소속이 결정되므로 목록 API는 두지 않는다. **되살리지 말 것.**
- **명시 ③ — 타임존**: 저장은 UTC aware, 직렬화는 ISO 8601 `Z`(스토리보드 JSON 예시 기준), 표시는 클라이언트에서 KST(`toLocaleString('ko-KR')`). assumption의 "UTC 변환 X"보다 JSON 예시의 `Z` 표기를 우선한다.
- **명시 ④ — Metric 단일화**: 신규 합류자 컨텍스트 파악 기준을 **5분 이내(정성 검증)** 로 통일한다(상충하던 "1분"은 폐기).

### Out of Scope (유지)

알림(이메일/SMS/푸시), 파일 첨부, 전문 검색, 권한 세분화(팀 owner/member 구분만), 다국어(한국어 UI만), WebSocket(5초 폴링으로 대체).

## Capabilities

### New Capabilities
- `authentication`: 회원가입·로그인·로그아웃·현재 사용자 조회, bcrypt 비밀번호 해시, JWT 발급/검증(24h, stateless).
- `team-management`: 팀 생성+초대코드 발급, 초대코드 합류, 팀 정보 조회, 멤버 목록, 팀 떠나기(1인 1팀, owner 고정).
- `kanban-tasks`: 3컬럼 칸반 카드의 생성·조회·수정·상태 변경·삭제, assignee 기반 "내 태스크", 생성순 정렬, 삭제 권한(creator/owner).
- `team-chat`: 팀 메시지 전송·폴링 조회(`since=`)·삭제(본인만), 1000자 제한, 메시지 누락 0건 보장.
- `api-platform`: 표준 에러 응답 형태, JWT+팀 멤버십 인가 미들웨어, OpenAPI/Swagger 문서(`/docs`), 환경 분리(SQLite↔Neon)와 Vercel 배포.

### Modified Capabilities
<!-- 기존 spec 없음 (openspec/specs 비어 있음). 변경되는 기존 capability 없음. -->

## Impact

- **신규 코드(빈 저장소에서 생성)**:
  - Backend: FastAPI 앱, SQLAlchemy 모델 4테이블(users/teams/tasks/messages), 라우터 18개, 인증·인가 미들웨어, 에러 핸들러, pytest 스위트.
  - Frontend: Vanilla JS + Tailwind 9개 화면(로그인·회원가입·팀선택·칸반·채팅·멤버·403·empty 등), fetch 클라이언트(JWT 헤더·401 처리), HTML5 드래그앤드롭, 5초 폴링.
- **API**: 18개 엔드포인트(Auth 4 / Team 5 / Task 6 / Chat 3). `GET /docs` Swagger UI 공개.
- **데이터베이스**: 4테이블 + 인덱스(`tasks(team_id, created_at)`, `messages(team_id, created_at)`, `teams(invite_code)` UNIQUE, `users.team_id`). 로컬 SQLite 파일 / 운영 Neon PostgreSQL, `DATABASE_URL`로 전환.
- **의존성(예상)**: fastapi, uvicorn, SQLAlchemy, pydantic, bcrypt(or passlib), python-jose(or pyjwt), pytest, httpx(TestClient). 구체 라이브러리 선택은 design에서 확정.
- **배포**: Vercel(프론트 정적 + 백엔드 Serverless Functions) + Neon. `main` push 시 자동 배포.
- **테스트/관측성**: pytest 자동 테스트 도입(범위 변경). 런타임 관측성은 `print` 디버깅 수준 유지(Sentry 등 없음).
