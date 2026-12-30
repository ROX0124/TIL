# [MSA Day 5] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.12.30 (수) | 과목: MSA(Microservices Architecture, 백엔드)

## 오늘 학습한 주제

Spring Cloud Gateway의 전역 필터를 이용한 요청 추적, JWT 인증·인가, 내부 서비스 접근 제어, 요청 크기·응답 시간·요청 횟수 제한 및 응답 캐싱 실습

- A-1: RequestIdFilter, LoggingFilter 구현 (D5-1, D5-2)
- A-2: 회원 로그인 API, JWT 발급 및 모놀리식의 직접 인증·인가 (D5-3)
- A-3: 주문 서비스가 모놀리식에 JWT 검증을 요청하는 서비스 간 인증
- A-4: JWT 검증과 주문 소유자 확인을 Gateway로 이전 (D5-4)
- A-5: 서비스의 중복 JWT 검증 제거 및 X-User-Id 기반 주문 처리 (D5-5)
- B-1: 모놀리식의 호스트 포트 매핑 제거 (D5-6)
- B-3: Eureka 등록 인스턴스 IP를 활용한 내부 접근 화이트리스트
- C-1~4: 보안 헤더, 요청 크기 제한, 응답 시간 제한, Rate Limiting, 상품 조회 캐싱 (D5-7~D5-10)

> 실습 범위: day05-start의 README, 각 서비스의 Java·Gradle·YAML 파일 및 CMD에서 수행한 검증 결과를 기준으로 작성하였다. 실제로 확인한 값과 실습 과정에서 안내된 예상 결과는 구분하여 기록하였다.

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Gateway 전역 필터(GlobalFilter)

Gateway는 외부 요청을 각 서비스에 전달하는 진입점이다. 필터를 이용하면 각 서비스에 같은 코드를 반복해서 작성하지 않고도 공통 기능을 처리할 수 있다. 오늘은 요청 추적, 로그, JWT 인증과 주문 인가를 모두 Gateway로 모았다.

| 실행 순서 | 필터 | 역할 |
|---:|---|---|
| -3 | RequestIdFilter | 요청 ID 생성, 요청과 응답에 X-Request-Id 추가 |
| -2 | LoggingFilter | 요청 메서드·경로, 응답 상태, 처리 시간 기록 |
| -1 | JwtAuthenticationFilter | JWT 서명과 만료 검증, X-User-Id 전달 |
| 0 | OwnerCheckFilter | 요청 대상 주문의 소유자 확인 |

Ordered의 순서 값이 작을수록 먼저 실행된다. 로깅 필터를 JWT 필터보다 먼저 배치해야 인증에 실패하여 요청이 즉시 종료되어도 로그를 남길 수 있다.

요청 ID는 서비스 여러 개를 거치는 요청을 추적하는 데 사용한다. 인증 정보나 비밀번호, 원본 JWT 자체를 로그에 남기지 않고도 같은 요청을 식별할 수 있다. CORS 환경에서는 브라우저가 해당 응답 헤더를 읽을 수 있도록 exposedHeaders에 X-Request-Id도 추가하였다.

### 2. JWT 생성과 검증

JWT(JSON Web Token)는 서명된 토큰으로, 일반적으로 Header, Payload, Signature로 구성된다. 이번 실습에서는 회원 ID를 subject(sub)에 넣고, 발급 시간 및 만료 시간을 설정하여 서명하였다.

| 구성 요소 | 실습에서의 내용 |
|---|---|
| Header | 토큰 유형과 서명 알고리즘 정보 |
| Payload | 회원 ID(subject), 발급 시간(issuedAt), 만료 시간(expiration) |
| Signature | 비밀 키를 사용한 서명 |

Payload가 암호화되어 숨겨지는 것은 아니므로 비밀번호 등의 민감한 정보를 넣지 않는다. 유효한 서명이 있는지, 토큰이 만료되지 않았는지 확인해야 한다. 실습의 토큰 유효 시간은 60분으로 설정하였다. 실제 운영에서는 강한 비밀 키를 환경 변수나 비밀 관리 서비스로 관리하고 안전하게 교체해야 한다.

로그인에서는 회원의 이메일로 DB를 조회하고, 입력한 비밀번호와 BCrypt 해시를 PasswordEncoder.matches()로 비교했다. 비밀번호가 일치하는 경우에만 JWT를 발급하였다.

### 3. 인증과 인가

| 구분 | 의미 | 실패 시 HTTP 상태 |
|---|---|---|
| Authentication(인증) | 요청한 사용자가 누구인지 확인 | 401 Unauthorized |
| Authorization(인가) | 해당 사용자가 요청한 자원에 접근해도 되는지 확인 | 403 Forbidden |

예를 들어 1번 회원의 토큰이 정상이라도 2번 회원의 주문 내역은 조회할 수 없어야 한다. 토큰 없이 조회하거나 토큰이 손상·만료된 경우에는 401, 정상 토큰으로 다른 사람의 주문을 조회하는 경우에는 403을 반환한다.

### 4. 서비스마다 인증할 때와 Gateway에 모았을 때

처음에는 모놀리식이 직접 JWT를 검증하고, 주문 서비스가 요청마다 모놀리식의 GET /members/me로 토큰을 전달하여 인증 정보를 확인하였다.

```mermaid
flowchart LR
    C[Client] --> G[Gateway]
    G --> O[Order Service]
    O -->|JWT 검증 요청| M[Shop Monolith /members/me]
    M -->|회원 정보| O
    O --> D[(Order DB)]
```

모놀리식에서 주문 서비스를 호출하는 경로에서는 Authorization 헤더를 전달하지 않으면 주문 서비스에서 401이 발생한다. 즉, 인증을 서비스마다 각각 수행하면 추가 HTTP 호출과 헤더 전달 코드가 필요해진다.

이후 Gateway로 인증과 인가를 이전하였다. 모놀리식은 로그인 및 JWT 발급을 담당하고, Gateway가 JWT를 검증하여 회원 ID를 X-User-Id 헤더에 넣는다. 주문 서비스는 이 값을 사용한다.

```mermaid
flowchart LR
    C[Client] --> G[Gateway: JWT 인증 및 인가]
    G -->|X-User-Id| O1[Order Service 1]
    G -->|X-User-Id| O2[Order Service 2]
    G --> M[Shop Monolith: 회원 및 상품]
    M -->|내부 호출| O1
    O1 --> D[(Order DB)]
    O2 --> D
    M --> S[(Shop DB)]
    E[Eureka] -. 인스턴스 목록 .-> G
    E -. 등록·조회 .-> M
    E -. 등록·조회 .-> O1
    E -. 등록·조회 .-> O2
```

외부에서 X-User-Id를 임의로 보내더라도 Gateway가 기존 헤더를 삭제하고 검증된 회원 ID로 다시 설정한다. 주문 생성에서는 요청 JSON의 memberId가 아닌 해당 인증 헤더 값을 주문 데이터에 사용한다.

Gateway가 인증을 중앙화해도 다른 경로로 내부 서비스에 접근할 수 있다면 신뢰할 수 없는 헤더를 사용할 위험이 있다. 따라서 포트 차단과 내부 접근 정책이 함께 필요하다. 이번 실습의 IP 화이트리스트는 단순 시연용이며, 실제 운영에서는 서비스 간 인증(mTLS 등), 네트워크 정책과 자원별 인가를 추가로 고려해야 한다.

### 5. Docker 호스트 포트와 내부 서비스 접근 제한

기존 compose.yaml의 ports: ["8080:8080"]은 호스트의 8080 포트를 모놀리식 컨테이너 내부의 8080으로 매핑하는 설정이다. 포트 매핑을 삭제해도 컨테이너 내부의 애플리케이션 포트는 유지된다.

| 요청 경로 | 변경 후 |
|---|---|
| PC → localhost:8080 | 연결 실패 |
| PC → localhost:8000 → Monolith | 정상 접근 |
| Order Service → Monolith | Docker 내부 네트워크에서 접근 가능 |
| Eureka에 등록되지 않은 컨테이너 → Monolith | InternalOnlyFilter에서 403 |

서비스별 application.yml의 registry-refresh-single-vip-address는 자신의 서비스 이름이 아니라 조회하려는 상대 서비스 이름을 지정한다. 모놀리식에서는 order-service, 주문 서비스에서는 shop-monolith을 조회하도록 되어 있었으나, 전체 등록 목록을 사용하는 화이트리스트를 구현하기 위해 두 설정을 삭제했다.

### 6. 응답 크기 및 응답 시간 제한

RequestSize 필터를 통해 1KB를 초과하는 요청을 413으로 제한한다. 과도한 요청 크기로 서버 자원이 낭비되는 일을 줄일 수 있다.

기존 Gateway의 전체 응답 제한은 5초였지만, order-route의 metadata.response-timeout을 3000ms로 지정하여 해당 라우트만 3초로 변경했다. order-v1-route는 별도의 라우트이므로 기존 5초 설정을 유지한다.

503과 504는 모두 서비스 이용에 문제가 있음을 뜻하지만 원인이 다르다.

| HTTP 상태 | 의미 |
|---|---|
| 503 Service Unavailable | 사용할 수 있는 서비스 인스턴스를 찾지 못했거나 일시적으로 서비스 제공이 불가능 |
| 504 Gateway Timeout | Gateway가 정해진 시간 안에 대상 서비스의 응답을 받지 못함 |

재기동 직후에는 Docker 컨테이너가 Up이어도 Eureka 등록 정보와 Gateway의 조회 목록이 갱신되기 전일 수 있다. 정확한 원인은 로그를 확인해야 한다.

### 7. Rate Limiting — 회원별 요청 횟수 제한

10초 동안 같은 회원이 주문 라우트에 최대 3회 요청할 수 있게 했다. Gateway가 생성한 X-User-Id를 KeyResolver의 키로 사용한다.

MemoryRateLimiter는 routeId와 회원 번호를 조합한 키별로 ConcurrentHashMap에 시작 시간과 요청 횟수를 기록한다. 첫 요청부터 10초가 지나면 카운트를 초기화하는 Fixed Window 방식이다.

| 요청 | 응답 | 남은 횟수 |
|---:|---|---:|
| 1 | 200 | 2 |
| 2 | 200 | 1 |
| 3 | 200 | 0 |
| 4 이상 | 429 | 0 |
| 10초 경과 후 첫 요청 | 200 | 2 |

초과 요청은 카운트에 반영되지만 처음 시작한 시간은 바뀌지 않는다. 11초를 기다린 뒤 다시 요청하여 제한이 초기화되는 것을 확인했다.

현재 카운트는 Gateway 인스턴스의 메모리에 저장된다. Gateway 재시작 시 초기화되며 여러 Gateway 인스턴스 사이에서 공유되지 않는다. 서비스 확장 시 Redis 등 공유 저장소, 만료 데이터 정리와 고정 시간 구간의 경계 문제를 고려해야 한다. 현재 실습에서는 기본 order-route에만 제한을 적용하였다.

### 8. Caffeine을 활용한 Gateway 응답 캐싱

상품 목록과 상품 상세처럼 자주 조회되는 응답을 Gateway가 30초간 저장한다. 같은 상품 조회가 들어오면 기존 응답을 활용할 수 있어 모놀리식의 요청 처리 부담을 줄일 수 있다.

전역 캐시는 비활성화하고 GET /products/** 상품 전용 라우트에만 캐시를 활성화했다. 인증된 주문 조회 응답까지 무분별하게 공유 캐싱하지 않도록 범위를 제한한다.

캐싱에는 데이터 최신성과 성능이라는 trade-off가 있다. 주문 직후 실제 재고가 감소했더라도 이전 캐시가 남아 있는 동안에는 이전 재고 수량이 화면에 표시될 수 있다. 주문 생성 시 정상 재고 검사는 실제 서비스와 DB의 데이터를 기준으로 수행해야 한다.

## 오늘 직접 작성한 코드 및 설정

### 1. 프로젝트 및 실행 환경

| 항목 | 버전 또는 설정 |
|---|---|
| Java | 21 (Gradle toolchain) |
| Spring Boot | 4.1.3 |
| Spring Cloud BOM | 2025.1.3 |
| JJWT | 0.13.0 |
| Gateway | Spring Cloud Gateway Server WebFlux |
| DB | MariaDB 11.8 |
| Service Discovery | Eureka |
| 실행 방식 | Docker Compose |
| 실습 터미널 | Windows CMD |

Day 4의 서비스 디스커버리 구성을 이어받았다. 주문 서비스는 기본 2개 인스턴스를 사용하는 Compose 구성이다.

### 2. 직접 작성하거나 변경한 주요 파일

```text
day05-start/
├─ discovery-service/
├─ gateway-service/
│  ├─ build.gradle
│  └─ src/main/
│     ├─ java/com/example/shop/gateway/
│     │  ├─ filter/
│     │  │  ├─ RequestIdFilter.java
│     │  │  ├─ LoggingFilter.java
│     │  │  ├─ JwtAuthenticationFilter.java
│     │  │  └─ OwnerCheckFilter.java
│     │  └─ ratelimit/
│     │     ├─ MemberKeyResolver.java
│     │     └─ MemoryRateLimiter.java
│     └─ resources/application.yml
├─ shop-monolith/
│  ├─ build.gradle
│  └─ src/main/java/com/example/shop/
│     ├─ common/
│     │  ├─ UnauthorizedException.java
│     │  ├─ GlobalExceptionHandler.java
│     │  └─ InternalOnlyFilter.java
│     ├─ member/
│     │  ├─ controller/MemberController.java
│     │  ├─ dto/LoginRequest.java
│     │  ├─ dto/LoginResponse.java
│     │  ├─ repository/MemberRepository.java
│     │  └─ service/
│     │     ├─ MemberService.java
│     │     └─ JwtProvider.java
│     └─ client/OrderClient.java
├─ order-service/
│  └─ src/main/java/com/example/shop/
│     ├─ common/InternalOnlyFilter.java
│     ├─ client/MemberClient.java
│     └─ order/
│        ├─ controller/OrderController.java
│        └─ dto/OrderRequest.java
├─ infra/compose.yaml
└─ scripts/big-order.json
```

두 서비스의 application.yml도 수정하였다. A-2와 A-3에서 만든 AuthInterceptor, WebConfig 및 임시 /members/me API는 A-5에서 제거했으므로 위 최종 구조에는 포함하지 않았다.

### 3. Gradle 의존성

```groovy
// gateway-service: Lombok
compileOnly 'org.projectlombok:lombok'
annotationProcessor 'org.projectlombok:lombok'

// shop-monolith, gateway-service: JWT
implementation 'io.jsonwebtoken:jjwt-api:0.13.0'
runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.13.0'
runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.13.0'

// gateway-service: 캐싱
implementation 'org.springframework.boot:spring-boot-starter-cache'
implementation 'com.github.ben-manes.caffeine:caffeine'
```

### 4. 전역 필터 구현 (A-1)

RequestIdFilter 핵심 코드:

```java
String requestId = UUID.randomUUID().toString();

var request = exchange.getRequest().mutate()
        .headers(headers -> headers.set("X-Request-Id", requestId))
        .build();

exchange.getResponse().getHeaders()
        .set("X-Request-Id", requestId);

return chain.filter(exchange.mutate().request(request).build());
```

요청·응답에 동일한 ID를 넣는다. getOrder()는 -3이다.

LoggingFilter 핵심 코드:

```java
long startTime = System.currentTimeMillis();
String method = exchange.getRequest().getMethod().name();
String path = exchange.getRequest().getURI().getPath();
String requestId = exchange.getRequest().getHeaders()
        .getFirst("X-Request-Id");

log.info("[REQUEST] requestId={} {} {}",
        requestId, method, path);

return chain.filter(exchange).doFinally(signal -> {
    long duration = System.currentTimeMillis() - startTime;
    log.info("[RESPONSE] requestId={} status={} duration={}ms",
            requestId, exchange.getResponse().getStatusCode(), duration);
});
```

getOrder()는 -2이다. doFinally()는 반응형 처리 흐름이 종료될 때 실행된다.

### 5. 로그인 및 JWT 발급 (A-2)

```java
// LoginRequest
public record LoginRequest(
        @NotBlank @Email String email,
        @NotBlank String password) {}

// LoginResponse
public record LoginResponse(String accessToken) {}

// MemberRepository
Optional<Member> findByEmail(String email);
```

MemberService.login():

```java
@Transactional(readOnly = true)
public LoginResponse login(LoginRequest req) {
    Member member = memberRepository.findByEmail(req.email())
            .orElseThrow(() -> new UnauthorizedException(
                    "이메일 또는 비밀번호가 올바르지 않습니다"));

    if (!passwordEncoder.matches(req.password(), member.getPassword())) {
        throw new UnauthorizedException(
                "이메일 또는 비밀번호가 올바르지 않습니다");
    }

    String accessToken = jwtProvider.generateToken(member.getId());
    return new LoginResponse(accessToken);
}
```

JwtProvider.generateToken():

```java
public String generateToken(Long memberId) {
    Instant now = Instant.now();

    return Jwts.builder()
            .subject(memberId.toString())
            .issuedAt(Date.from(now))
            .expiration(Date.from(now.plusSeconds(expirationMinutes * 60)))
            .signWith(key)
            .compact();
}
```

키는 Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8))로 생성한다. 모놀리식과 Gateway에 동일한 키를 설정하였다. 실습용 기본 키의 실제 문자열은 이 기록에 적지 않았다. 아래는 운영 시 환경 변수 주입을 나타내는 예시이다.

```yaml
jwt:
  secret: ${JWT_SECRET}
  expiration-minutes: 60
```

MemberController에는 POST /members/login을 추가하고 UnauthorizedException을 GlobalExceptionHandler에서 401 및 JSON 메시지로 변환하도록 구성하였다.

### 6. 서비스 간 인증 실험 (A-2, A-3)

모놀리식의 JwtProvider에 일시적으로 verifyBearer()를 추가하고 AuthInterceptor 및 WebConfig에 등록하였다. /members/{id}/orders 경로에서 토큰의 subject와 경로 회원 ID를 비교하였다.

그 뒤 GET /members/me를 추가하여 주문 서비스가 모놀리식에 토큰 검증을 요청할 수 있도록 변경하였다.

```java
// A-3에서 임시로 작성한 MemberClient.me()
public MemberDetail me(String authorization) {
    return restClient.get()
            .uri("/members/me")
            .header("Authorization", authorization)
            .retrieve()
            .body(MemberDetail.class);
}
```

주문 서비스의 AuthInterceptor는 회원 정보를 기준으로 query parameter의 memberId를 비교하였다. 모놀리식의 Controller → Service → OrderClient 과정에도 Authorization 헤더 전달을 추가하였다.

A-5에서 두 서비스의 AuthInterceptor와 WebConfig, MemberClient.me(), 모놀리식의 /members/me 및 verifyBearer()를 삭제하였다. OrderClient.findByMember()도 다시 토큰을 전달하지 않는 형태로 되돌렸다.

### 7. Gateway 인증 및 인가 (A-4)

JwtAuthenticationFilter의 핵심 처리 흐름:

```java
var request = exchange.getRequest().mutate()
        .headers(headers -> headers.remove("X-User-Id"))
        .build();

String memberId = Jwts.parser()
        .verifyWith(key)
        .build()
        .parseSignedClaims(authorization.substring(7))
        .getPayload()
        .getSubject();

Long userId = Long.valueOf(memberId);

var authenticatedRequest = request.mutate()
        .headers(headers ->
                headers.set("X-User-Id", userId.toString()))
        .build();
```

회원 가입, 로그인, GET 상품 조회, OPTIONS는 공개 경로로 처리한다. 그 외 라우팅 요청에 토큰이 누락되거나 JWT 검증에 실패하면 401을 반환한다.

OwnerCheckFilter에서는 /members/{id}/orders의 경로 ID와 /orders, /v1/orders의 memberId 쿼리 값을 검사한다. 인증된 ID와 다르면 403 JSON 응답을 반환하며 오류 본문에 requestId도 포함한다. CORS 사전 요청에 대한 OPTIONS 허용 코드를 추가하였다.

### 8. 주문 서비스의 인증 헤더 사용 (A-5)

OrderRequest의 memberId는 기존 클라이언트와 호환되도록 필드로 남겨 두되, @NotNull을 제거하였다.

```java
public record OrderRequest(
        Long memberId,
        @NotNull Long productId,
        @Min(1) int quantity) {}
```

OrderController.create()에서 @RequestHeader("X-User-Id") Long userId를 받고 다음과 같이 주문 요청을 재구성했다.

```java
OrderRequest authenticatedRequest = new OrderRequest(
        userId,
        req.productId(),
        req.quantity());

return orderService.create(authenticatedRequest);
```

요청 본문의 회원 ID가 아니라 Gateway가 검증한 회원 ID가 사용된다. 주문 생성 로그에는 X-Request-Id, userId 및 인스턴스 정보를 기록하도록 변경하였다.

### 9. 내부 접근 제한 (B-1, B-3)

infra/compose.yaml의 shop-monolith 서비스에서 ports: ["8080:8080"]를 제거하였다.

두 백엔드 서비스의 common 패키지에 InternalOnlyFilter를 추가했다. OncePerRequestFilter의 핵심 부분은 다음과 같다.

```java
String remoteIp = request.getRemoteAddr();

boolean allowed = discoveryClient.getServices()
        .stream()
        .flatMap(service ->
                discoveryClient.getInstances(service).stream())
        .anyMatch(instance ->
                instance.getHost().equals(remoteIp));

if (!allowed) {
    response.setStatus(403);
    response.setContentType("application/json;charset=UTF-8");
    response.getWriter().write(
            "{\"message\":\"허용되지 않은 접근입니다\"}");
    return;
}

filterChain.doFilter(request, response);
```

설정에서 registry-refresh-single-vip-address를 삭제하여 전체 서비스 목록을 조회하도록 변경하였다.

### 10. 최종 Gateway 라우트·필터 설정 (C-1~4)

아래는 최종 Gateway application.yml의 핵심 부분이다. 기존 Eureka, JWT, CORS 및 관리 엔드포인트 설정은 유지한다.

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          httpclient:
            connect-timeout: 2000
            response-timeout: 5s
          filter:
            local-response-cache:
              enabled: true
          global-filter:
            local-response-cache:
              enabled: false
          default-filters:
            - AddResponseHeader=X-Gateway, gateway-service
            - SecureHeaders
            - name: RequestSize
              args:
                maxSize: 1KB
          routes:
            - id: order-route
              uri: lb://order-service
              predicates:
                - Path=/orders/**
              filters:
                - AddRequestHeader=X-From-Gateway, true
                - name: RequestRateLimiter
                  args:
                    rate-limiter: "#{@memoryRateLimiter}"
                    key-resolver: "#{@memberKeyResolver}"
              metadata:
                response-timeout: 3000

            - id: order-v1-route
              uri: lb://order-service
              predicates:
                - Path=/v1/orders/**
              filters:
                - RewritePath=/v1/?(?<segment>.*), /$\{segment}
                - AddRequestHeader=X-From-Gateway, true

            - id: product-route
              uri: lb://shop-monolith
              predicates:
                - Path=/products/**
                - Method=GET
              filters:
                - LocalResponseCache=30s,10MB

            - id: monolith-route
              uri: lb://shop-monolith
              order: 1
              predicates:
                - Path=/**
```

YAML의 filter, global-filter, default-filters 및 routes는 webflux의 직접 하위 항목이다. product-route는 monolith-route의 넓은 Path=/**보다 우선 적용된다.

### 11. MemberKeyResolver 및 MemoryRateLimiter (C-3)

```java
@Override
public Mono<String> resolve(ServerWebExchange exchange) {
    String userId = exchange.getRequest()
            .getHeaders().getFirst("X-User-Id");

    return Mono.justOrEmpty(userId);
}
```

```java
private static final int LIMIT = 3;
private static final long WINDOW_MILLIS = 10000;

private final Map<String, Window> counters =
        new ConcurrentHashMap<>();

private record Window(long startTime, int count) {}

@Override
public Mono<Response> isAllowed(String routeId, String id) {
    String key = routeId + ":" + id;
    long now = System.currentTimeMillis();

    Window window = counters.compute(key, (k, previous) -> {
        if (previous == null
                || now - previous.startTime() >= WINDOW_MILLIS) {
            return new Window(now, 1);
        }

        return new Window(
                previous.startTime(),
                previous.count() + 1);
    });

    boolean allowed = window.count() <= LIMIT;
    int remaining = Math.max(0, LIMIT - window.count());

    return Mono.just(new Response(
            allowed,
            Map.of("X-RateLimit-Remaining", String.valueOf(remaining))));
}
```

MemoryRateLimiter는 RateLimiter<Object>를 구현하고 getConfig(), getConfigClass(), newConfig()도 구현하였다. ConcurrentHashMap.compute()를 이용하여 키별 카운트 갱신을 원자적으로 수행한다.

## 주요 실행 명령 (Windows CMD)

```cmd
REM Day 5 시작 디렉터리에서 작업
cd /d "C:\Users\user\LG CNS AM CAMP\CNS7th_Back\msa\day05-start"

REM 전체 서비스 빌드 및 실행
discovery-service\gradlew.bat -p discovery-service bootJar
gateway-service\gradlew.bat -p gateway-service bootJar
shop-monolith\gradlew.bat -p shop-monolith bootJar
order-service\gradlew.bat -p order-service bootJar
docker compose -f infra/compose.yaml up -d --build
docker compose -f infra/compose.yaml ps -a

REM Gateway 변경만 재실행
gateway-service\gradlew.bat -p gateway-service bootJar
docker compose -f infra/compose.yaml up -d --build gateway-service

REM 두 백엔드 서비스 변경만 재실행
shop-monolith\gradlew.bat -p shop-monolith bootJar
order-service\gradlew.bat -p order-service bootJar
docker compose -f infra/compose.yaml up -d --build shop-monolith order-service

REM 로그인 (실습용 초기 계정)
curl -i -X POST http://localhost:8000/members/login -H "Content-Type: application/json" -d "{\"email\":\"user@example.com\",\"password\":\"password1234\"}"
REM 발급된 토큰의 값만 환경 변수로 저장
set "TOKEN=발급받은_JWT"

REM 헤더만 확인하여 대량 주문 응답 출력 생략
curl -sS -D - -o NUL "http://localhost:8000/orders?memberId=1" -H "Authorization: Bearer %TOKEN%"

REM 토큰 없이 조회 및 타인 주문 조회
curl -i "http://localhost:8000/orders?memberId=1"
curl -i "http://localhost:8000/orders?memberId=2" -H "Authorization: Bearer %TOKEN%"

REM 외부 X-User-Id 조작이 무시되는지 확인
curl -i "http://localhost:8000/orders?memberId=2" -H "Authorization: Bearer %TOKEN%" -H "X-User-Id: 2"

REM 모놀리식 포트 매핑 제거 후 접속 확인
curl -i http://localhost:8080/products
curl -i http://localhost:8000/products

REM Eureka 미등록 컨테이너의 직접 접근 차단 확인
docker compose -f infra/compose.yaml exec -T frontend wget -S -O - http://shop-monolith:8080/products

REM 2040바이트 요청을 전송하는 크기 제한 테스트
curl -i -X POST http://localhost:8000/orders -H "Content-Type: application/json" -H "Authorization: Bearer %TOKEN%" --data-binary "@scripts/big-order.json"

REM Rate Limiting 검증
for /L %i in (1,1,5) do @curl -sS -D - -o NUL "http://localhost:8000/orders?memberId=1" -H "Authorization: Bearer %TOKEN%"
timeout /t 11 /nobreak

REM 캐싱 검증
curl -i http://localhost:8000/products/1
curl -i -X POST http://localhost:8000/orders -H "Content-Type: application/json" -H "Authorization: Bearer %TOKEN%" -d "{\"memberId\":1,\"productId\":1,\"quantity\":1}"
curl -sS http://localhost:8000/products/1
timeout /t 31 /nobreak
curl -sS http://localhost:8000/products/1

REM 실습 종료 (DB 볼륨 유지)
docker compose -f infra/compose.yaml down
docker ps
```

CMD에서 직접 실행하는 반복문은 %i, 배치 파일 안에서는 %%i를 사용한다. JWT 토큰은 만료될 수 있어 필요할 때 재로그인하였다. 실제 발급된 토큰 문자열은 기록하지 않았다. 종료 시 down -v를 사용하면 DB 볼륨이 삭제될 수 있으므로 단순 down으로 종료하도록 하였다. 내역상 종료 명령은 안내했으나 최종 docker ps 출력은 공유되지 않았다.

## 실습 결과 분석

### 1. 인증 및 서비스 통신

| 항목 | 확인된 결과 |
|---|---|
| A-1 요청·응답 ID 및 로그 | 요청 ID 동일, 정상 로그 출력 확인 |
| A-2 로그인 및 비밀번호 검증 | 정상 로그인 토큰 발급, 테스트 완료 보고 |
| A-2 토큰 없이 주문 조회 | 최초 503 이후 401 |
| A-2 타인 주문 조회 | 403 |
| A-2 변조 토큰 | 401 |
| A-3 /members/me | 최초 401, 토큰 갱신 후 200 |
| A-3 주문 서비스 토큰 없는 요청 | 401 |
| A-3 본인 주문 조회 | 최초 504, 재시도 후 200 |
| A-3 타인 주문 조회 | 403 |
| A-3 모놀리식 경유 주문 조회 | 최초 504, 재시도 후 200 |
| A-4 Gateway 인증·인가 | 토큰 누락·무효, 타인 접근 및 X-User-Id 조작 차단; 테스트 모두 예상 결과로 확인 |
| A-5 중복 인증 제거 | 빌드 오류 해결 후 통합 검증 절차 진행; 주문 생성의 개별 응답 JSON은 공유되지 않음 |

### 2. 접근 제어 및 Gateway 정책

| 실습 | 결과 |
|---|---|
| B-1 호스트 포트 차단 | localhost:8080 연결 실패, Gateway 상품 조회 200 확인 |
| B-3 내부 IP 화이트리스트 | Gateway 정상 접근 및 미등록 frontend 컨테이너 접근 차단(403) 확인 |
| C-1 보안 헤더·1KB 제한 | 설정 및 검증 절차 진행 후 다음 단계로 이동 (개별 헤더 및 413 응답 원문은 공유되지 않음) |
| C-2 3초 응답 제한 | 주문 조회에 4초 지연을 임시로 추가해 504 확인. 지연 코드 제거 |
| C-3 10초 3회 제한 | 반복 요청에서 429 확인, 11초 대기 후 200 복구 및 재시험 성공 |
| C-4 30초 캐싱 | Cache-Control: max-age=30 확인, 실제 재고 변화로 검증 성공 |

### 3. C-4 캐시 최종 실험 — 실제 측정값

초기에는 재조회 시 재고가 2개 감소하여 재조회 시간 및 기존 캐시 유효 여부가 불명확했다. 수치를 정확히 비교하기 위해 기존 캐시가 만료되도록 31초를 기다린 후 상품 1개를 주문하는 실험을 다시 진행했다.

| 확인 시점 | 실제 재고 응답 | 해석 |
|---|---:|---|
| 주문 전 | 998,639 | 기존 상품 재고 |
| 주문 직후 | 998,639 | 캐시된 기존 응답 유지 |
| 31초 후 | 998,638 | 캐시 만료 후 최신 재고 반영 |

주문 전과 주문 직후 조회 결과가 동일하며 31초 후 정확히 1개 감소하였다. 이를 통해 GET 상품 응답이 30초 동안 캐싱되어 기존 재고를 보여 주고, 캐시가 만료된 뒤 실제 최신 재고가 반영되는 것을 확인하였다.

### 4. HTTP 상태 코드 정리

| 상태 코드 | 의미 | 오늘 실습에서의 예시 |
|---|---|---|
| 200 | OK | 상품·본인 주문 조회 |
| 201 | Created | 회원 가입·주문 생성의 정상 응답 |
| 401 | Unauthorized | 토큰 없음·만료·잘못된 토큰 |
| 403 | Forbidden | 타인 주문 조회, 미등록 서비스의 내부 직접 접근 |
| 413 | Payload Too Large | 1KB 요청 제한의 예상 차단 결과 |
| 429 | Too Many Requests | 10초에 3회 초과 요청 |
| 503 | Service Unavailable | 서비스 재실행 직후 일시적 접근 불가 관찰 |
| 504 | Gateway Timeout | 일시적 응답 지연 및 3초 타임아웃 실험 |

## 어려웠던 점 & 해결 과정

| 문제 | 시도 및 해결 과정 | 배운 점 |
|---|---|---|
| 서비스 재실행 직후 503 발생 | 다시 요청하여 401 또는 다른 정상 응답 확인. 컨테이너 상태·로그·Eureka 등록을 확인하는 진단 방법 학습 | 컨테이너 Up과 서비스 등록·요청 처리 준비 완료는 다르다. 당시 503의 구체적 원인은 로그로 확정하지 않았다. |
| A-3 주문 목록 조회에서 504 발생 | 재시도 후 200 확인. 추가 서비스 간 JWT 검증 호출로 요청 경로가 길어진 점과 5초 타임아웃을 고려 | 504가 발생해도 곧바로 코드 문제라고 단정하지 않는다. 당시 지연 원인은 측정을 통해 확정하지 않았다. |
| JWT 토큰을 사용했는데 401 발생 | 토큰이 CMD 환경 변수에 있는지 확인하고 다시 로그인하여 토큰을 갱신, 정상 응답 확인 | JWT 유효 시간은 60분이었다. 오래 진행하는 실습에서는 만료 여부를 고려해야 하며, 서버가 만료 원인을 직접 출력한 것은 아니므로 정확한 실패 원인은 확정하지 않았다. |
| 주문 내역 JSON이 매우 길게 출력되어 확인 어려움 | curl -sS -D - -o NUL로 응답 본문을 버리고 HTTP 헤더만 출력 | 테스트 목적에 필요한 정보만 확인하는 것이 효율적이다. |
| JwtProvider.java의 illegal start of type | verifyBearer() 삭제 과정에서 try-catch 블록이 남아 발생. 생성자와 generateToken()만 남기도록 파일을 정리하고 재빌드 | 메서드 삭제 시 중괄호 범위와 불필요한 코드를 함께 확인한다. |
| OrderController.java의 unreachable statement | 일시적 4초 지연 코드를 return 뒤에 배치한 문제 확인. 메서드 앞부분으로 이동 후 빌드 성공 | return 이후의 코드는 실행될 수 없다. 흐름 제어와 반환 위치를 이해해야 한다. |
| 타임아웃 테스트의 첫 응답이 503 | 컨테이너 재실행 이후 잠시 대기하고 다시 실행해 504 확인 | 대상 서비스 접근 불가와 응답 시간 제한 실패를 구분한다. |
| Rate Limiting 연속 테스트에서 모두 429 | 같은 회원과 구간에서 요청을 반복했기 때문에 제한이 계속 적용됨. timeout /t 11 /nobreak 후 재실행하여 초기화 확인 | 요청 제한 상태는 여러 curl 실행 사이에도 Gateway 메모리에 남아 있다. |
| 캐시 설정의 YAML 계층 위치 혼동 | 실제 파일에서 filter 및 global-filter가 monolith-route 내부에 잘못 들어간 것으로 확인. webflux 하위로 이동하고 product-route 및 누락된 Rate Limiter와 요청 ID 노출 설정을 보완 | YAML은 같은 이름이어도 계층과 들여쓰기에 따라 전혀 다른 설정이 된다. |
| 상품 재고가 처음 재조회에서 2개 감소 | 재고 기준 시점이 불명확하여 단일 주문 및 31초 전·후 조회를 다시 진행. 최종 998639 → 998639 → 998638 확인 | 캐시 검증은 기준 값을 새로 읽은 후 변경 작업을 한 번만 수행하고 시간을 통제해야 한다. |

## 내일 계획 & 아직 모르는 것

- GlobalFilter, HandlerInterceptor, OncePerRequestFilter의 차이와 각각 실행되는 위치를 코드로 다시 복습하기.
- JWT 만료·갱신·비밀 키 관리 방식, Refresh Token 및 서비스 간 보안 인증 방식 학습하기.
- Gateway에서 인증뿐 아니라 각 API의 세부 권한(상품 변경 및 내부 API 접근 등)을 어떻게 제한할지 알아보기.
- 서비스 재기동 직후의 503/504를 Eureka 등록 로그와 응답 시간 측정으로 추가 분석하기.
- 다중 Gateway 환경에서 Redis를 이용한 공유 Rate Limiter와 만료 키 정리 전략을 복습하기.
- order-v1-route에도 일관된 요청 제한·타임아웃을 적용해야 하는 상황과 라우트 단위 정책을 확인하기.
- 캐싱의 무효화 전략, 데이터 정합성, TTL과 실제 재고 검사 시점의 관계를 공부하기.
- IP 화이트리스트만으로는 서비스의 신원을 강하게 인증할 수 없다는 한계를 기억하고 실제 운영 보안 방식과 구분하기.

### 오늘의 한 줄 정리

API Gateway에 인증·인가 및 공통 정책을 모으면 서비스의 중복 코드를 줄일 수 있지만, 내부 직접 접근 제한, 분산 환경의 요청 제한, 캐시의 최신성 문제 등도 함께 고려해야 한다.

### 참고 자료

- 교육 제공 day05-start/README.md, gateway/filter/README.md, gateway/ratelimit/README.md, requests.http, infra/compose.yaml
- 직접 작성한 Java, Gradle, application.yml 및 CMD 검증 결과
- 이전 TIL: 2026-12-29_TIL_MSA_Day4_Eureka.md

