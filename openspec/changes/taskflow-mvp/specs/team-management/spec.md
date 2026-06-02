## ADDED Requirements

### Requirement: 팀 생성과 초대코드 발급
시스템은 인증된 사용자가 팀을 생성할 때 생성자를 `owner_id`로 지정하고, `^[A-Z]{4}-[0-9]{4}$` 형식의 고유한 초대코드를 자동 발급하며, 생성자의 `users.team_id`를 새 팀으로 갱신해야 한다(SHALL). 팀 이름은 1~30자여야 한다(MUST).

#### Scenario: 정상 팀 생성
- **WHEN** 인증된 사용자가 유효한 이름으로 `POST /teams { name }` 요청하면
- **THEN** 시스템은 `201`과 `{ id, name, invite_code, owner_id, created_at }`를 반환하고, `users.team_id`를 새 팀 id로 갱신한다

#### Scenario: 초대코드 형식과 유일성
- **WHEN** 팀이 생성될 때
- **THEN** 발급된 `invite_code`는 `^[A-Z]{4}-[0-9]{4}$`를 만족하며 `teams.invite_code`는 전역적으로 유일하다

#### Scenario: 팀 이름 길이 위반
- **WHEN** 이름이 비어 있거나 30자를 초과한 채로 팀 생성을 요청하면
- **THEN** 시스템은 `400 VALIDATION_ERROR`를 반환한다

### Requirement: 초대코드로 팀 합류
시스템은 미가입(`team_id IS NULL`) 사용자가 유효한 초대코드를 제출하면 `users.team_id`를 해당 팀으로 갱신해야 한다(SHALL). 이미 팀에 소속된 사용자는 합류할 수 없다(MUST).

#### Scenario: 정상 합류
- **WHEN** `team_id`가 NULL인 사용자가 존재하는 초대코드로 `POST /teams/join { invite_code }` 요청하면
- **THEN** 시스템은 `users.team_id`를 갱신하고 `200`과 `{ team: { id, name, member_count }, redirect: "/teams/{id}" }`를 반환한다

#### Scenario: 형식 오류
- **WHEN** `^[A-Z]{4}-[0-9]{4}$`를 만족하지 않는 코드로 합류를 요청하면
- **THEN** 시스템은 `400 VALIDATION_ERROR`를 반환한다

#### Scenario: 존재하지 않는 코드
- **WHEN** 형식은 맞지만 존재하지 않는 초대코드로 합류를 요청하면
- **THEN** 시스템은 `404 NOT_FOUND`를 반환한다

#### Scenario: 이미 다른 팀 소속
- **WHEN** `team_id`가 이미 설정된 사용자가 합류를 요청하면
- **THEN** 시스템은 `409`를 반환하고, 기존 팀을 떠난 뒤 재합류하라는 안내를 제공한다

### Requirement: 팀 정보 및 멤버 조회
시스템은 해당 팀의 멤버에게만 팀 정보와 멤버 목록을 제공해야 한다(SHALL). 비멤버 접근은 차단해야 한다(MUST).

#### Scenario: 팀 정보 조회
- **WHEN** 멤버가 `GET /teams/{id}` 요청하면
- **THEN** 시스템은 `200`과 팀 정보(`name`, `member_count`, `owner` 등)를 반환한다

#### Scenario: 멤버 목록 조회
- **WHEN** 멤버가 `GET /teams/{id}/members` 요청하면
- **THEN** 시스템은 `200`과 멤버 배열을 반환하며 `owner_id`에 해당하는 멤버를 owner로 표시한다

#### Scenario: 비멤버 접근
- **WHEN** `team_id`가 `{id}`와 다른(또는 미가입) 사용자가 `GET /teams/{id}` 또는 그 하위 경로에 접근하면
- **THEN** 시스템은 `403 FORBIDDEN`을 반환한다

### Requirement: 팀 떠나기
시스템은 member가 `DELETE /teams/{id}/leave` 요청 시 `users.team_id`를 NULL로 설정하고 이후 재합류를 허용해야 한다(SHALL). owner의 떠나기는 차단해야 한다(MUST NOT allow).

#### Scenario: 멤버 떠나기
- **WHEN** owner가 아닌 멤버가 `DELETE /teams/{id}/leave` 요청하면
- **THEN** 시스템은 `users.team_id`를 NULL로 설정하고 `200`을 반환하며, 사용자는 이후 다른 초대코드로 재합류할 수 있다

#### Scenario: owner 떠나기 차단
- **WHEN** 팀 owner가 `DELETE /teams/{id}/leave` 요청하면
- **THEN** 시스템은 `409 CANNOT_LEAVE_AS_OWNER`를 반환하고 `team_id`를 변경하지 않는다

### Requirement: 미가입 사용자 진입 제어
시스템은 `team_id`가 NULL인 사용자가 칸반/채팅 등 팀 리소스에 접근하면 팀 선택으로 유도해야 한다(SHALL). `GET /teams`(내 팀 목록) 엔드포인트는 제공하지 않는다(MUST NOT).

#### Scenario: 미가입 상태로 팀 경로 접근
- **WHEN** `team_id`가 NULL인 사용자가 `/teams/{id}/*` 경로에 접근하면
- **THEN** 시스템은 `403 FORBIDDEN`을 반환한다(클라이언트는 팀 선택 화면으로 유도)

#### Scenario: 내 팀 목록 API 부재
- **WHEN** 1인 1팀 모델에서 사용자의 소속을 판단할 때
- **THEN** 시스템은 별도 목록 API 없이 `users.team_id`(로그인/`/auth/me` 응답에 포함)로만 소속을 결정한다
