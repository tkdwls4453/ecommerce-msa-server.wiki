#### 세부 기획 내용 참조
[주문‐결제 플로우 분석 및 구현 전략](https://github.com/tkdwls4453/ecommerce-msa-server/wiki/%EC%A3%BC%EB%AC%B8%E2%80%90%EA%B2%B0%EC%A0%9C-%ED%94%8C%EB%A1%9C%EC%9A%B0-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EA%B5%AC%ED%98%84-%EC%A0%84%EB%9E%B5)

![image](https://github.com/user-attachments/assets/1ca8dd82-52ae-48eb-b793-cea9ca9cd996)


## 주문 생성 요청 플로우 (HTTP POST)

### 1. Order Service
1. 클라이언트의 주문 생성 요청 수신
2. 주문 데이터를 DB에 저장 (주문 상태: "대기").
3. `OrderCreatedEvent`를 발행하여 Product Service와 Payment Service에 알림.
4. 클라이언트에 주문 접수 완료 응답 반환.

### 2. Product Service
1. `OrderCreatedEvent` 소비
2. 주문된 상품의 재고를 확인하고 감소 처리.
3. 재고 감소 결과를 DB에 반영
3. `InventoryDecreasedEvent`를 발행하여 Order Service에 알림.

### 3. Payment Service
1. `OrderCreatedEvent` 소비
2. 결제 정보를 생성하고 DB에 저장 (결제 상태: "대기").

### 4. Order Service
1. `InventoryDecreasedEvent` 소비
2. 재고 감소 성공 여부를 확인 후, 주문 상태를 "결제 대기"로 변경.
3. 변경된 주문 상태를 DB에 반영.


## 결제 완료 요청 플로우(HTTP POST)

### 1. Payment Service
1. 클라이언트의 결제 완료 요청을 수신.
2. 결제 정보를 수정하고 DB에 반영 (결제 상태: "완료").
3. `PaymentSuccessedEvent`를 발행하여 Order Service에 알림.

### 2. Order Service
1. `PaymentSuccessedEvent`를 소비.
2. 결제 성공 여부를 확인 후, 주문 상태를 "준비 중"으로 변경.
3. 변경된 주문 상태를 DB에 반영.
4. `OrderSuccessedEvent`를 발행하여 Notification Service에 알림.

### 3. Notification Service
1. `OrderSuccessedEvent` 소비
2. 구매자와 판매자에게 알림 로직 실행 (예: 이메일, SMS).

## 이벤트 요약

이벤트 이름 | 발행 서비스 | 소비 서비스 | 설명
-- | -- | -- | --
OrderCreatedEvent | Order Service | Product, Payment | 주문 생성 시 발행, 재고 감소 및 결제 정보 생성 요청
InventoryDecreasedEvent | Product Service | Order Service | 재고 감소 결과 알림
PaymentSuccessedEvent | Payment Service | Order Service | 결제 성공 결과 알림
OrderSuccessedEvent | Order Service | Notification | 주문 성공 결과 알림

## 플로우 요약
### 주문 생성 요청
1. 클라이언트 → Order Service: 주문 생성 요청 (HTTP POST).
2. Order Service → Product & Payment Services: OrderCreatedEvent 발행.
3. Product Service → Order Service: InventoryDecreasedEvent 발행 (재고 감소 성공 여부).
4. Order Service → 클라이언트: 주문 접수 완료 응답.

### 결제 완료 요청
1. 클라이언트 → Payment Service: 결제 완료 요청 (HTTP POST).
2. Payment Service → Order Service: PaymentSuccessedEvent 발행 (결제 성공 여부).
3. Order Service → Notification Service: OrderSuccessedEvent 발행 (주문 성공 알림).
4. Notification Service → 구매자/판매자: 알림 전송.

## 고려 사항
- 실패 시 복구 로직 필요:
  - 예: 재고 부족, 결제 실패 시 롤백 처리 및 사용자 알림 제공.
- 분산 트랜잭션 관리:
  - SAGA 패턴 또는 Outbox 패턴을 활용하여 데이터 일관성을 보장.