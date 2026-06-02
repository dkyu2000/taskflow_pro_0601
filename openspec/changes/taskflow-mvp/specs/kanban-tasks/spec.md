## ADDED Requirements

### Requirement: 태스크 생성
시스템은 팀 멤버가 해당 팀에 태스크 카드를 생성하도록 허용해야 한다(SHALL). 생성 시 상태는 기본 `TODO`, `creator_id`는 생성자, `assignee_id`는 nullable(기본 생성자)로 설정한다. 제목은 1~100자여야 한다(MUST).

#### Scenario: 정상 생성
- **WHEN** 멤버가 `POST /teams/{id}/tasks { title, assignee_id? }` 요청하면
- **THEN** 시스템은 `201`과 생성된 카드(`id, team_id, title, status:"TODO", creator_id, assignee_id, created_at`)를 반환한다

#### Scenario: 제목 길이 위반
- **WHEN** 제목이 비어 있거나 100자를 초과해 생성을 요청하면
- **THEN** 시스템은 `400 VALIDATION_ERROR`를 반환한다

#### Scenario: 비멤버 생성 차단
- **WHEN** 해당 팀의 멤버가 아닌 사용자가 카드 생성을 요청하면
- **THEN** 시스템은 `403 FORBIDDEN`을 반환한다

### Requirement: 태스크 조회와 필터
시스템은 팀 태스크를 `created_at` 기준 정렬로 조회하고 전체/내것/미할당 필터를 지원해야 한다(SHALL). "내 태스크"는 `assignee_id = current_user_id`로 정의한다(MUST, creator 아님).

#### Scenario: 전체 조회
- **WHEN** 멤버가 `GET /teams/{id}/tasks` 요청하면
- **THEN** 시스템은 `200`과 해당 팀의 태스크 배열을 `created_at` 정렬로 반환한다

#### Scenario: 내 태스크 필터
- **WHEN** 멤버가 `@me` 필터로 조회하면
- **THEN** 시스템은 `assignee_id = current_user_id`인 카드만 반환한다

#### Scenario: 미할당 필터
- **WHEN** 멤버가 미할당 필터로 조회하면
- **THEN** 시스템은 `assignee_id IS NULL`인 카드만 반환한다

#### Scenario: 단일 카드 상세
- **WHEN** 멤버가 `GET /tasks/{id}` 요청하면
- **THEN** 시스템은 `200`과 카드 상세(생성자/담당자/생성시각 포함)를 반환한다

### Requirement: 상태 변경 (드래그)
시스템은 `PATCH /tasks/{id}/status { status }`로 카드 상태를 `TODO`/`DOING`/`DONE` 중 하나로 변경해야 한다(SHALL). 정의되지 않은 상태값은 거부해야 한다(MUST).

#### Scenario: 정상 상태 이동
- **WHEN** 멤버가 `PATCH /tasks/{id}/status { status: "DOING" }` 요청하면
- **THEN** 시스템은 `tasks.status`를 갱신하고 `200`과 갱신된 카드를 반환한다

#### Scenario: 잘못된 상태값
- **WHEN** `TODO`/`DOING`/`DONE`이 아닌 값으로 상태 변경을 요청하면
- **THEN** 시스템은 `400 VALIDATION_ERROR`를 반환한다

### Requirement: 제목·담당자 수정
시스템은 `PUT /tasks/{id} { title?, assignee_id? }`로 제목과 담당자를 수정해야 한다(SHALL). 담당자는 NULL(미할당)로 설정할 수 있다.

#### Scenario: 제목 수정
- **WHEN** 멤버가 `PUT /tasks/{id} { title }` 요청하면
- **THEN** 시스템은 제목을 갱신하고 `200`과 갱신된 카드를 반환한다

#### Scenario: 담당자 미할당 설정
- **WHEN** 멤버가 `PUT /tasks/{id} { assignee_id: null }` 요청하면
- **THEN** 시스템은 `assignee_id`를 NULL로 설정하고 카드를 "미할당"으로 표시 가능하게 한다

### Requirement: 태스크 삭제 권한
시스템은 카드의 `creator_id` 또는 팀 `owner_id`에 해당하는 사용자만 삭제하도록 허용해야 한다(SHALL). 그 외에는 차단해야 한다(MUST NOT allow).

#### Scenario: 생성자 삭제
- **WHEN** 카드 생성자가 `DELETE /tasks/{id}` 요청하면
- **THEN** 시스템은 카드를 삭제하고 `200`을 반환한다

#### Scenario: owner 오버라이드 삭제
- **WHEN** 팀 owner가 타인이 만든 카드에 `DELETE /tasks/{id}` 요청하면
- **THEN** 시스템은 카드를 삭제하고 `200`을 반환한다

#### Scenario: 권한 없는 삭제
- **WHEN** 생성자도 owner도 아닌 멤버가 카드 삭제를 요청하면
- **THEN** 시스템은 `403 FORBIDDEN`을 반환하고 카드를 삭제하지 않는다
