## ADDED Requirements

### Requirement: 메시지 전송
시스템은 팀 멤버가 해당 팀에 텍스트 메시지를 전송하도록 허용해야 한다(SHALL). 메시지 본문은 1~1000자여야 하며, 1000자 초과는 서버에서 거부해야 한다(MUST).

#### Scenario: 정상 전송
- **WHEN** 멤버가 `POST /teams/{id}/messages { content }`로 1~1000자 메시지를 보내면
- **THEN** 시스템은 `messages`에 저장하고 `201`과 `{ id, user_id, user_email, content, created_at }`를 반환한다

#### Scenario: 1000자 초과
- **WHEN** 1000자를 초과한 메시지를 전송하면
- **THEN** 시스템은 `400 TOO_LONG`과 `meta: { limit: 1000, actual }`를 반환하고 저장하지 않는다

#### Scenario: 비멤버 전송 차단
- **WHEN** 해당 팀의 멤버가 아닌 사용자가 메시지를 전송하면
- **THEN** 시스템은 `403 FORBIDDEN`을 반환한다

### Requirement: 메시지 폴링 조회
시스템은 `GET /teams/{id}/messages?since=` 로 메시지를 조회하며, `since`가 없으면 최근 50개, 있으면 `created_at`이 `since` 이후인 메시지만 반환해야 한다(SHALL). 결과는 `(created_at, id)` 정렬로 안정적이어야 한다(MUST).

#### Scenario: 최초 조회
- **WHEN** 멤버가 `since` 없이 `GET /teams/{id}/messages` 요청하면
- **THEN** 시스템은 `200`과 최근 50개 메시지를 시간순으로 반환한다

#### Scenario: 증분 조회
- **WHEN** 멤버가 `?since=<마지막 메시지 시각>`으로 조회하면
- **THEN** 시스템은 그 시각 이후 생성된 메시지만 반환하고, 없으면 빈 배열 `[]`을 반환한다

### Requirement: 메시지 삭제 권한
시스템은 메시지 작성자(`user_id`) 본인만 해당 메시지를 삭제하도록 허용해야 한다(SHALL). 팀 owner라도 타인의 메시지는 삭제할 수 없다(MUST NOT).

#### Scenario: 본인 메시지 삭제
- **WHEN** 작성자가 `DELETE /messages/{id}` 요청하면
- **THEN** 시스템은 메시지를 삭제하고 `200`을 반환한다

#### Scenario: 타인 메시지 삭제 차단
- **WHEN** 작성자가 아닌 사용자(owner 포함)가 `DELETE /messages/{id}` 요청하면
- **THEN** 시스템은 `403 NOT_OWNER`를 반환하고 메시지를 삭제하지 않는다

### Requirement: 메시지 누락 0건 보장
시스템은 전송에 성공(`201`)한 메시지가 이후 모든 조회에서 노출되도록 보장해야 한다(SHALL). DELETE로 제거된 메시지는 누락으로 간주하지 않는다.

#### Scenario: 전송 후 재조회 노출
- **WHEN** 메시지 전송이 `201`로 성공한 직후 `since=`로 증분 조회하면
- **THEN** 해당 메시지는 결과에 반드시 포함된다(경계 시각이 동일해도 `(created_at, id)` 정렬로 누락되지 않는다)
