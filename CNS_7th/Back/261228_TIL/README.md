# [MSA Day 3] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.12.28 (월) | 과목: MSA(Microservices Architecture, 백엔드)

## 오늘 학습한 주제

Spring Cloud Gateway를 이용한 MSA의 통합 진입점 구축, 경로별 라우팅, 요청·응답 필터, CORS, 타임아웃, 가중치 기반 트래픽 분배 및 장애 복구

- 실습 A-1: Gateway 프로젝트 생성, Docker 이미지 빌드 및 컨테이너 실행
- 실습 A-2: 주문 서비스와 모놀리식에 대한 경로별 라우팅 설정
- 실습 A-3: 요청 헤더 추가, 응답 헤더 설정 및 URL 경로 변경
- 실습 A-4: Gateway에 CORS 및 HTTP 타임아웃 설정
- 실습 B: Weight 기반 주문 요청 분배, 서비스 장애 및 재시작 실험
- 추가 학습: 회원·상품·주문 데이터 조회, 재고 부족 예외, Docker Volume의 데이터 영속성 및 재고 보충

> 실습 범위: `day03-start`의 README, 직접 입력한 설정과 코드, 터미널 로그 및 API 응답, 프론트엔드 주문 테스트 결과를 기준으로 정리하였다. Java DSL(`RouteConfig`)을 이용한 라우팅은 선택 자습으로 이번 필수 실습에서는 구현하지 않았다.

## 오늘 배운 것 — 나만의 언어로 설명

### 1. API Gateway가 필요한 이유

Day 2에서는 주문 기능을 모놀리식에서 분리하고 동일한 주문 서비스 인스턴스 두 개를 실행하였다. 클라이언트가 개별 서비스에 직접 요청하려면 각 서비스의 주소와 포트를 알아야 한다. 서비스 수가 늘어나거나 내부 주소가 바뀌면 클라이언트의 요청 경로도 함께 변경될 수 있다.

API Gateway는 쉽게 말하면 클라이언트의 요청을 받아 적절한 백엔드 서비스로 전달하는 단일 진입점이다. 클라이언트는 Gateway 주소만 알면 되고, 실제 요청을 처리하는 서비스 주소는 Gateway가 관리한다.

```mermaid
flowchart TD
    F[Frontend :3000] --> G[API Gateway :8000]
    G -->|/products, /members 등| M[Shop Monolith :8080]
    G -->|/orders 및 /api/orders| O1[Order Service 1 :8081]
    G -->|Weight 분배| O2[Order Service 2 외부 :8082]
    M --> S[(shopdb)]
    O1 --> D[(orderdb)]
    O2 --> D
    O1 -.->|회원 확인 및 상품·재고 처리| M
    O2 -.->|회원 확인 및 상품·재고 처리| M
```

Gateway 자체는 주문을 저장하거나 상품 재고를 차감하지 않는다. 주문 비즈니스 로직은 Order Service에, 회원·상품과 재고 처리는 Monolith에 둔다. Gateway는 다양한 공통 정책을 집중시킬 수 있지만, Gateway 하나에 모든 요청을 모으면 Gateway 자체의 장애와 병목도 고려해야 한다.

### 2. Spring Cloud Gateway와 WebFlux

이번 실습에서는 Spring Initializr에서 Gradle(Groovy), Java 21, Jar, YAML, Reactive Gateway를 선택하여 `gateway-service`를 새로 생성하였다.

| 항목 | 확인 내용 |
|---|---|
| Spring Boot (기존 Monolith) | 4.1.3 — build.gradle 기준 |
| Spring Boot (Gateway) | 4.1.4 — 실제 기동 로그 기준 |
| Spring Cloud BOM | 2025.1.6 — 생성된 build.gradle 기준 |
| Java | 21 (Gateway 기동 로그: 21.0.13.1) |
| Gradle Wrapper (Gateway) | 9.9.4 |
| Gateway 의존성 | spring-cloud-starter-gateway-server-webflux |
| Gateway 웹 서버 | Reactor Netty |
| 기존 Order Service 웹 서버 | Tomcat |

Spring Cloud Gateway의 WebFlux 방식은 Reactor 기반의 비동기·논블로킹 요청 처리를 활용한다. Gateway는 다수의 네트워크 요청을 전달하는 역할을 하므로 이 방식이 유용할 수 있다. 다만 WebFlux를 사용한다는 사실만으로 모든 요청이 더 빠르거나 백엔드의 병목이 사라지는 것은 아니다.

Gateway 기동 시 Netty가 8000번 포트에서 실행된 것을 확인하였다. Spring Boot 4.1.3을 Initializr에서 선택할 수 없어 4.1.4로 프로젝트를 생성했고, 실제 로그에서도 4.1.4가 확인되어 해당 버전을 유지하였다.

### 3. Docker Compose와 내부 네트워크 통신

| Compose 서비스 | 호스트 포트 | 컨테이너 내부 포트 |
|---|---:|---:|
| frontend (Nginx) | 3000 | 80 |
| gateway-service | 8000 | 8000 |
| shop-monolith | 8080 | 8080 |
| order-service | 8081 | 8081 |
| order-service-2 | 8082 | 8081 |
| shop-db | 3306 | 3306 |
| order-db | 3307 | 3306 |

Docker Compose의 같은 네트워크에서는 서비스 이름으로 다른 컨테이너에 접근할 수 있다. Gateway에서 `localhost`는 Gateway 컨테이너 자신을 의미하므로 `http://localhost:8081`이 아니라 `http://order-service:8081`을 사용한다.

두 번째 Order Service는 호스트 포트 8082를 컨테이너 내부 포트 8081에 연결한다. Gateway는 같은 Docker 네트워크에서 접근하므로 `http://order-service-2:8081` 주소를 사용한다.

`depends_on`의 단순 서비스 목록은 컨테이너 시작 순서를 정하지만 애플리케이션이 HTTP 요청을 받을 수 있을 때까지 기다려 주지는 않는다. DB에는 `condition: service_healthy`가 지정되어 있었지만 Gateway가 의존하는 애플리케이션 서비스에는 별도 readiness healthcheck가 없었다.

### 4. Route, Predicate, Filter

라우팅은 들어온 요청을 어느 서비스에 전달할지 결정하는 과정이다.

| 요소 | 의미 | 예시 |
|---|---|---|
| Route | 하나의 요청 전달 규칙 | order-route-1 |
| URI | 전달할 목적지 | http://order-service:8081 |
| Predicate | 해당 규칙이 적용되는 조건 | Path=/orders,/orders/** |
| Filter | 전달 전후의 요청·응답 처리 | AddRequestHeader, RewritePath |
| Order | 라우트 우선순위 | 0이 1보다 먼저 적용 |

`Path=/**`는 모든 경로와 일치할 수 있으므로 주문 라우트를 우선순위 0으로, 모놀리식의 기본 라우트를 1로 설정했다. 이를 통해 `/orders`는 주문 서비스로, `/products` 및 `/members` 요청은 모놀리식으로 전달된다.

처음에는 Gateway에 라우트가 없었으므로 `GET localhost:8000/products`가 404를 반환했다. 동일한 요청을 Monolith의 8080번 포트에 직접 보내면 200이 반환되었다. 라우트 설정을 추가하고 재빌드한 후에는 8000번 Gateway 주소에서도 상품 목록이 반환되었다.

### 5. 요청 헤더, 응답 헤더, RewritePath

Gateway는 데이터를 전달하는 과정에서 요청 경로와 헤더를 바꾸거나 새로 추가할 수 있다.

- `AddRequestHeader=X-From-Gateway, true`: 주문 서비스에 전달하는 요청 헤더를 추가한다.
- `RewritePath`: 외부의 `/api/orders`를 Order Service가 처리하는 `/orders`로 변경한다. 쿼리 파라미터는 유지한다.
- `@RequestHeader`: Controller에서 요청 헤더 값을 받는다.
- `HttpServletResponse.setHeader()`: 처리 결과의 응답 헤더를 설정한다.
- `System.getenv().getOrDefault("HOSTNAME", "unknown")`: 컨테이너 환경변수의 호스트 이름으로 실제 처리 인스턴스를 식별한다.

```text
Client ─ GET /api/orders?memberId=2 ─▶ Gateway
                                      │
                경로 변경: /orders?memberId=2
                헤더 추가: X-From-Gateway: true
                                      ▼
                                 Order Service
                                      │
                응답 헤더: X-Served-By: <컨테이너 HOSTNAME>
                                      ▼
Client ◀──────────── HTTP 200 + JSON ── Gateway
```

직접 서비스에 요청할 때 헤더가 존재하지 않아도 기존 API를 사용할 수 있게 `required = false`를 설정했다. 이 헤더는 실습에서 Gateway 통과 여부를 관찰하기 위한 값이며, 외부에서 헤더를 위조할 수 있으므로 인증·인가의 근거로 사용하면 안 된다.

### 6. CORS와 HTTP 타임아웃

Origin은 프로토콜, 호스트, 포트의 조합이다. 프론트엔드 `http://localhost:3000`과 Gateway `http://localhost:8000`은 포트가 다르므로 서로 다른 Origin이다.

브라우저는 교차 출처 요청에 대한 서버의 CORS 허용 여부를 검사한다. `curl`이나 VS Code REST Client로 200을 받더라도 브라우저가 응답을 사용할 수 있다는 뜻은 아니다.

| 설정 | 역할 |
|---|---|
| globalcors | Gateway에서 전역 CORS 정책 설정 |
| allowedOrigins | http://localhost:3000 허용 |
| allowedMethods | GET, POST, OPTIONS 허용 |
| allowedHeaders | 요청 헤더 허용 (실습에서는 `*`) |
| exposedHeaders | 브라우저 JavaScript가 X-Served-By 응답 헤더를 읽을 수 있도록 허용 |
| add-to-simple-url-handler-mapping | 라우트 조건에 매칭되지 않는 OPTIONS 등에도 전역 CORS 적용 지원 |
| connect-timeout: 2000 | 하위 서비스와 연결하는 데 기다리는 시간, 2,000ms |
| response-timeout: 5s | 하위 서비스 응답 타임아웃, 5초 |

일부 교차 출처 요청은 브라우저가 먼저 OPTIONS 요청(preflight)을 보내 허용 여부를 확인한다. `exposedHeaders`는 CORS 허용 여부와 별개로 JavaScript에서 특정 응답 헤더를 읽을 수 있는지에 관한 설정이다.

타임아웃은 응답을 무한정 기다리지 않게 하기 위한 정책이다. 타임아웃 자체가 서비스 장애를 자동 복구하거나 재시도를 수행해 주는 것은 아니다. 이번에는 연결·응답 지연을 인위적으로 발생시켜 지정 값의 경계까지 측정하지는 않았다.

### 7. Weight 기반 요청 분배와 장애 대응의 차이

`Weight=orders, 5`를 같은 그룹의 두 라우트에 설정하면 두 서비스에 요청을 확률적으로 5:5로 분배한다. 여러 인스턴스에 부하를 나눌 수 있지만, 소량의 요청이 항상 정확히 반반으로 나뉘는 것은 아니다.

Weight는 정적 라우팅 가중치이며 서비스의 실제 상태를 확인하거나 중지된 인스턴스를 자동 제외하지 않는다. 한 대가 죽어도 해당 라우트로 일부 요청을 계속 보낼 수 있다.

Order Service 2를 중지하고 프론트에서 주문 20건을 실행했을 때 201 응답 10건, 500 응답 10건을 관찰했다. 이후 중지한 컨테이너를 재시작하고 주문 20건을 다시 실행한 결과 모두 성공하였다.

| 테스트 | 총 요청 | 성공 | 실패 | 성공률 |
|---|---:|---:|---:|---:|
| Order Service 2 중지 | 20 | 10 (201) | 10 (500) | 50% |
| Order Service 2 재시작 및 준비 완료 후 | 20 | 20 | 0 | 100% |

장애 발생 구간과 복구 후 구간의 주문 요청 결과 비교이며, 대규모 성능 벤치마크나 장애 검출 자동화 시험은 아니다. 동일한 트래픽 분배 정책에서도 인스턴스의 상태가 성공률에 영향을 미쳤다.

추가로 Service Discovery 및 상태 인식 기반 Load Balancing, Health Check, Circuit Breaker와 같은 방식이 필요할 수 있다. 다만 주문 생성 같은 변경 요청은 실패 응답이 왔더라도 이미 일부 작업이 처리되었을 가능성이 있어 무조건 재시도하면 중복 주문이 발생할 수 있다. 재시도와 보상 처리에는 멱등성 및 데이터 일관성을 고려해야 한다.

### 8. HTTP 상태 코드와 비즈니스 예외

| 요청 상황 | 상태 코드 | 해석 |
|---|---|---|
| 정상 상품·주문 조회 | 200 OK | 요청 성공 |
| 정상 주문 생성 | 201 Created | 주문 생성 성공 |
| 등록되지 않은 회원으로 주문 생성 | 404 Not Found | 필요한 회원을 찾지 못함 (예상되는 기존 처리) |
| 재고보다 많은 수량 주문 | 409 Conflict | 현재 재고 상태와 주문 요청이 충돌 |
| 장애 인스턴스 전달 실패 | 500 Internal Server Error | 이번 장애 실험에서 관찰한 응답 |

`GET /orders?memberId=2`는 이번에 실제 200과 빈 배열 `[]`을 반환했다. 주문 생성과 달리 주문 목록 조회에서 별도의 회원 존재 검증을 하지 않는 구현이라면 조회 결과가 없을 때 빈 배열을 반환할 수 있다. 빈 주문 목록만으로 회원 자체가 없는지 확정할 수는 없다.

실습 말미 재고를 초과하는 주문을 전송해 `재고가 부족합니다` 메시지를 확인했다. 기존 예외 매핑상 409가 기대되지만, 해당 테스트의 HTTP 상태 코드 원문은 따로 기록하지 않았다.

## 오늘 직접 작성한 코드 및 실행 명령

> 수업의 TODO 및 실습 중 작성·검증한 코드의 핵심이다. 실제 설정 파일명이 `application.yaml`인 것을 확인하였다.

### 1. Gateway build.gradle 핵심 설정

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.1.4'
    id 'io.spring.dependency-management' version '1.1.7'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

ext {
    set('springCloudVersion', '2025.1.6')
}

dependencies {
    implementation 'org.springframework.cloud:spring-cloud-starter-gateway-server-webflux'
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

위 코드는 Initializr가 생성한 설정의 핵심 부분이다. 나머지 group, version, repositories 및 test 관련 설정은 원본에 유지되어 있다. Gateway가 직접 DB에 접근하지 않으므로 JPA와 MariaDB 의존성을 추가하지 않았다.

### 2. gateway-service/Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/*-SNAPSHOT.jar app.jar
EXPOSE 8000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Dockerfile은 이미 생성된 실행 JAR을 복사하므로 Java 또는 YAML 파일을 수정했다면 먼저 `bootJar`를 실행해야 한다. `EXPOSE`는 포트를 설명하는 메타데이터이며 실제 호스트 포트 매핑은 Compose의 `ports`에서 지정한다.

### 3. infra/compose.yaml — TODO D3-1

```yaml
  gateway-service:
    build: ../gateway-service
    ports: ["8000:8000"]
    depends_on:
      - shop-monolith
      - order-service
      - order-service-2
    cpus: 1.0
    mem_limit: 512m
```

`services` 아래에 새로 추가하였다. Day 3 시작 코드에 이미 포함된 프론트엔드 등 기존 6개 컨테이너와 함께 총 7개 컨테이너를 실행하였다.

### 4. application.yaml — 최종 라우팅·필터·CORS·타임아웃

```yaml
server:
  port: 8000

spring:
  application:
    name: gateway-service

  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: order-route-1
              uri: http://order-service:8081
              predicates:
                - Path=/orders,/orders/**,/api/orders,/api/orders/**
                - Weight=orders, 5
              filters:
                - AddRequestHeader=X-From-Gateway, true
                - RewritePath=/api/(?<segment>.*), /$\{segment}
              order: 0

            - id: order-route-2
              uri: http://order-service-2:8081
              predicates:
                - Path=/orders,/orders/**,/api/orders,/api/orders/**
                - Weight=orders, 5
              filters:
                - AddRequestHeader=X-From-Gateway, true
                - RewritePath=/api/(?<segment>.*), /$\{segment}
              order: 0

            - id: monolith-route
              uri: http://shop-monolith:8080
              predicates:
                - Path=/**
              order: 1

          globalcors:
            add-to-simple-url-handler-mapping: true
            cors-configurations:
              '[/**]':
                allowedOrigins:
                  - http://localhost:3000
                allowedMethods:
                  - GET
                  - POST
                  - OPTIONS
                allowedHeaders: "*"
                exposedHeaders:
                  - X-Served-By

          httpclient:
            connect-timeout: 2000
            response-timeout: 5s
```

`routes`, `globalcors`, `httpclient`는 `webflux` 아래의 동일한 계층에 있다. 실습용으로 `/api/orders` 별칭, 타임아웃 2초/5초, 5:5 가중치를 선택하였다.

### 5. OrderController.java — TODO D3-3

```java
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.RequestHeader;

@Slf4j
@RestController
@RequestMapping("/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse create(
            @Valid @RequestBody OrderRequest req,
            @RequestHeader(value = "X-From-Gateway",
                           required = false) String fromGateway,
            HttpServletResponse response) {

        log.info("X-From-Gateway: {}", fromGateway);
        response.setHeader("X-Served-By",
                System.getenv().getOrDefault("HOSTNAME", "unknown"));

        return orderService.create(req);
    }

    @GetMapping
    public List<OrderResponse> listByMember(
            @RequestParam Long memberId,
            @RequestHeader(value = "X-From-Gateway",
                           required = false) String fromGateway,
            HttpServletResponse response) {

        log.info("X-From-Gateway: {}", fromGateway);
        response.setHeader("X-Served-By",
                System.getenv().getOrDefault("HOSTNAME", "unknown"));

        return orderService.listByMember(memberId);
    }
}
```

기존 클래스의 전체 import 목록은 생략하고 추가한 import와 Controller의 핵심 코드를 정리하였다. 요청 헤더 로그 및 처리 인스턴스 식별은 생성·조회 API 모두에 적용하였다.

### 6. requests.http — TODO D3-2

기존 8080, 8081, 8082 주소를 Gateway의 단일 주소 8000으로 변경하는 실습을 수행하였다.

```http
### 상품 목록
GET http://localhost:8000/products

### 회원별 주문 조회
GET http://localhost:8000/orders?memberId=1

### 경로 변경 테스트
GET http://localhost:8000/api/orders?memberId=2

### 주문 생성 (정상 회원·상품·재고일 때)
POST http://localhost:8000/orders
Content-Type: application/json

{
  "memberId": 1,
  "productId": 1,
  "quantity": 2
}

### 재고 부족 테스트
POST http://localhost:8000/orders
Content-Type: application/json

{
  "memberId": 1,
  "productId": 5,
  "quantity": 100
}
```

VS Code의 REST Client 확장 프로그램에서 `Send Request`를 사용해 실습하였다. 회원 1번의 주문 내역은 기존 부하 실습 데이터로 인해 응답 크기가 매우 컸다.

### 7. Docker 및 API 실행 명령 (Windows CMD)

```cmd
REM 기존 Day 2 컨테이너 종료 (볼륨 유지)
docker compose -f ..\day02-start\infra\compose.yaml -p shop down

REM Day 3 시작 코드 실행
.\shop-monolith\gradlew.bat -p shop-monolith bootJar
.\order-service\gradlew.bat -p order-service bootJar
docker compose -f infra/compose.yaml up -d --build

REM Gateway 추가 후 빌드 및 실행
.\gateway-service\gradlew.bat -p gateway-service bootJar
docker compose -f infra/compose.yaml up -d --build gateway-service
docker compose -f infra/compose.yaml ps

REM 기동 및 HTTP 응답 확인
docker compose -f infra/compose.yaml logs --tail=50 gateway-service
curl -i http://localhost:8000/products
curl -i "http://localhost:8000/api/orders?memberId=2"
docker compose -f infra/compose.yaml logs --tail=10 order-service

REM CORS 확인
curl -i -H "Origin: http://localhost:3000" http://localhost:8000/products

REM 장애 및 복구 시험
docker compose -f infra/compose.yaml stop order-service-2
docker compose -f infra/compose.yaml ps -a
docker compose -f infra/compose.yaml start order-service-2
docker compose -f infra/compose.yaml ps
```

OrderController를 수정한 실습 A-3에서는 Order Service와 Gateway 모두 `bootJar`를 다시 수행한 뒤 Compose `up -d --build`로 이미지와 컨테이너에 변경 내용을 적용하였다. 설정 파일명 확인에는 `dir /b gateway-service\src\main\resources`, 내용 확인에는 `type gateway-service\src\main\resources\application.yaml`을 사용하였다.

### 8. 실행 결과 정리

| 테스트 | 실제 확인한 결과 |
|---|---|
| Gateway 최초 빌드 | BUILD SUCCESSFUL (1분 49초, 최초 Gradle 다운로드 포함) |
| Gateway 기동 | Netty started on port 8000, 애플리케이션 시작 로그 |
| 라우팅 전 GET :8000/products | 404 Not Found |
| Monolith 직접 GET :8080/products | 200, 상품 JSON 5개 |
| 라우팅 후 GET :8000/products | 200, 상품 JSON 5개 |
| GET :8000/orders?memberId=2 | 200, 빈 배열 |
| REST Client 주문 내역 조회 | 200, 회원 1번 주문 내역 다수 |
| A-3 빌드 직후 요청 | 처음 Empty reply, 다음 500 |
| A-3 재시도 | 200, X-Served-By: c20a4b595e45, [] |
| Order Service 로그 | X-From-Gateway: true |
| CORS 설정 누락 상태 | 브라우저 Failed to fetch; curl은 200이지만 Access-Control-Allow-Origin 없음 |
| CORS 설정 복구 | 프론트엔드 주문 기능 정상 작동 (사용자 확인) |
| Order Service 2 중지 후 주문 20건 | 201 10건, 500 10건 |
| Order Service 2 복구 후 주문 20건 | 모두 성공 |
| 재고 초과 주문 | "재고가 부족합니다" 메시지 확인 |

정상 상태에서 Weight가 적용된 각 인스턴스의 정확한 처리 건수는 별도로 기록하지 않았다. 상품 응답의 `price` 및 기존 주문 데이터의 `totalPrice`가 0으로 표시되는 현상도 관찰했으나 발생 원인을 확인하거나 수정하지는 않았다.

## 추가 학습 — DB 조회, 재고 관리, Docker Volume

### 1. 둘로 분리된 DB에 접속하기

```cmd
docker compose -f infra/compose.yaml exec shop-db mariadb -u root -p
```

```sql
USE shopdb;
SELECT id, name, email FROM members;
SELECT COUNT(*) AS member_count FROM members;
SELECT id, name, price, stock FROM products;
```

`shopdb`에서 나와 다른 DB 컨테이너에 접속한다.

```sql
exit;
```

```cmd
docker compose -f infra/compose.yaml exec order-db mariadb -u root -p
```

```sql
USE orderdb;
SELECT COUNT(*) AS total_orders FROM orders;

SELECT member_id, COUNT(*) AS order_count
FROM orders
GROUP BY member_id;

SELECT * FROM orders
WHERE member_id = 1
ORDER BY id DESC
LIMIT 20;

SELECT COUNT(*) AS today_orders
FROM orders
WHERE DATE(created_at) = CURDATE();

SELECT DATE(created_at) AS order_date, COUNT(*) AS order_count
FROM orders
GROUP BY DATE(created_at)
ORDER BY order_date DESC;
```

전체 주문 수에는 이전 Day 2 부하 테스트를 포함해 과거에 저장한 주문이 모두 들어가지만 날짜 조건을 사용한 쿼리에는 해당 날짜의 데이터만 포함된다. `CURDATE()`는 DB 서버 세션의 날짜이므로 한국 시간 기준 집계가 필요하면 DB 및 저장 시간대도 확인해야 한다. 조회한 실제 건수는 이번 기록에 남기지 않았다.

### 2. Docker Volume의 영속성

```yaml
volumes:
  shop-db-data:
  order-db-data:
```

Compose는 DB 디렉터리를 named volume에 연결하므로 컨테이너를 삭제하거나 앱 이미지를 다시 만들어도 기존 데이터가 유지된다.

| 명령 | DB 볼륨에 대한 영향 |
|---|---|
| stop / start | 유지 |
| down | 기본적으로 유지 |
| up -d --build | 유지 (앱 이미지 빌드와 DB 초기화는 별개) |
| down -v | Compose의 해당 named volume 삭제, 데이터 손실 |

`down -v` 후 다시 실행하면 빈 데이터 볼륨이 만들어지며 초기화 스크립트 및 시작 로직이 동작할 수 있다. 실제로 전체 DB를 초기화하지는 않았다. 다음 과정에서 기존 데이터를 사용할 수 있으므로 신중하게 처리한다.

### 3. 상품 재고 부족 및 재고 보충

실습 중 상품 2~5번 재고를 모두 소진하고 상품 1번만 재고가 남아 있는 상황을 경험하였다. DB 전체 초기화 대신 재고만 보충하는 SQL을 학습하였다. 이전 조회에서 확인한 재고 수량을 사용한 실습용 예시는 다음과 같다.

```sql
UPDATE products
SET stock = CASE id
    WHEN 2 THEN 500
    WHEN 3 THEN 100
    WHEN 4 THEN 300
    WHEN 5 THEN 10
END
WHERE id IN (2, 3, 4, 5);

SELECT id, name, stock FROM products;
```

이 작업은 주문을 취소하거나 주문 내역을 삭제하지 않고 재고 값만 변경한다. 기존 주문과 재고 이력을 자동으로 맞추는 보상 처리도 아니다. 실무에서는 DB를 직접 변경하기보다 재입고 API, 트랜잭션, 변경 이력 등을 통해 일관성을 관리해야 한다. 최종 재고 값과 UPDATE 실행 결과의 원문은 기록하지 않았다.

또한 재고가 충분한지 읽은 뒤 감소시키는 과정에서 두 요청이 동시에 접근할 수 있으므로, 실제 운영 환경에서는 DB 잠금, 원자적 재고 차감, 낙관적 락 등의 동시성 제어 전략도 필요하다.

## 어려웠던 점 & 해결 과정

| 문제 | 원인 및 해결 과정 | 교훈 |
|---|---|---|
| Spring Initializr에서 기존 Spring Boot 4.1.3 미표시 | 같은 4.1.x 계열의 4.1.4로 프로젝트를 생성했고 정상 기동 확인 | Spring Cloud BOM과 Boot 호환성 확인 |
| 최초 Gateway 요청 시 404 | 라우팅 규칙 미작성 상태 | 서버 기동과 라우트 설정 성공은 다른 확인 항목 |
| A-3에서 Empty reply 및 500 | 요청 시각(15:45:13 KST)이 Order Service 시작 완료(15:45:16 KST)보다 앞섰다. 기동 완료 후 재요청하여 200 확인 | 컨테이너 Started/Up과 애플리케이션 readiness의 차이 |
| YAML 들여쓰기 오류 | globalcors가 라우트 `order` 아래로 잘못 들어갔다. routes, globalcors, httpclient를 동등 계층으로 수정 | YAML은 들여쓰기로 설정 구조를 표현 |
| B-1 이후 프론트에서 Failed to fetch | Weight 라우트를 추가하면서 기존 CORS·타임아웃 설정 누락. curl Origin 헤더 테스트에서 200인데 CORS 응답 헤더가 없는 것을 확인 | 새 기능 추가 시 기존 공통 정책이 유지되는지 확인 |
| application.yml 파일 찾기 실패 | 실제 파일명은 application.yaml. dir 명령으로 확인 후 실제 파일 내용 검사 | 파일명 및 실행 환경을 실제로 확인하고 추측하지 않기 |
| 서비스 2 중지 시 주문 일부 실패 | 정적 Weight 라우팅은 장애 인스턴스를 자동 회피하지 않음 | 분산과 장애 격리는 서로 다른 문제 |
| 전체 주문과 오늘 주문 수가 다름 | 이전 실습의 데이터가 Docker Volume에 그대로 남아 있음 | 앱 재빌드와 데이터 저장소의 수명은 별개 |

특히 CORS 문제에서는 처음부터 재빌드나 DB 초기화를 반복하지 않고, HTTP 응답과 실제 설정 파일을 비교해서 누락된 설정을 찾아냈다. `200 OK`와 브라우저에서의 사용 가능 여부가 다를 수 있다는 점을 이해하였다.

## 내일 계획 & 아직 모르는 것

- 선택 자습인 Java DSL의 `RouteConfig`와 YAML 기반 라우팅의 차이를 필요할 때 복습하기.
- Gateway와 하위 서비스의 준비 상태를 healthcheck로 어떻게 검증할 수 있는지 알아보기.
- Weight 기반 분배와 상태 인식 기반 로드 밸런싱의 차이, Service Discovery 및 Circuit Breaker의 필요성 이해하기.
- 분리된 DB 환경에서 재고 차감·주문 저장 사이의 실패, 재시도와 중복 처리, 보상 로직을 어떻게 관리할지 복습하기.
- 상품 가격과 주문 총액이 0원으로 표시되는 기존 데이터 또는 로직 문제의 원인을 별도로 확인하기.
- 다음 실습의 README를 먼저 확인한 뒤 기존 DB를 유지할지 초기화할지 결정하기.

### 오늘의 한 줄 정리

API Gateway는 클라이언트 요청을 하나의 진입점으로 모아 라우팅과 공통 정책을 관리하지만, 가중치 기반 분배만으로 서비스 장애까지 자동으로 피할 수는 없으므로 readiness, 장애 격리, 데이터 일관성을 함께 설계해야 한다.

### 참고 자료

- 교육 제공 `day03-start` README, infra/compose.yaml, requests.http 및 실습 중 작성한 Gateway 설정과 OrderController
- 2026년 12월 28일 실제 터미널 출력, REST Client 응답 및 프론트엔드 테스트 기록
- Spring Cloud Gateway 공식 문서: [Route Predicate Factories](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/request-predicates-factories.html), [Configuration Properties](https://docs.spring.io/spring-cloud-gateway/reference/configprops.html), [HTTP Timeouts](https://docs.spring.io/spring-cloud-gateway/reference/5.0/spring-cloud-gateway-server-webflux/http-timeouts-configuration.html)
