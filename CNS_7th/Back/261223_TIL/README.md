# [MSA Day 1] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.23 (수) | 과목: MSA(Microservices Architecture, 백엔드)

## 오늘 학습한 주제-
MSA / 모놀리식 아키텍처의 주문 기능 구현 및 부하 테스트를 통한 독립적 배포·확장의 필요성 이해

- 실습 A-1: 모놀리식 쇼핑몰 실행 및 개발 환경 확인
- 실습 A-2: 주문 엔티티, Repository, Service, Controller, 응답 DTO 구현 및 API 테스트
- 실습 A-3: 상품 원산지 추가, 주문 부하에 따른 상품 조회 지연 측정, 인스턴스 추가 실행
- 실습 B: 쇼핑몰의 마이크로서비스 분리 설계 및 Day 1 질문지 복습

> 실습 범위: `day01-start` 폴더. 기존 README와 직접 작성한 완성 소스, 실습 중 공유한 실행 로그 및 API 응답을 기준으로 작성했다. 교육 전체의 누적 일차가 아닌 MSA 과정의 Day 1이다.

## 오늘 배운 것 — 나만의 언어로 설명

### 1. 모놀리식 아키텍처와 MSA

모놀리식 아키텍처는 쉽게 말하면 회원, 상품, 주문처럼 서로 다른 기능을 하나의 애플리케이션으로 묶어 실행하고 배포하는 방식이다.

오늘 실습에서는 기능별 패키지가 분리되어 있었지만 하나의 Spring Boot 애플리케이션과 H2 데이터베이스에서 동작했다.

```text
Client
   │
   ▼
ShopApplication (Spring Boot, port 8080)
   ├─ member : 회원 관리
   ├─ product : 상품 조회·등록·재고 관리
   └─ order : 주문 생성·조회
   │
   ▼
H2 DB (members, products, orders)
```

| 기능 | 패키지 | 테이블 | 주요 클래스 |
|---|---|---|---|
| 회원 | com.example.shop.member | members | Member, MemberRepository, MemberService, MemberController |
| 상품 | com.example.shop.product | products | Product, ProductRepository, ProductService, ProductController |
| 주문 | com.example.shop.order | orders | Order, OrderRepository, OrderService, OrderController |

각 기능에는 요청 및 응답 DTO도 존재한다. 패키지를 나눈 것과 실행·배포 단위를 분리한 것은 서로 다른 개념이다.

MSA는 쉽게 말하면 업무 책임을 기준으로 서비스를 나누고, 각 서비스를 독립적으로 개발·배포·확장할 수 있도록 구성하는 아키텍처이다.

| 구분 | 모놀리식 | MSA |
|---|---|---|
| 실행 및 배포 | 하나의 애플리케이션 단위 | 서비스별 독립 실행 및 배포 가능 |
| 확장 | 전체 애플리케이션 복제 | 필요한 서비스 중심으로 확장 가능 |
| 기능 간 통신 | 같은 프로세스 내 메서드 호출 | HTTP API, 메시징 등 네트워크 통신 |
| 데이터 관리 | 공통 DB와 로컬 트랜잭션 사용 가능 | 서비스별 데이터 소유권, 분산 트랜잭션 문제 고려 |
| 장애 영향 | 공유 자원 때문에 다른 기능에 영향 가능 | 적절한 장애 격리 설계로 영향 범위를 줄일 수 있음 |
| 복잡성 | 초기 개발·운영이 상대적으로 단순 | 통신 실패, 관측성, 데이터 일관성 등 추가 고려 |

모든 프로젝트에 MSA가 유리한 것은 아니다. 서비스의 규모, 사용량, 변경 빈도, 팀의 개발·운영 능력까지 고려해야 한다.

### 2. 주문 기능 구현과 JPA 연관관계

주문은 반드시 주문한 회원과 상품을 참조해야 한다. 회원 한 명이 여러 주문을 할 수 있고 상품 하나도 여러 주문에서 참조될 수 있으므로 Order를 기준으로 모두 다대일(N:1) 관계이다.

- `@ManyToOne(fetch = FetchType.LAZY)`: 회원이나 상품 엔티티가 필요한 시점에 로딩되도록 설정한다.
- `@JoinColumn`: orders 테이블의 외래 키 컬럼 이름을 지정한다.
- `@Column(nullable = false)`: 해당 컬럼에 NULL이 저장되지 않도록 매핑한다.
- `@NoArgsConstructor(access = AccessLevel.PROTECTED)`: JPA가 사용할 기본 생성자를 제공하고 외부의 무분별한 객체 생성을 줄인다.
- `@Getter`: Lombok을 이용해 Getter를 생성한다.

```text
members (1) ─── (N) orders (N) ─── (1) products
                      member_id
                      product_id
```

주문 총액은 상품 가격에 수량을 곱해 주문 생성 시점의 값으로 저장한다. 상품 가격이 이후 바뀌더라도 기존 주문 총액을 유지할 수 있기 때문이다.

### 3. 주문 요청의 처리 흐름

```text
POST /orders
    ↓
OrderController.create()
    ├─ @RequestBody : JSON → OrderRequest
    └─ @Valid : 요청 값 검증
    ↓
OrderService.create() (@Transactional)
    ├─ MemberRepository.findById() : 회원 확인
    ├─ ProductRepository.findById() : 상품 확인
    ├─ simulateProcessingTime() : 200ms 대기
    ├─ Product.decreaseStock() : 재고 차감
    ├─ Order.of() : 주문 생성 및 총액 계산
    ├─ OrderRepository.save() : 주문 저장
    └─ OrderResponse.from() : 응답 DTO 변환
    ↓
트랜잭션 커밋 → HTTP 201 Created
```

Controller는 HTTP 요청과 응답을 처리하고, Service는 비즈니스 로직을 수행하며, Repository는 데이터베이스에 접근한다. 계층별 역할을 구분하는 것이 중요하다.

정적 팩토리 메서드인 `Order.of()`는 주문 객체 생성 규칙을 한 곳에서 관리한다. `OrderResponse.from()`은 엔티티를 필요한 데이터만 담은 응답 DTO로 변환한다. 두 메서드의 이름은 Java 예약어가 아니라 개발 관례이다.

### 4. 의존성 주입, 쿼리 메서드와 트랜잭션

#### 4-1. 생성자 기반 의존성 주입

`@RequiredArgsConstructor`는 final 필드를 매개변수로 받는 생성자를 Lombok이 생성하도록 한다. 생성자가 하나라면 Spring은 별도의 @Autowired 없이 생성자를 통해 의존 객체를 주입할 수 있다. 동일한 생성자를 수동으로 추가하면 중복 선언 오류가 발생한다.

#### 4-2. Spring Data JPA 쿼리 메서드

`findByMemberId(Long memberId)`는 Spring Data JPA가 메서드 이름을 분석하여 Order의 member.id를 기준으로 주문 목록을 조회하도록 만든다.

`.stream().map(OrderResponse::from).toList()`는 조회한 Order 엔티티 목록의 각 요소를 OrderResponse로 변환한다.

#### 4-3. 트랜잭션과 변경 감지(Dirty Checking)

트랜잭션은 쉽게 말하면 여러 DB 작업을 하나의 작업 단위로 묶는 것이다.

이번 실습에서는 재고 차감과 주문 저장이 한 트랜잭션에 포함된다. 도중에 롤백 대상 예외가 발생하면 변경 사항이 함께 롤백될 수 있다.

`Product.decreaseStock()`으로 조회한 상품 엔티티의 재고를 변경하면 JPA가 변경 사항을 감지하여 커밋 과정에 DB에 반영한다. 별도의 `productRepository.save(product)` 호출 없이도 재고가 감소하는 것을 API 조회 결과로 확인했다.

조회 메서드에는 `@Transactional(readOnly = true)`를 적용하였다. 또한 설정에서 `open-in-view: false`이므로 지연 로딩이 필요한 엔티티 접근 및 DTO 변환을 서비스 트랜잭션 안에서 진행하는 것이 중요하다.

#### 4-4. 요청 검증과 예외 처리

OrderRequest에는 `@NotNull`로 회원·상품 ID를, `@Min(1)`로 주문 수량을 검증하는 조건이 이미 제공되어 있었다. Controller에서 `@Valid`를 사용해 검증한다.

`GlobalExceptionHandler`는 NotFoundException을 404, BusinessException을 409, 요청 값 검증 실패를 400으로 매핑한다.

### 5. 상품 원산지(origin) 추가와 배포 단위

상품에 원산지 필드 하나를 추가하는 실습에서 다음 5개 파일을 변경하였다.

| 파일 | 변경 내용 |
|---|---|
| Product.java | origin 필드 및 of() 매개변수 추가 |
| ProductRequest.java | 원산지 입력 및 @NotBlank 검증 추가 |
| ProductResponse.java | 원산지를 응답 DTO에 포함 |
| ProductService.java | req.origin()을 엔티티 생성 메서드에 전달 |
| DataInitializer.java | 초기 상품 5개에 실습용 원산지 지정 |

필드 하나를 변경해도 관련된 영역의 데이터 전달 구조를 함께 변경해야 했다. 이 문제 자체는 MSA에서도 발생할 수 있지만, 모놀리식에서는 상품 기능만 바꾸어도 전체 애플리케이션을 다시 실행하는 배포 단위의 결합을 확인할 수 있었다.

### 6. 주문 부하 테스트와 공유 자원

#### 6-1. 실습 환경

`application.yml`의 실제 설정을 확인한 결과, 교육용으로 공유 처리 자원이 제한되어 있었다.

```yaml
server:
  port: 8080
  tomcat:
    threads:
      max: 10

spring:
  datasource:
    url: jdbc:h2:mem:shopdb
    hikari:
      maximum-pool-size: 5
  jpa:
    hibernate:
      ddl-auto: create
    open-in-view: false
```

- Tomcat의 최대 요청 처리 스레드: 10개
- HikariCP의 최대 DB 커넥션 풀 크기: 5개
- 주문 트랜잭션에서 200ms의 처리 지연을 시뮬레이션한다.
- 제공된 부하 스크립트는 기본값으로 30개의 작업에서 각각 200건, 총 6,000건의 주문 요청을 시도하도록 구성되어 있다.
- 상품 조회 측정 스크립트는 기본적으로 20회 GET 요청의 평균 및 최대 응답 시간을 측정한다.

#### 6-2. 실제 측정 결과

| 구분 | 요청 횟수 | 평균 응답 시간(ms) | 최대 응답 시간(ms) |
|---|---:|---:|---:|
| 부하 전 1차 | 20 | 16.6 | 210.1 |
| 부하 전 2차 | 20 | 31.2 | 303.6 |
| 이후 측정 1 | 20 | 24.6 | 366.0 |
| 이후 측정 2 | 20 | 20.4 | 315.2 |
| 이후 측정 3 | 20 | 10.6 | 169.6 |
| 이후 측정 4 | 20 | 16.9 | 239.9 |
| 이후 측정 5 | 20 | 9.9 | 139.2 |
| 이후 측정 6 | 20 | 931.4 | 1,019.7 |
| 이후 측정 7 | 20 | 960.9 | 1,163.6 |

초기 두 측정의 평균은 23.9ms이며, 지연이 두드러진 마지막 두 측정의 평균은 946.2ms이다.

```text
부하 전 기준 평균       23.9ms
지연 관측 구간 평균     946.2ms
평균 응답 시간 비율     약 39.6배
```

주문 기능에 부하가 걸리면 상품 조회 기능도 같은 웹 서버의 스레드와 DB 연결 등 공유 자원의 영향을 받을 수 있음을 관찰했다. 특히 주문 처리에 인위적인 대기 시간이 포함되어 있다는 점이 중요하다.

> 측정 한계: 마지막 두 값을 주문 부하 중의 지연 구간으로 해석하였으나, 부하 스크립트의 시작·종료 시각과 각 측정 시각을 별도로 기록하지는 않았다. 스크립트는 요청 실패를 무시하므로 6,000건 모두 성공했다고 볼 수 없고, 정확한 병목 자원과 처리량 역시 모니터링하지 않았다. 따라서 약 39.6배는 이번 측정 구간의 비교값이지 모든 모놀리식 환경에서 나타나는 일반적인 수치는 아니다.

#### 6-3. 인스턴스 확장

기존 8080 인스턴스를 유지한 상태에서 8090 포트로 같은 애플리케이션을 추가 실행하였다.

```text
8080: 회원 + 상품 + 주문
8090: 회원 + 상품 + 주문
```

주문량만 증가하더라도 모놀리식 배포 단위에서는 회원과 상품 기능을 포함한 전체 애플리케이션이 복제된다. MSA에서는 독립적 배포·확장이 이루어진다면 주문 서비스를 중심으로 확장할 수 있다.

이번 설정은 H2 인메모리 DB이므로 별도 JVM의 인스턴스끼리 동일한 DB를 공유하지 않는다. 실제 운영 환경에서 다중 인스턴스를 구성할 때는 데이터 저장 및 동기화 구조를 따로 고려해야 한다.

### 7. 마이크로서비스 분리 설계 (실습 B)

쇼핑몰이 성장하여 결제, 배송, 알림 기능이 추가된 상황을 가정하였다.

| 서비스 | 책임 및 소유 데이터 | 분리 이유 |
|---|---|---|
| 회원 | 회원 가입·인증, 회원 정보 | 회원 정보와 인증 책임 분리 |
| 상품 | 상품 등록·조회, 재고 | 조회 및 재고 업무 관리 |
| 주문 | 주문 생성·조회, 주문 내역 | 주문 집중 트래픽에 독립 대응 |
| 결제 | 결제 승인·취소·환불, 결제 기록 | 외부 결제 연동과 보안 책임 |
| 배송 | 운송장, 배송 상태 | 배송 처리의 독립적 변경 |
| 알림 | 이메일·문자·푸시, 발송 기록 | 알림 처리 지연과 실패의 영향 최소화 |

```mermaid
flowchart TD
    C[Client] --> G[API Gateway]
    G --> M[회원 서비스]
    G --> P[상품 서비스]
    G --> O[주문 서비스]
    O -->|회원 확인| M
    O -->|재고 확인 및 확보| P
    O -->|결제 요청| Pay[결제 서비스]
    O -.->|주문 확정 후 배송 요청| D[배송 서비스]
    O -.->|주문 결과 알림| N[알림 서비스]
    M --- MDB[(Member DB)]
    P --- PDB[(Product DB)]
    O --- ODB[(Order DB)]
    Pay --- PayDB[(Payment DB)]
    D --- DDB[(Delivery DB)]
    N --- NDB[(Notification DB)]
```

상품과 재고, 주문 생성과 조회, 결제 승인과 환불 등은 업무 관련성이 높으므로 각각 해당 서비스 안에 유지하는 설계안을 선택했다.

6개 서비스 및 API Gateway를 실제로 구현한 것은 아니며, 사용량·변경 빈도·팀 구성을 고려한 설계 연습이다. 운영 규모에 따라 더 적은 서비스로 시작할 수 있다.

### 8. 내일 주문 서비스를 분리할 때 고려할 사항

현재 주문 기능의 다른 기능 참조를 코드에서 찾아 정리하였다.

| 파일 | 참조 코드 | 참조 대상 |
|---|---|---|
| Order.java | Member member, Product product (JPA 연관관계) | 회원·상품 엔티티 |
| Order.java | of(Member, Product, int), product.getPrice() | 회원·상품 객체 및 가격 |
| OrderService.java | memberRepository.findById() | 회원 Repository |
| OrderService.java | productRepository.findById() | 상품 Repository |
| OrderService.java | product.decreaseStock() | 상품 엔티티 |
| OrderResponse.java | order.getMember().getId() | 회원 정보 |
| OrderResponse.java | order.getProduct().getId(), getName() | 상품 정보 |

공통 초기화 클래스인 DataInitializer도 회원 및 상품 엔티티와 Repository에 함께 의존한다.

주문 서비스를 별도 애플리케이션으로 분리하면 다음과 같은 변경을 고려해야 한다.

- 다른 서비스의 엔티티를 JPA 연관관계로 직접 참조하는 대신 회원 ID, 상품 ID 등 필요한 정보를 저장한다.
- 회원 확인과 상품 조회/재고 처리를 서비스 간 API 호출 또는 메시지 기반 통신으로 전환한다.
- 재고 차감과 주문 저장이 서로 다른 DB 트랜잭션으로 분리되면 기존 @Transactional만으로 전체 작업의 원자성을 보장할 수 없다.
- 주문 실패 시 재고 확보를 취소하는 보상 처리 등 분산 데이터 일관성 전략을 고려한다.
- 서비스 간 호출 실패, 타임아웃, 재시도에 따른 중복 요청, 장애 격리 등을 고려한다.

## 오늘 직접 작성한 코드

> 실제 완성된 소스에서 핵심 부분을 발췌하였다. 들여쓰기와 줄바꿈은 읽기 쉽게 정리했으며, 기존에 제공되었던 코드와 직접 작성·수정한 코드를 구분했다.

### 1. Order.java — 주문 엔티티 (TODO 2-1)

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "member_id", nullable = false)
private Member member;

@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "product_id", nullable = false)
private Product product;

@Column(nullable = false)
private int quantity;

@Column(nullable = false)
private int totalPrice;

@Column(nullable = false)
private LocalDateTime createdAt;

public static Order of(Member member, Product product, int quantity) {
    Order order = new Order();

    order.member = member;
    order.product = product;
    order.quantity = quantity;
    order.totalPrice = product.getPrice() * quantity;
    order.createdAt = LocalDateTime.now();

    return order;
}
```

### 2. OrderRepository.java — 회원별 주문 조회 (TODO 2-2)

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByMemberId(Long memberId);
}
```

### 3. OrderResponse.java — 응답 변환 (TODO 2-3-1)

제공된 from() 메서드의 주석을 해제하였다.

```java
public static OrderResponse from(Order order) {
    return new OrderResponse(
            order.getId(),
            order.getMember().getId(),
            order.getProduct().getId(),
            order.getProduct().getName(),
            order.getQuantity(),
            order.getTotalPrice(),
            order.getCreatedAt());
}
```

### 4. OrderService.java — 비즈니스 로직 (TODO 2-3-2~4)

```java
private final MemberRepository memberRepository;
private final ProductRepository productRepository;
private final OrderRepository orderRepository;

@Transactional
public OrderResponse create(OrderRequest req) {
    Member member = memberRepository.findById(req.memberId())
            .orElseThrow(() -> new NotFoundException("회원이 없습니다"));

    Product product = productRepository.findById(req.productId())
            .orElseThrow(() -> new NotFoundException("상품이 없습니다"));

    simulateProcessingTime();
    product.decreaseStock(req.quantity());

    Order order = Order.of(member, product, req.quantity());
    Order savedOrder = orderRepository.save(order);

    return OrderResponse.from(savedOrder);
}

@Transactional(readOnly = true)
public List<OrderResponse> listByMember(Long memberId) {
    return orderRepository.findByMemberId(memberId)
            .stream()
            .map(OrderResponse::from)
            .toList();
}
```

`simulateProcessingTime()`, `Product.decreaseStock()`은 제공된 기존 메서드를 활용했다.

### 5. OrderController.java — REST API (TODO 2-4)

```java
@RestController
@RequestMapping("/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse create(@Valid @RequestBody OrderRequest req) {
        return orderService.create(req);
    }

    @GetMapping
    public List<OrderResponse> listByMember(@RequestParam Long memberId) {
        return orderService.listByMember(memberId);
    }
}
```

### 6. 원산지 필드 추가 (실습 A-3)

**Product.java**

```java
@Column(nullable = false)
private String origin;

public static Product of(String name, int price, int stock, String origin) {
    Product product = new Product();
    product.name = name;
    product.price = price;
    product.stock = stock;
    product.origin = origin;
    return product;
}
```

**ProductRequest.java**

```java
public record ProductRequest(
        @NotBlank String name,
        @Min(0) int price,
        @Min(0) int stock,
        @NotBlank String origin) {
}
```

**ProductResponse.java**

```java
public record ProductResponse(Long id, String name, int price, int stock, String origin) {

    public static ProductResponse from(Product product) {
        return new ProductResponse(product.getId(), product.getName(),
                product.getPrice(), product.getStock(), product.getOrigin());
    }
}
```

**ProductService.java**

```java
Product product = Product.of(req.name(), req.price(), req.stock(), req.origin());
```

**DataInitializer.java**

```java
productRepository.saveAll(List.of(
        Product.of("기계식 키보드", 89000, 1000000, "중국"),
        Product.of("무선 마우스", 35000, 500, "중국"),
        Product.of("27인치 모니터", 320000, 100, "대한민국"),
        Product.of("USB-C 허브", 42000, 300, "중국"),
        Product.of("노트북 거치대", 28000, 10, "대한민국")));
```

원산지 값은 실제 상품 정보가 아니라 교육용 예시이다.

### 7. 개발 환경 및 실행 명령

| 항목 | 확인 결과 |
|---|---|
| IDE | VS Code |
| JDK | Eclipse Temurin 21.0.13.1 LTS (기존 JDK 17 병행) |
| Gradle | 9.7.1 (Launcher 및 Daemon JVM 모두 Java 21) |
| Spring Boot | 4.1.3 (build.gradle 기준) |
| DB | H2 인메모리 DB |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |

CMD에서 기존 JDK 17을 유지하고 MSA 실습 터미널에만 JDK 21을 설정했다.

```cmd
set "JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot"
set "PATH=%JAVA_HOME%\bin;%PATH%"
java -version
gradlew.bat --version
docker version
docker compose version
gradlew.bat bootRun
```

서버는 Docker 없이 실행했으며, Docker는 다음 실습을 위해 설치 상태와 작동 여부만 확인했다.

**부하 전후 측정 및 인스턴스 추가**

```cmd
powershell -ExecutionPolicy Bypass -File scripts\measure-products.ps1
powershell -ExecutionPolicy Bypass -File scripts\load-orders.ps1
gradlew.bat bootRun --args="--server.port=8090"
```

부하 스크립트와 측정 스크립트는 별도 터미널에서 동시에 실행한다. CMD에서 `cls`는 화면만 지우며 현재 터미널의 환경 변수는 유지한다.

### 8. API 테스트 결과

| 테스트 | API | 실제 확인 내용 |
|---|---|---|
| 상품 목록 조회 | GET /products | JSON 목록 정상 확인 |
| 상품 단건 조회 | GET /products/1 | 기계식 키보드, 가격 89,000원, 재고 1,000,000개 |
| 회원 가입 | POST /members | 생성된 회원 ID 2 |
| 주문 생성 | POST /orders | 주문 ID 1, 회원 ID 2, 상품 ID 1, 수량 2개, 총액 178,000원 |
| 회원별 주문 조회 | GET /orders?memberId=2 | 주문 1건이 JSON 배열로 반환 |
| 재고 차감 확인 | GET /products/1 | 재고 999,998개로 2개 감소 |
| 없는 회원 주문 | POST /orders (회원 ID 999) | "회원이 없습니다" |
| 재고 초과 주문 | POST /orders (상품 ID 5, 수량 100) | "재고가 부족합니다" |

```json
{
    "id": 1,
    "memberId": 2,
    "productId": 1,
    "productName": "기계식 키보드",
    "quantity": 2,
    "totalPrice": 178000,
    "createdAt": "2026-12-23T14:55:51.8983765"
}
```

실제 응답 본문을 확인하였다. 주문 생성 성공 상태 201과 오류 상태 404·409는 코드에서 해당 매핑을 확인했으나, 실습에서 HTTP 상태 코드 자체를 별도로 기록하지 않았다. 주문 수량 0의 400 응답은 구현상 예상되는 결과로, 이번 기록에는 별도 실행 결과가 없다.

원산지 추가 후 재실행 및 8090 인스턴스의 실행 성공은 확인했으나, 원산지 조회 응답과 재빌드·시작 소요 시간, 8090 상품 조회 응답은 별도로 기록하지 않았다.

## 어려웠던 점 & 해결 과정

| 문제 | 시도 및 해결 | 교훈 |
|---|---|---|
| 기존 JDK 17 사용 | JDK 21을 추가 설치하고 해당 CMD에서 JAVA_HOME과 PATH를 변경 | 프로젝트 요구 버전을 먼저 확인하고 기존 개발 환경은 유지 |
| import에서 `org,springframework` 오타 | 쉼표를 마침표로 수정 | 컴파일 로그의 파일명과 줄 번호를 먼저 확인 |
| Product import 세미콜론 누락 | 문장 끝에 ; 추가 | 기본 문법 오류가 빌드 전체를 막을 수 있음 |
| OrderService 생성자 중복 | 직접 작성한 생성자 제거, @RequiredArgsConstructor 유지 | Lombok이 생성하는 코드와 직접 작성할 코드를 구분 |
| @RequestStatus 오타 | @ResponseStatus로 수정 | HTTP 상태 지정 어노테이션의 정확한 이름 확인 |
| orderService 변수 없음 | private final OrderService orderService 선언 확인·수정 | 메서드 호출 전에 의존성이 제대로 주입되어야 함 |
| Product.of() 매개변수 불일치 및 static 참조 오류 | 기존 3개 매개변수에 String origin 추가 | 메서드 정의와 호출부를 함께 변경해야 함 |
| 붙여넣기 중 ^V 오류 | 정상 명령을 다시 실행 | CMD 입력 오류와 애플리케이션 오류를 구분 |

원산지를 추가할 때 7개의 컴파일 오류가 한꺼번에 나타났지만 근본 원인은 Product.of()에 원산지 매개변수를 추가하지 않은 것이었다. 오류 개수만 보고 당황하지 않고 공통된 원인을 찾는 것이 중요하다는 점을 배웠다.

## AI와 함께한 부분 (선택)

- 물어본 것: TODO 구현 순서, JPA 연관관계, 트랜잭션, 코드 오류 해결, API 테스트 및 MSA 분리 설계 방법.
- AI답 중 검증한 것: 직접 작성한 코드의 서버 실행, 주문 생성·조회, 실제 재고 차감, 예외 메시지, 부하 측정 결과.
- AI 설명 중 보완한 것: @RequiredArgsConstructor 설명용 생성자 예제를 실제 코드에 중복 작성하여 컴파일 오류가 발생했다. 자동 생성되는 코드와 직접 구현할 코드를 구분하여 해결했다. 처음 설명에서는 공유 자원의 정확한 병목을 확정할 수 없으므로 설정과 측정값을 구분해 기록하였다.

## 내일 계획 & 아직 모르는 것

- Day 2에서는 교육에서 제공하는 새로운 시작 폴더 `day02-start`를 사용한다. 전날 코드를 그대로 이어 쓰는 방식이 아니다.
- 주문 기능을 독립적인 서비스로 분리하고, 기존 Member와 Product 직접 참조를 어떤 방식으로 대체하는지 확인하기.
- 서비스별 DB 소유권과 로컬 트랜잭션의 범위, API 호출 실패를 어떻게 처리하는지 학습하기.
- 서비스 간 통신 지연과 타임아웃, 보상 트랜잭션 및 중복 요청 처리 방식 복습하기.
- 주문 부하 실험을 다시 진행할 때는 부하 시작·종료 시각, 성공률과 실패율, CPU·스레드·DB 커넥션 상태도 함께 확인하기.
- 아직 흐릿한 것: HTTP 요청부터 응답까지 거치는 클래스·메서드 순서를 코드 없이 설명하는 것과 분산 트랜잭션의 실제 구현 방식.

### 오늘의 한 줄 정리

MSA는 모놀리식에서 발생할 수 있는 배포 결합과 자원 공유의 문제를 줄이고 독립적인 확장을 가능하게 하지만, 서비스 간 통신과 데이터 일관성을 관리해야 하는 새로운 복잡성이 생긴다.

### 참고 자료

- 교육 제공 프로젝트 `day01-start`: README.md, requests.http, docs/day01-질문지.md, build.gradle, application.yml, scripts/ 및 완성 소스
- 2026년 12월 23일 실습 중 직접 기록한 터미널 출력 및 API 응답
