## ADDED Requirements

### Requirement: 회원가입
시스템은 이메일과 비밀번호로 신규 계정을 생성하고 즉시 활성화하며, 비밀번호는 bcrypt로 해시하여 저장해야 한다(SHALL). 평문 비밀번호를 저장해서는 안 된다(MUST NOT). 회원가입 성공 시 `201`과 JWT를 반환해야 한다(SHALL).

#### Scenario: 정상 회원가입
- **WHEN** 유효한 이메일과 8자 이상 비밀번호로 `POST /auth/signup` 요청하면
- **THEN** 시스템은 `users`에 bcrypt 해시를 저장하고 `201`과 `{ token, user: { id, email, team_id: null } }`를 반환한다

#### Scenario: 이메일 형식 오류
- **WHEN** 형식이 올바르지 않은 이메일로 회원가입을 요청하면
- **THEN** 시스템은 `400 VALIDATION_ERROR`를 반환하고 계정을 생성하지 않는다

#### Scenario: 비밀번호 약함
- **WHEN** 8자 미만 비밀번호로 회원가입을 요청하면
- **THEN** 시스템은 `400 VALIDATION_ERROR`를 반환한다

#### Scenario: 이메일 중복
- **WHEN** 이미 가입된 이메일로 회원가입을 요청하면
- **THEN** 시스템은 `409 EMAIL_TAKEN`을 반환한다

### Requirement: 로그인
시스템은 이메일과 비밀번호를 검증하여 일치 시 `200`과 24시간 만료 JWT를 발급해야 한다(SHALL). 자격 증명 실패 시 이메일 존재 여부를 노출하지 않는 단일 메시지를 반환해야 한다(MUST).

#### Scenario: 정상 로그인
- **WHEN** 올바른 이메일/비밀번호로 `POST /auth/login` 요청하면
- **THEN** 시스템은 `200`과 `{ token, user: { id, email, team_id } }`를 반환하고 토큰의 `exp`는 발급 시점 +24시간이다

#### Scenario: 자격 증명 불일치
- **WHEN** 존재하지 않는 이메일 또는 틀린 비밀번호로 로그인하면
- **THEN** 시스템은 `401 INVALID_CREDENTIALS`와 "이메일 또는 비밀번호가 일치하지 않습니다"를 반환하며, 이메일 존재 여부를 구분하지 않는다

### Requirement: 로그아웃 (stateless)
시스템은 JWT 블랙리스트를 유지하지 않아야 한다(MUST NOT). `POST /auth/logout`은 서버 상태를 변경하지 않고 `200`만 반환해야 한다(SHALL). 토큰 폐기는 클라이언트가 수행한다.

#### Scenario: 로그아웃 호출
- **WHEN** 인증된 사용자가 `POST /auth/logout`을 호출하면
- **THEN** 시스템은 `200 {}`을 반환하고 서버에 어떤 토큰 상태도 저장하지 않는다

### Requirement: 현재 사용자 조회
시스템은 유효한 JWT로 `GET /auth/me` 요청 시 현재 사용자 정보를 반환해야 한다(SHALL).

#### Scenario: 유효한 토큰으로 조회
- **WHEN** 유효한 `Authorization: Bearer <jwt>`로 `GET /auth/me`를 요청하면
- **THEN** 시스템은 `200`과 `{ id, email, team_id }`를 반환한다

#### Scenario: 만료/누락 토큰
- **WHEN** 만료되었거나 없는 토큰으로 `GET /auth/me`를 요청하면
- **THEN** 시스템은 `401 TOKEN_EXPIRED`를 반환한다
