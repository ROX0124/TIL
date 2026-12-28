# [MSA Day 2] LG CNS AM Inspire Camp 7기 TIL
실습일: 2026.12.24 (목) | 과목: MSA(Microservices Architecture, 백엔드)

## 오늘 학습한 주제-

모놀리식 쇼핑몰에서 주문 서비스를 분리하고, 독립적인 데이터베이스와 서비스 간 HTTP 통신을 구성하여 수평 확장의 원리를 이해한다.

- 실습 A-1: Docker Compose를 이용한 MariaDB 서버 2대 및 모놀리식 애플리케이션 실행
- 모놀리식 주문 부하 테스트 및 상품 조회 성능 측정
- 실습 A-2: 주문 서비스의 독립적인 프로젝트 생성 및 공유 DB 연결
- 실습 A-3: 상품 테이블 컬럼 변경을 통한 공유 DB 의존성 문제 확인
- 실습 A-4: 주문 서비스의 DB 분리, 엔티티 의존성 제거, 기존 주문 데이터 이전
- 실습 B-1: 모놀리식 주문 기능 제거 및 RestClient를 이용한 주문 조회 API 연동
- 실습 B-2: 주문 서비스 인스턴스 2개 실행 및 부하 분산, 성능 비교

> 실습 범위: `day02-start`. 12월 24일 A-1~A-3을 진행하고 12월 28일에 A-4~B-2를 이어서 완료하였다. 선택 실습 B5(페이징 처리)는 수행 범위에서 제외하였다. 실습 자료 README, 직접 수정한 주요 코드, 공유한 터미널 출력 및 API 테스트 결과를 기준으로 정리하였다.

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Docker Compose와 독립적인 실행 환경

Day 1에서는 H2 인메모리 DB를 사용하여 하나의 Spring Boot 애플리케이션에서 회원, 상품, 주문을 실행했다. Day 2에서는 MariaDB와 Spring Boot를 Docker 컨테이너로 실행했다.

Docker 이미지는 애플리케이션 실행에 필요한 파일과 환경을 포함한 실행 템플릿이고, 컨테이너는 그 이미지를 기반으로 실제 실행되는 인스턴스이다. Docker Compose를 사용하면 여러 컨테이너의 이미지, 네트워크, 포트, 볼륨, 실행 순서를 YAML 파일로 한꺼번에 관리할 수 있다.

| 서비스 | 포트(호스트:컨테이너) | CPU 한도 | 메모리 한도 |
|---|---|---:|---:|
| shop-monolith | 8080:8080 | 1 CPU | 768MiB |
| order-service | 8081:8081 | 1 CPU | 768MiB |
| order-service-2 (B-2에서 추가) | 8082:8082 | 1 CPU | 768MiB |
| shop-db | 3306:3306 | 1 CPU | 512MiB |
| order-db | 3307:3306 | 1 CPU | 512MiB |

`depends_on`의 `condition: service_healthy`를 이용하면 DB의 healthcheck 성공 이후 애플리케이션을 시작하도록 구성할 수 있다.

컨테이너 내부에서 `localhost`는 자기 자신을 의미한다. 따라서 애플리케이션 컨테이너가 다른 DB 컨테이너에 접근할 때는 Compose의 서비스 이름과 컨테이너 내부 포트(3306)를 사용한다. 호스트에서 두 번째 DB에 접속할 때 사용하는 3307과는 구분해야 한다.

### 2. H2에서 MariaDB로 전환하기

`build.gradle`에서 H2 JDBC 드라이버를 제거하고 MariaDB JDBC 드라이버를 추가하였다.

```groovy
runtimeOnly 'org.mariadb.jdbc:mariadb-java-client'
```

모놀리식의 접속 URL을 `jdbc:mariadb://shop-db:3306/shopdb`로 수정하고, Hibernate의 `ddl-auto`를 `create`에서 `update`로 변경하였다.

- `create`: 시작 시 기존 매핑 테이블을 다시 생성할 수 있어 실습 중 데이터가 사라질 수 있다.
- `update`: 기존 데이터를 유지하면서 필요한 스키마 변경을 시도한다.
- `none`: Hibernate의 자동 스키마 생성·갱신을 수행하지 않는다.
- Docker named volume: DB 컨테이너가 중지되거나 다시 생성되어도 볼륨에 저장된 데이터를 유지한다. 단, 해당 볼륨까지 삭제하는 경우 데이터도 삭제될 수 있다.

MariaDB는 H2 인메모리 DB와 달리 이전 데이터가 남을 수 있어 초기 데이터가 이미 존재하면 생성 작업을 생략하도록 수정하였다.

```java
@Override
public void run(String... args) {
    if (memberRepository.count() > 0) {
        return;
    }
    // 제공된 회원 1명과 상품 5개 생성 코드
}
```

이 조건은 교육용 초기화 규칙이다. 실제 프로젝트에서는 회원과 상품 데이터의 존재 여부, 초기화 실패 가능성 등을 별도로 고려해야 한다.

### 3. 모놀리식에서 주문 서비스를 분리하는 과정

#### 3-1. 애플리케이션만 분리한 상태 (A-2)

Gradle Wrapper, build.gradle, settings.gradle, Dockerfile을 복사하고 OrderServiceApplication 시작 클래스를 생성하여 독립 실행 프로젝트를 만들었다.

주문 관련 6개 클래스와 공통 예외 처리 클래스 4개를 복사했지만 처음에는 15개의 컴파일 오류가 발생했다. 기존 주문 엔티티가 Member 및 Product 엔티티를 참조하고, OrderService가 MemberRepository 및 ProductRepository를 사용하기 때문이다.

컴파일 오류를 해결하기 위해 회원·상품 엔티티와 Repository만 임시로 복사하였다. 회원·상품 Controller, Service, DTO는 복사하지 않았다.

```text
Client
  ├─ shop-monolith :8080 ─┐
  └─ order-service :8081 ─┴─ shop-db (members, products, orders)
                              order-db (아직 비어 있음)
```

이 단계에서 주문 서비스가 8081로 실행되고 주문 생성 시 모놀리식에서 조회한 재고가 감소하는 것을 확인하였다.

**애플리케이션을 분리했다고 해서 데이터 소유권까지 독립적인 것은 아니다.** 두 서비스가 동일한 테이블의 구조와 데이터에 의존하는 상태가 남아 있었다.

#### 3-2. 공유 DB의 문제를 재현하기 (A-3)

모놀리식의 Product.java에서 Java 필드명은 유지하고 DB의 컬럼 이름만 변경하였다.

```java
@Column(name = "unit_price", nullable = false)
private int price;
```

`scripts/rename-price.sql`을 shop-db에 실행하여 products 테이블의 `price`를 `unit_price`로 변경하였다. 모놀리식만 다시 빌드하여 상품 조회 시 200 OK를 확인하였다.

반면 주문 서비스의 Product 엔티티는 아직 `price` 컬럼을 사용하고 있어 주문 생성 요청 시 `Unknown column ... price ...` 오류가 발생하였다.

```text
shop-monolith → products.unit_price → 정상
order-service → products.price      → 컬럼 없음 오류
```

서비스가 독립적으로 실행·배포되더라도 동일한 DB 스키마를 공유하면 한쪽의 변경이 다른 서비스의 장애로 이어질 수 있다. 따라서 서비스와 데이터베이스의 책임 및 소유권을 분리하는 것이 중요하다는 점을 직접 확인했다.

### 4. 주문 데이터베이스 분리 (A-4)

주문 서비스의 접속 주소를 `jdbc:mariadb://order-db:3306/orderdb`로 변경하고, Compose의 `depends_on`을 `order-db`로 변경했다. `ddl-auto: update`를 적용하여 신규 orders 테이블을 생성하였다.

#### 4-1. 직접 엔티티 참조에서 ID 참조로 변경

기존 Order는 JPA의 @ManyToOne으로 Member와 Product를 직접 참조했다. 다른 서비스를 분리한 이후에는 원래 DB의 테이블에 직접 접근하지 않고 주문에 필요한 회원 ID, 상품 ID만 저장하도록 변경하였다.

| 항목 | 분리 전 | 분리 후 |
|---|---|---|
| 회원 정보 | Member 엔티티 연관관계 | Long memberId |
| 상품 정보 | Product 엔티티 연관관계 | Long productId |
| 주문 수량 | quantity | 유지 |
| 주문 총액 | totalPrice | 실습 과정에서 제거 |
| 주문 시간 | createdAt | 유지 |
| 회원 및 상품 조회 | Repository로 직접 조회 | 주문 서비스에서는 제거 |

```java
@Column(name = "member_id", nullable = false)
private Long memberId;

@Column(name = "product_id", nullable = false)
private Long productId;
```

OrderResponse도 엔티티의 ID를 직접 읽도록 변경하고 상품명과 주문 총액을 제거했다. 복사해 온 member, product 패키지와 OrderService 내 관련 Repository 의존성을 제거하였다.

기존 `findByMemberId(Long memberId)`는 분리 전에는 member.id에 대한 경로를 참조했지만, 분리 후에는 Order의 memberId 필드를 직접 조회한다. 메서드 이름과 반환 타입을 유지할 수 있었다.

#### 4-2. 주문 데이터 마이그레이션

새 DB에 주문을 생성하기 전에 기존 주문 데이터를 이전하였다. ID를 보존하며 이전하는 경우 새로운 주문을 먼저 생성하면 기본 키가 충돌할 수 있기 때문이다.

| DB | 이전 전 | 이전 후 | 신규 주문 테스트 후 |
|---|---:|---:|---:|
| shop-db.orders | 1,275건 | 1,275건 | 기존 테이블 유지 단계 |
| order-db.orders | 0건 | 1,275건 | 1,276건 확인 |

제공된 `migrate-orders.ps1` 실행 결과 주문 1,275건이 이전됐으며 두 DB의 주문 건수가 일치했다. 이후 신규 주문 요청은 201 Created로 처리되었고 상품 재고는 감소하지 않았다.

> 건수 일치는 이전 성공의 기본 확인 방법이지만 모든 필드 값과 데이터 무결성을 보장하지는 않는다. 이번 신규 스키마에는 주문 총액이 없으므로 해당 값은 이전 대상에서 제외되었다. 운영 환경에서는 백업과 필드 단위 검증, 마이그레이션 중 쓰기 제어 등을 추가로 고려해야 한다.

#### 4-3. 기술적 부채(Technical Debt) 기록

독립적인 주문 서비스를 만들기 위해 제거한 기능은 해결해야 할 기술적 부채로 `docs/debts.md`에 기록했다.

| 걷어 낸 기능 | 현재 발생할 수 있는 문제 | 향후 해결 방향 |
|---|---|---|
| 회원 존재 검증 | 없는 회원으로 주문 가능 | 회원 서비스 API를 통한 검증 |
| 상품 존재 검증 | 없는 상품으로 주문 가능 | 상품 서비스 API를 통한 검증 |
| 재고 확인 및 차감 | 재고 초과 주문 및 재고 미반영 | 재고 확보·차감 API와 실패 시 처리 |
| 주문 총액 계산 | 주문 금액 저장·조회 불가 | 주문 시점 가격을 조회하고 금액 보존 |
| 상품명 응답 | 주문 목록에서 상품명 확인 불가 | 상품 정보 조회 또는 필요한 시점의 정보 저장 |

DB를 분리한 이후에는 기존의 단일 DB 트랜잭션으로 재고 차감과 주문 저장의 원자성을 함께 보장할 수 없다. 서비스 간 통신 실패, 보상 처리, 재시도에 따른 중복 요청 등을 고려해야 한다.

### 5. RestClient를 이용한 서비스 간 HTTP 통신 (B-1)

기존 모놀리식의 order 패키지를 제거하고 `shop-db`의 orders 테이블도 삭제하였다.

| 시점 | shop-db (shopdb) | order-db (orderdb) |
|---|---|---|
| A-1 완료 | members, orders, products | 없음 |
| A-2 완료 | members, orders, products | 없음 |
| A-4 완료 | members, orders, products | orders |
| B-1 완료 | members, products | orders |

그러나 모놀리식의 회원 기능에서는 여전히 회원의 주문 내역이 필요하다. DB를 직접 조회하지 않고 주문 서비스의 HTTP API를 호출하는 방식을 구현했다.

```text
Client
  │ GET /members/1/orders
  ▼
MemberController
  ▼
MemberService
  ▼
OrderClient (RestClient)
  │ GET http://order-service:8081/orders?memberId=1
  ▼
OrderController → OrderService → OrderRepository
  ▼
order-db
  │ JSON 배열 반환
  └─ OrderSummary 목록으로 변환 → Client
```

RestClient는 Spring에서 동기 방식으로 HTTP API를 호출할 수 있게 하는 클라이언트이다. 기존에는 한 프로세스에서 메서드를 호출했지만 이제는 네트워크를 통해 별도 서비스에 요청한다.

`OrderSummary`는 주문 서비스가 반환하는 JSON을 모놀리식에서 받기 위한 record DTO이다. 클래스 이름이 같을 필요는 없지만 수신할 JSON 속성과 DTO의 필드명·타입이 맞아야 한다.

### 6. 수평 확장 (Horizontal Scaling)과 부하 분산 (B-2)

수평 확장이란 하나의 인스턴스 자원을 늘리는 대신 동일한 서비스를 여러 인스턴스로 복제하여 처리량을 높이는 방식이다.

- 수직 확장(Scale-up): 한 서버의 CPU나 메모리 등 자원을 증가시킨다.
- 수평 확장(Scale-out): 동일한 애플리케이션 인스턴스 수를 증가시킨다.

동일한 order-service 소스와 Dockerfile을 사용하면서 Compose에 `order-service-2`를 추가하고 환경 변수 `SERVER_PORT: 8082`로 서버 포트를 변경했다.

두 인스턴스는 동일한 order-db에 연결되기 때문에 각각의 주문 조회 API에서 데이터를 확인할 수 있다.

```mermaid
flowchart TD
    C[Client] -->|상품/회원 요청| M[shop-monolith :8080]
    C -->|주문 요청| O1[order-service :8081]
    C -->|주문 요청| O2[order-service-2 :8082]
    M -->|RestClient로 회원별 주문 조회| O1
    M --> SDB[(shop-db: members, products)]
    O1 --> ODB[(order-db: orders)]
    O2 --> ODB
```

이번 실습에서는 부하 스크립트가 8081 및 8082 포트에 직접 요청을 분산했다. 별도의 로드 밸런서나 API Gateway를 구현한 것은 아니다. 모놀리식 OrderClient의 URL도 첫 번째 주문 서비스에 연결된 상태이다.

따라서 인스턴스 2개 실행은 확장 구조를 보여 주지만, 운영 수준의 자동 장애 전환이나 고가용성까지 검증한 것은 아니다.

### 7. 분리 전후 부하 테스트 결과

두 실험 모두 주문 6,000건을 30개 작업으로 요청하도록 구성된 스크립트를 사용했으며, 상품 조회는 20회씩 측정하였다.

#### 7-1. 실제 측정 결과

| 측정 항목 | 분리 전 (모놀리식) | 분리 후 (주문 서비스 2개) | 변화 |
|---|---:|---:|---:|
| 상품 조회 평균 응답 시간 | 20.4ms | 29.9ms | 약 46.6% 증가 |
| 상품 조회 최대 응답 시간 | 213.4ms | 217.1ms | 약 1.7% 증가 |
| 모놀리식 CPU 사용률 | 41.60% | 0.15% | 약 99.64% 감소 |
| 모놀리식 메모리 사용량 | 310.8MiB | 246.3MiB | 약 20.75% 감소 |
| 모놀리식 메모리 한도 | 768MiB | 768MiB | 동일 |
| shop-db CPU 사용률 | 3.45% | 16.81% | 증가 |
| order-db CPU 사용률 | 0.02% | 17.00% | 증가 |

#### 7-2. 분리 후 인스턴스별 자원 사용량

| 컨테이너 | CPU 사용률 | 메모리 |
|---|---:|---:|
| order-service (8081) | 13.69% | 230.9MiB |
| order-service-2 (8082) | 15.47% | 226.1MiB |
| shop-monolith | 0.15% | 246.3MiB |
| shop-db | 16.81% | 106.7MiB |
| order-db | 17.00% | 133.8MiB |

상품 조회 평균 응답 시간은 오히려 9.5ms 증가하였으며 최대 응답 시간은 비슷했다. 반면 두 주문 서비스의 CPU 사용량이 관측되었고 모놀리식 CPU 사용률이 크게 감소했다. 주문 처리의 자원 사용이 주문 서비스 쪽으로 옮겨진 모습과 일치한다.

**측정의 한계:** docker stats는 한 시점의 스냅샷이며 상품 조회 측정과 정확히 동일한 구간에 동기화된 수치는 아니다. 전체 주문 요청의 최종 성공·실패 건수, 처리량 및 인스턴스별 정확한 분배 건수는 별도로 기록하지 않았다. 또한 DB 서버와 인스턴스 수가 바뀌었고 회원·상품 검증 및 재고 차감이 제거되어 동일한 업무량의 비교라고 볼 수 없다. 전체 자원 한도와 메모리 사용량도 인스턴스 추가에 따라 증가할 수 있으므로, 이번 결과만으로 MSA가 전체 시스템 성능을 개선했다고 단정할 수 없다.

## 오늘 직접 작성한 코드

> 실습 대화에 등장한 핵심 코드를 발췌하였다. 전체 파일의 최종 상태를 다시 읽어 검증한 것은 아니며, 읽기 쉽게 일부 줄바꿈을 정리했다.

### 1. Dockerfile과 빌드 절차

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/*-SNAPSHOT.jar app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Dockerfile은 주문 서비스용 파일을 기준으로 하였다. 모놀리식에서는 EXPOSE가 8080이다. EXPOSE는 이미지의 포트 사용 정보를 나타내며 실제 서버 포트는 application.yml 또는 환경 변수에서 설정한다.

Dockerfile이 이미 만들어진 JAR를 복사하는 방식이므로 소스 코드 변경 후에는 항상 bootJar를 실행하고 이미지 및 컨테이너를 다시 빌드해야 변경 사항이 반영된다.

### 2. Order.java — 주문 엔티티 분리

```java
@Entity
@Table(name = "orders")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "member_id", nullable = false)
    private Long memberId;

    @Column(name = "product_id", nullable = false)
    private Long productId;

    @Column(nullable = false)
    private int quantity;

    @Column(nullable = false)
    private LocalDateTime createdAt;

    public static Order of(Long memberId, Long productId, int quantity) {
        Order order = new Order();
        order.memberId = memberId;
        order.productId = productId;
        order.quantity = quantity;
        order.createdAt = LocalDateTime.now();
        return order;
    }
}
```

### 3. OrderResponse.java — 응답 DTO 변환

```java
public record OrderResponse(
        Long id,
        Long memberId,
        Long productId,
        int quantity,
        LocalDateTime createdAt) {

    public static OrderResponse from(Order order) {
        return new OrderResponse(
                order.getId(),
                order.getMemberId(),
                order.getProductId(),
                order.getQuantity(),
                order.getCreatedAt());
    }
}
```

### 4. OrderService.java — 주문 서비스의 의존성 제거

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;

    @Transactional
    public OrderResponse create(OrderRequest req) {
        simulateProcessingTime();
        Order order = orderRepository.save(
                Order.of(req.memberId(), req.productId(), req.quantity()));
        return OrderResponse.from(order);
    }

    @Transactional(readOnly = true)
    public List<OrderResponse> listByMember(Long memberId) {
        return orderRepository.findByMemberId(memberId)
                .stream()
                .map(OrderResponse::from)
                .toList();
    }

    private void simulateProcessingTime() {
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

기존 주문 처리의 200ms 대기는 동일하게 유지하였다.

### 5. RestClient 의존성 및 주문 서비스 주소 설정

`shop-monolith/build.gradle`

```groovy
implementation 'org.springframework.boot:spring-boot-starter-restclient'
```

`shop-monolith/src/main/resources/application.yml`

```yaml
shop:
  order-service:
    url: http://order-service:8081
```

### 6. OrderSummary.java 및 OrderClient.java

```java
public record OrderSummary(
        Long id,
        Long memberId,
        Long productId,
        int quantity,
        LocalDateTime createdAt) {
}
```

```java
@Component
public class OrderClient {
    private final RestClient restClient;

    public OrderClient(
            RestClient.Builder builder,
            @Value("${shop.order-service.url}") String baseUrl) {
        this.restClient = builder.baseUrl(baseUrl).build();
    }

    public List<OrderSummary> findByMemberId(Long memberId) {
        return restClient.get()
                .uri("/orders?memberId={memberId}", memberId)
                .retrieve()
                .body(new ParameterizedTypeReference<List<OrderSummary>>() {});
    }
}
```

ParameterizedTypeReference는 JSON 배열을 List<OrderSummary>와 같은 제네릭 타입으로 변환할 때 타입 정보를 전달한다.

### 7. MemberService와 MemberController 연동

```java
// MemberService.java
private final OrderClient orderClient;

public List<OrderSummary> orders(Long id) {
    return orderClient.findByMemberId(id);
}
```

```java
// MemberController.java (@RequestMapping("/members") 내부)
@GetMapping("/{id}/orders")
public List<OrderSummary> orders(@PathVariable Long id) {
    return memberService.orders(id);
}
```

### 8. 인스턴스 구분 로그 및 Compose 설정

```java
@Slf4j
@RestController
@RequestMapping("/orders")
@RequiredArgsConstructor
public class OrderController {
    private final OrderService orderService;
    private final Environment environment;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse create(@Valid @RequestBody OrderRequest req) {
        log.info("주문 생성 port={}",
                environment.getProperty("local.server.port"));
        return orderService.create(req);
    }

    @GetMapping
    public List<OrderResponse> listByMember(@RequestParam Long memberId) {
        log.info("주문 조회 port={}",
                environment.getProperty("local.server.port"));
        return orderService.listByMember(memberId);
    }
}
```

```yaml
  order-service:
    build: ../order-service
    ports: ["8081:8081"]
    depends_on:
      order-db: { condition: service_healthy }
    cpus: 1.0
    mem_limit: 768m

  order-service-2:
    build: ../order-service
    ports: ["8082:8082"]
    environment:
      SERVER_PORT: 8082
    depends_on:
      order-db: { condition: service_healthy }
    cpus: 1.0
    mem_limit: 768m
```

### 9. 주요 명령어 정리

환경: Windows 11, VS Code, PowerShell, Eclipse Temurin JDK 21.0.13.1, Spring Boot 4.1.3, Docker 29.10.1, Docker Compose v5.8.1, MariaDB 11.8.

```powershell
# day02-start 최상위에서 모놀리식 빌드
cd shop-monolith
.\gradlew.bat bootJar
cd ..

# 컨테이너 실행 및 상태 확인
docker compose -f infra/compose.yaml up -d --build
docker compose -f infra/compose.yaml ps
docker compose -f infra/compose.yaml config --quiet

# 주문 서비스 빌드 및 이중화 실행
cd order-service
.\gradlew.bat bootJar
cd ..
docker compose -f infra/compose.yaml up -d --build order-service order-service-2

# 컨테이너 재시작 (기존 컨테이너 보존)
docker compose -f infra/compose.yaml start

# 로그와 자원 사용량 확인
docker compose -f infra/compose.yaml logs -f order-service order-service-2
docker stats --no-stream
```

```powershell
# 교육 제공 스크립트 (파일 내용과 출처를 확인한 뒤 실행)
.\scripts\run-sql.ps1 shop-db scripts\rename-price.sql
.\scripts\migrate-orders.ps1
.\scripts\run-sql.ps1 shop-db scripts\drop-orders.sql

# 분리 전 부하 테스트
.\scripts\load-orders.ps1
.\scripts\measure-products.ps1

# 분리 후 부하 테스트
.\scripts\load-orders.ps1 -Urls http://localhost:8081/orders,http://localhost:8082/orders
.\scripts\measure-products.ps1
```

부하 및 조회 측정은 서로 다른 터미널에서 실행하며, 부하 시작 약 15초 후 조회를 측정하도록 안내받았다.

### 10. API 및 DB 테스트 결과

| 테스트 | 요청/확인 | 실제 확인 내용 |
|---|---|---|
| A-1 상품 목록 | GET :8080/products | 초기 상품 5개 조회 |
| A-1 테이블 | SHOW TABLES | shop-db 3개 테이블, order-db 비어 있음 |
| A-2 주문 생성 | POST :8081/orders | 201 Created 및 기존 상품 재고 2개 감소 |
| A-2 주문 조회 | GET :8081/orders?memberId=1 | 주문 목록 정상 조회 |
| A-3 상품 조회 | GET :8080/products/1 | 컬럼 변경 후 200 OK |
| A-3 주문 생성 | POST :8081/orders | Unknown column 오류 확인 |
| A-4 주문 이전 | SELECT COUNT(*) FROM orders | 신규 DB 0 → 1,275건 |
| A-4 신규 주문 | POST :8081/orders | 201 Created, 재고 유지, 신규 주문 DB 1,276건 확인 |
| B-1 기존 주문 테이블 제거 | SHOW TABLES | shop-db: members, products / order-db: orders |
| B-1 주문 조회 | GET :8081/orders?memberId=1 / GET :8080/members/1/orders | 동일한 주문 목록 확인 |
| B-2 주문 이중화 | GET :8081/orders?memberId=1 / GET :8082/orders?memberId=1 | 두 요청 모두 200 OK |
| B-2 성능 측정 | 상품 조회 20회, docker stats | 평균 29.9ms, 최대 217.1ms, 두 주문 인스턴스 CPU 사용 관찰 |

인스턴스별 포트 로그를 기록하는 코드는 추가했으나 실제 로그에서 두 포트의 요청 건수를 따로 집계하거나 보존하지는 않았다.

## 어려웠던 점 & 해결 과정

| 문제 | 시도 및 해결 | 교훈 |
|---|---|---|
| 3307번 포트 충돌로 컨테이너 시작 실패 | `docker ps`, `netstat -ano`로 WorkHelper의 MariaDB가 3307을 점유한 사실 확인. 해당 컨테이너만 중지하고 MSA Compose 재실행 | 코드 수정 전에 포트 점유 여부를 점검하고, 다른 프로젝트의 DB는 삭제하지 않기 |
| PowerShell 스크립트 실행 정책 차단 | 제공받은 실습 파일에 대해 `Unblock-File -LiteralPath` 적용 후 다시 실행 | 전체 실행 정책을 완화하기보다 출처와 내용이 확인된 파일만 처리하기 |
| 주문 프로젝트 폴더 구조 오류 | OrderServiceApplication이 shop-monolith에 생성되고 Order 클래스가 shop 바로 아래에 놓임. 잘못된 프로젝트를 임시 백업한 뒤 경로를 확인하며 재생성 | Java 패키지 경로와 실제 프로젝트 폴더를 구분하고 `tree /F`로 확인하기 |
| A-2 컴파일 오류 15개 | 주문 코드의 회원·상품 의존성 확인, 필요한 엔티티와 Repository 4개만 임시 복사 | 단순 코드 복사만으로 서비스 독립성이 보장되지 않음 |
| A-3 Unknown column 오류 | 의도적으로 컬럼명을 변경하고 기존 주문 서비스에서 오류 재현 | 공유 DB 스키마 변경이 다른 서비스에 미치는 영향 이해 |
| Order.of() 빨간 줄 | 실제 Order.java에 Member/Product를 받는 이전 메서드가 남아 있음을 확인, Long ID를 받는 코드로 교체 | 호출부와 메서드 매개변수 타입을 함께 변경하기 |
| A-4 컴파일 오류 7개 | 저장된 OrderService.java에 남아 있던 Member/Product import와 Repository 필드 제거, 다시 빌드 | 수정한 파일의 경로와 저장 여부를 Get-Content 또는 컴파일 로그로 확인하기 |
| PowerShell에 DROP TABLE 직접 입력 | SQL은 PowerShell 명령이 아님을 확인하고 제공된 run-sql.ps1로 DB에 실행 | SQL 실행 환경과 셸 명령어 구분하기 |
| YAML에 build 키 중복 | order-service-2의 들여쓰기 오류를 수정하고 `docker compose ... config --quiet` 재검증 | YAML에서 동일한 수준의 서비스 이름을 맞추고 실행 전에 문법 검증하기 |

## 내일 계획 & 아직 모르는 것

- 서비스 사이에 API를 호출할 때 회원 및 상품 검증과 재고 차감을 어떻게 복원하는지 학습하기.
- 주문 생성·재고 차감이 다른 트랜잭션에서 실행되는 경우 실패 복구와 데이터 일관성 관리 방법을 알아보기.
- API Gateway가 라우팅 및 서비스 접근을 어떻게 관리하는지 학습하기.
- RestClient의 오류 처리, 제한 시간, 재시도 및 주문의 중복 처리 방지 방법 복습하기.
- 다음 부하 테스트에서는 요청 성공률, 처리량, 측정 시간, 여러 차례 반복 결과를 함께 기록하기.
- 선택 실습 B5의 페이징 처리(Pageable, PageRequest, Sort) 복습은 별도로 진행하기.

### 오늘의 한 줄 정리

모놀리식에서 주문 기능을 분리하며 서비스의 독립성은 실행 단위뿐만 아니라 데이터 소유권과 통신 방식까지 분리해야 확보할 수 있으며, 수평 확장으로 특정 업무의 부하를 분산할 수 있다는 점을 배웠다.

### 참고 자료

- 교육 제공 프로젝트 `day02-start`: README.md, infra/compose.yaml, Dockerfile, application.yml, scripts/, requests.http, docs/debts.md 및 실습 소스
- 2026년 12월 24일 및 28일 실습 중 직접 기록한 터미널 출력, DB 확인 결과, API 테스트 응답
