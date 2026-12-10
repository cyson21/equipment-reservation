# ADR 001. 예약 규칙은 공유하고 중복 확정은 DB에서 막는다

상태: 채택 · 현재 구현을 기준으로 정리

## 배경

같은 장비를 웹과 명령줄에서 예약한다. 앞 예약이 끝나는 시각에는 다음 예약을 허용해야 하고, 겹치는 두 요청이 동시에 오면 한 건만 확정해야 한다.

## 결정

두 입력은 같은 코어를 호출한다. 코어가 시간 구간과 결과를 정의하고, 저장소는 한 번의 호출로 예약을 확정하거나 시간 충돌을 반환한다. 실행 앱에서는 PostgreSQL 배제 제약이 같은 장비의 활성 예약이 겹치는 것을 막는다. 인메모리 저장소는 DB 없이 코어를 테스트하는 데 쓴다.

## 대안과 장단점

- 입력마다 예약 로직을 두면 연결은 간단하지만, 규칙이 바뀔 때 웹과 명령줄을 각각 고쳐야 한다. 공통 코어를 두는 대신 인터페이스와 변환 코드는 늘어난다.
- 겹치는 예약을 조회한 뒤 별도로 저장하면 두 요청이 모두 빈 시간대를 볼 수 있다. DB 제약은 저장 시점에도 규칙을 지키지만, PostgreSQL의 `btree_gist` 확장에 의존한다.

## 확인 근거

[저장 계약](../../core/src/main/java/io/github/cyson21/reservation/application/port/out/ReservationStore.java) · [DB 제약](../../app/src/main/resources/db/migration/V1__create_equipment_and_reservations.sql) · [독립 DB 연결의 동시 예약 테스트](../../app/src/test/java/io/github/cyson21/reservation/adapter/out/postgres/JdbcReservationStoreTest.java)

검증 범위는 기본 JDBC 자동 커밋과 독립 연결 간 경합이다.

[README의 설계 설명](../../README.md#설계-선택과-이유)
