## 1. 프로젝트 부트스트랩

- [ ] 1.1 백엔드 디렉토리 구조 생성(`backend/app/` — main, models, schemas, routers, auth, errors, db)
- [ ] 1.2 의존성 명시(`requirements.txt`: fastapi, uvicorn, SQLAlchemy, pydantic, passlib[bcrypt], python-jose, python-dotenv, pytest, httpx)
- [ ] 1.3 `.env.example` + `.gitignore` 작성(로컬 SQLite 파일·`.env`·`__pycache__` 제외)
- [ ] 1.4 `DATABASE_URL` 기반 엔진/세션 팩토리 작성(sqlite↔postgres 분기, 전역 엔진 재사용)
- [ ] 1.5 FastAPI 앱 생성 + CORS 허용 도메인 설정 + 기동 시 `create_all()`

## 2. 데이터 모델 (4테이블)

- [ ] 2.1 `users`(id, email UNIQUE, password_hash, team_id FK nullable, created_at) 모델
- [ ] 2.2 `teams`(id, name, invite_code UNIQUE, owner_id FK, created_at) 모델
- [ ] 2.3 `tasks`(id, team_id FK, title, status, creator_id FK, assignee_id FK nullable, created_at) 모델
- [ ] 2.4 `messages`(id, team_id FK, user_id FK, content, created_at) 모델
- [ ] 2.5 인덱스 추가(`tasks(team_id, created_at)`, `messages(team_id, created_at)`, `teams(invite_code)`, `users(team_id)`)
- [ ] 2.6 `created_at`을 UTC aware(`DateTime(timezone=True)`)로 저장하도록 구성

## 3. 공통 인프라 (api-platform)

- [ ] 3.1 표준 에러 형태 `{ error: { code, message, meta? } }` + 커스텀 `AppError` + 전역 예외 핸들러
- [ ] 3.2 pydantic validation 오류를 `400 VALIDATION_ERROR`로 매핑하는 핸들러
- [ ] 3.3 비밀번호 해시 유틸(bcrypt) + JWT 발급/검증 유틸(HS256, exp 24h, `JWT_SECRET`)
- [ ] 3.4 `get_current_user` 의존성(401 TOKEN_EXPIRED) + `require_team_membership` 의존성(403 FORBIDDEN)
- [ ] 3.5 OpenAPI 메타데이터 설정(`HTTPBearer` security scheme, 그룹 태그 Auth/Team/Task/Chat, `/docs` 활성화)

## 4. 인증 API (authentication)

- [ ] 4.1 `POST /auth/signup` — 이메일/8자+ 검증, 중복 409 EMAIL_TAKEN, 201+JWT
- [ ] 4.2 `POST /auth/login` — 검증, 실패 시 단일 401 INVALID_CREDENTIALS(이메일 노출 금지), 200+JWT(24h)
- [ ] 4.3 `POST /auth/logout` — stateless, 200만 반환
- [ ] 4.4 `GET /auth/me` — 현재 사용자(`id, email, team_id`) 반환, 응답/요청 스키마 + 예시 부여

## 5. 팀 API (team-management)

- [ ] 5.1 `POST /teams` — 이름 1~30자 검증, 초대코드 `^[A-Z]{4}-[0-9]{4}$` 자동 발급(UNIQUE 충돌 재시도), owner 지정 + team_id 갱신, 201
- [ ] 5.2 `POST /teams/join` — 형식400/미존재404/이미소속409, 성공 시 team_id 갱신 + redirect 응답
- [ ] 5.3 `GET /teams/{id}` — 멤버십 검증 후 팀 정보(결정 #8 추가 엔드포인트)
- [ ] 5.4 `GET /teams/{id}/members` — 멤버 목록 + owner 표시
- [ ] 5.5 `DELETE /teams/{id}/leave` — member는 team_id=NULL+200, owner는 409 CANNOT_LEAVE_AS_OWNER (결정 #9)

## 6. 칸반 태스크 API (kanban-tasks)

- [ ] 6.1 `POST /teams/{id}/tasks` — 제목 1~100자, status 기본 TODO, assignee 기본 생성자/nullable, 201
- [ ] 6.2 `GET /teams/{id}/tasks` — created_at 정렬 + 필터(전체/@me=assignee/미할당=null)
- [ ] 6.3 `GET /tasks/{id}` — 단일 카드 상세(멤버십 검증)
- [ ] 6.4 `PATCH /tasks/{id}/status` — TODO/DOING/DONE 검증, 그 외 400 (결정 #3 분리)
- [ ] 6.5 `PUT /tasks/{id}` — 제목/담당자 수정(assignee null 허용)
- [ ] 6.6 `DELETE /tasks/{id}` — creator OR owner만, 그 외 403 FORBIDDEN (결정 #6)

## 7. 채팅 API (team-chat)

- [ ] 7.1 `POST /teams/{id}/messages` — 1~1000자, 초과 시 400 TOO_LONG + meta{limit,actual}, 201
- [ ] 7.2 `GET /teams/{id}/messages?since=` — since 없으면 최근 50, 있으면 created_at 이후만, `(created_at,id)` 정렬, 빈 결과는 `[]`
- [ ] 7.3 `DELETE /messages/{id}` — 본인만, 타인/owner는 403 NOT_OWNER (결정 #6)

## 8. 프론트엔드 (Vanilla JS + Tailwind)

- [ ] 8.1 공통 `api.js`(fetch 래퍼: JWT 헤더 자동 첨부, 401 시 토큰 삭제 + /login redirect) + Tailwind CDN 레이아웃
- [ ] 8.2 회원가입/로그인 화면(클라이언트 validation, 에러 인라인 표시, 성공 시 분기 redirect)
- [ ] 8.3 팀 선택 화면(team_id=NULL 전용: 팀 만들기 + 초대코드 합류, 형식 검증/에러 케이스)
- [ ] 8.4 칸반 화면(3컬럼, 필터/정렬, 인라인 카드 추가, HTML5 드래그→PATCH status, 카드 모달 수정/삭제 확인)
- [ ] 8.5 채팅 화면(말풍선, 5초 폴링 since= 증분, 1000자 카운터, 본인 메시지 호버 삭제, empty state, 폴링 실패 backoff)
- [ ] 8.6 멤버 패널 + 403 화면 + 시각 KST 표시(`toLocaleString('ko-KR')`)
- [ ] 8.7 반응형(<768px 모바일: 컬럼 스와이프, 햄버거 메뉴, 채팅 풀스크린, 입력 포커스 시 폴링 2초)

## 9. 자동화 테스트 (pytest, 범위 변경)

- [ ] 9.1 테스트 픽스처(임시 SQLite + TestClient + 사용자/팀 헬퍼, 각 테스트 격리)
- [ ] 9.2 인증 테스트(signup 201/중복409/약함400, login 200/401, me 401, logout 200)
- [ ] 9.3 팀 테스트(생성+초대코드 형식, 합류 정상/400/404/409, leave member 200 / owner 409)
- [ ] 9.4 칸반 테스트(생성/조회 필터/status 400/삭제 권한 creator·owner·403)
- [ ] 9.5 채팅 테스트(전송 201/1000자 400 TOO_LONG, since 증분, 본인 삭제/타인 403 NOT_OWNER)
- [ ] 9.6 권한 격리 테스트(team=1 사용자가 /teams/2/* 접근 → 전부 403)
- [ ] 9.7 메시지 누락 0건 테스트(201 직후 since= 경계 조회 시 포함 확인)
- [ ] 9.8 에러 형태 테스트(대표 4xx 응답이 `{error:{code,message}}` 형태인지)

## 10. 배포 (Vercel + Neon)

- [ ] 10.1 Vercel 설정(`vercel.json` — 정적 프론트 + `api/index.py` FastAPI Serverless 엔트리)
- [ ] 10.2 Neon 연동 + `DATABASE_URL`(pooled)·`JWT_SECRET`·CORS 도메인 환경변수 설정
- [ ] 10.3 로컬 pytest 전체 통과 확인 → `/docs`에서 18개 엔드포인트 수동 스모크
- [ ] 10.4 배포 후 Neon 환경에서 회원가입→팀생성→칸반→채팅 스모크 1회
