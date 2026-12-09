# [Backend Day 17] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.09 (수) | 과목: 백엔드 — Spring Boot / Spring Security

## 오늘 학습한 주제
- Spring Security / JWT 인증 및 검증, Web Security·Method Security와 보안 AUDIT 로그

## 오늘 배운 것 — 나만의 언어로 설명

### 1. JWT(JSON Web Token)란?

JWT는 쉽게 말하면 **로그인한 사용자에 관한 정보를 담고, 서버가 서명을 통해 위변조 여부를 확인할 수 있는 토큰**이다.

로그인할 때마다 아이디와 비밀번호를 모든 API에 보내는 대신, 처음 로그인에 성공하면 서버에서 토큰을 발급받고 이후 요청에는 그 토큰을 전달한다.

- 인증(Authentication): 요청한 사용자가 누구인지 확인하는 과정.
- 인가(Authorization): 확인된 사용자가 해당 기능을 사용할 권한이 있는지 판단하는 과정.

이번 프로젝트는 `SessionCreationPolicy.STATELESS`를 설정해 HTTP 세션에 인증 상태를 저장하지 않고, 보호된 API 요청마다 JWT를 확인하는 방식으로 구성되어 있다.

#### JWT의 구조

```text
Header.Payload.Signature
```

| 구성 | 의미 | 이번 프로젝트의 내용 |
| --- | --- | --- |
| Header | 토큰 유형 및 서명 알고리즘 정보 | HS256 |
| Payload | 사용자 및 토큰 관련 정보(Claim) | sub, iat, exp |
| Signature | Header와 Payload가 변경되지 않았는지 검증하는 서명 | 비밀 키를 사용하는 HMAC-SHA256 |

Payload의 예시(설명용 가상 데이터):

```json
{
  "sub": "student@example.com",
  "iat": 1796803200,
  "exp": 1796806800
}
```

- `sub`(Subject): 토큰의 주체. 이 프로젝트에서는 사용자의 이메일.
- `iat`(Issued At): 토큰 발급 시각.
- `exp`(Expiration Time): 토큰 만료 시각. 위 숫자들은 초 단위 Unix 시간 예시이다.

**중요: 이번 프로젝트의 서명된 JWT는 Payload를 암호화하지 않는다.**

Header와 Payload는 Base64URL로 인코딩되므로 토큰을 가진 사람은 비밀 키 없이도 내용을 읽을 수 있다. Base64URL은 데이터를 표현하는 형식을 바꾸는 것이지, 데이터를 숨기는 암호화가 아니다.

| 구분 | 목적 | 원래 내용을 읽을 수 있는가? |
| --- | --- | --- |
| 인코딩 | 데이터 표현 형식 변경 | 비밀 키 없이 복원 가능 |
| 암호화 | 데이터의 기밀성 보호 | 복호화 키가 있어야 읽을 수 있음 |
| 서명 | 데이터 위변조 및 신뢰성 검증 | 내용을 숨기지 않음 |

따라서 비밀번호, 주민등록번호, 서명 비밀 키 등 민감한 정보는 Payload에 넣지 않아야 한다. 토큰 자체도 인증 수단이므로 외부에 노출되지 않도록 관리해야 한다.

### 2. JWT의 발급 및 검증 과정

#### 2-1. 로그인과 토큰 발급

```text
클라이언트
    │ POST /api/userinfos/login (이메일, 비밀번호)
    ▼
UserInfoController
    │ AuthenticationManager.authenticate(...)
    ▼
사용자 조회 및 비밀번호 검증
    │ 인증 성공
    ▼
JwtService.generateToken(...)
    │ 사용자 이메일 + 발급 시간 + 만료 시간 + 서명
    ▼
AuthResponse 반환
    │ accessToken, tokenType, expiresIn, email, name, roles
    ▼
클라이언트
```

`UserInfoController`에서 `AuthenticationManager`를 통해 로그인 정보를 확인한다. 인증에 성공해야 `JwtService`가 토큰을 발급한다.

`AuthResponse`는 토큰뿐 아니라 만료 시간(초), 사용자 정보, 화면 구성에 필요한 권한 목록도 반환한다. 현재 설정의 액세스 토큰 만료 시간은 3600초(60분)이다.

#### 2-2. 로그인 이후 API 요청

```http
GET /api/students HTTP/1.1
Authorization: Bearer <발급받은 JWT>
```

```text
클라이언트 요청
    ▼
JwtAuthenticationFilter
    ├─ Authorization 헤더에서 Bearer 토큰 추출
    ├─ JwtService.extractUsername(): 서명 검증 및 사용자 이메일 추출
    ├─ UserInfoUserDetailsService: DB에서 사용자 정보 조회
    ├─ JwtService.validateToken(): 사용자 일치 및 만료 여부 확인
    └─ 성공 시 SecurityContextHolder에 Authentication 저장
    ▼
Web Security: URL 접근 규칙 검사
    ▼
DispatcherServlet
    ▼
Method Security: @PreAuthorize 권한 검사
    ▼
Controller 메서드 실행
    ▼
응답 반환
```

`SecurityContextHolder`는 쉽게 말하면 **현재 요청을 처리하는 동안 Spring Security가 인증된 사용자 정보를 참조할 수 있도록 보관하는 공간**이다.

이 프로젝트의 `JwtAuthenticationFilter`는 토큰이 만료되었거나 서명이 잘못되었거나 사용자가 존재하지 않으면 인증 정보를 설정하지 않고 필터 체인을 계속 진행한다. 보호된 URL에서는 이후 인가 단계가 인증되지 않은 요청을 차단하고 401 응답을 처리한다.

> 소스 코드에서 중요한 특징: JWT Payload 자체에는 `roles`가 들어 있지 않다. 토큰의 사용자 이메일을 기반으로 DB에서 `UserDetails`를 조회하고, 해당 사용자의 권한을 `Authentication` 객체에 담는다. 로그인 응답 JSON에 포함되는 `roles`와 JWT 내부의 Claim은 서로 다르다. 프론트엔드의 화면 제어와 별도로 실제 권한 판단은 서버에서 수행한다.

### 3. JWT Secret(서명 비밀 키)의 관리

Secret은 쉽게 말하면 **서명된 토큰이 신뢰할 수 있는 서버에서 만들어졌는지 확인하는 데 사용하는 비밀 열쇠**이다.

이번 프로젝트는 대칭키 방식인 HS256을 사용한다. 토큰을 만들 때와 검증할 때 같은 비밀 키를 사용한다.

```text
발급: Header + Payload + 비밀 키 → Signature 생성
검증: 전달된 토큰 + 서버의 비밀 키 → Signature 검증
```

비밀 키가 유출되면 서버가 신뢰할 수 있는 형태의 토큰을 외부에서도 만들 수 있게 된다. 이 프로젝트에서는 DB에서 실제 사용자와 권한을 조회하므로, 존재하는 사용자(관리자 포함)를 사칭할 위험이 생긴다.

단순히 Payload의 값을 수정하는 것만으로는 정상적인 서명을 유지할 수 없다. 그러나 서명 키까지 유출되면 이러한 보호 기능이 무너진다.

#### 3-1. 왜 소스 코드와 설정 파일에 실제 Secret을 넣으면 안 되는가?

소스 코드와 `application.properties`는 Git으로 관리하거나 배포 파일에 포함될 수 있다. 직접 비밀 값을 작성하면 저장소, 커밋 이력, 배포 파일 등에 남아 유출될 수 있다.

현재 프로젝트 설정:

```properties
jwt.secret=${JWT_SECRET}
jwt.access-expire-seconds=3600
jwt.allow-insecure-secret=${JWT_ALLOW_INSECURE_SECRET:true}
```

`jwt.secret`이라는 설정 항목을 두는 것 자체는 문제가 아니다. 실제 비밀 값이 아니라 `${JWT_SECRET}`이라는 환경변수 참조만 기록하는 것이 핵심이다.

`JwtService`는 `@Value("${jwt.secret}")`로 외부에서 공급된 값을 주입받는다.

#### 3-2. 약한 비밀 키를 방지하는 방법

첨부 코드의 `validateSecret()`은 다음 조건을 검사한다.

- 값이 없거나 공백인지
- UTF-8 기준 32바이트 미만인지(HS256의 최소 키 길이)
- 이미 알려진 실습용 기본값인지

`jwt.allow-insecure-secret=false`이면 약한 키가 발견되었을 때 `IllegalStateException`을 발생시켜 서버 기동을 중단한다. 이를 **Fail-closed(안전하지 않은 상태로 동작하지 않도록 차단하는 방식)**라고 한다.

현재 프로젝트의 properties에서는 환경변수가 없을 때 취약 키 허용 옵션이 `true`가 된다. 이는 실습 편의를 위한 설정이다. `true`일 때 자체 검사는 경고 후 진행하지만, JJWT 라이브러리의 최소 키 길이 검사 등으로 실제 기동은 실패할 수 있다.

운영 환경을 위한 개선 예시(현재 소스와 구분):

```properties
jwt.secret=${JWT_SECRET}
jwt.access-expire-seconds=3600
jwt.allow-insecure-secret=${JWT_ALLOW_INSECURE_SECRET:false}
```

실제 `JWT_SECRET`은 실행 환경이나 비밀 관리 시스템에서 안전하게 주입한다. 충분히 무작위인 키를 사용해야 하며, 32바이트 이상이라는 길이 조건만 만족한다고 해서 안전한 키가 되는 것은 아니다.

> 수업 핵심: HS256 JWT의 신뢰성은 Secret 관리에 크게 의존한다. 다만 실제 서비스 보안에는 HTTPS 사용, 토큰 탈취 방지, 만료 검증, 권한 검사, 키 교체 등도 필요하다.

### 4. Web Security와 Method Security의 차이

Web Security는 쉽게 말하면 **HTTP 요청이 컨트롤러에 도착하기 전에 URL과 인증 상태 등을 기준으로 접근 가능 여부를 판단하는 보안**이다.

Method Security는 쉽게 말하면 **Spring이 관리하는 특정 메서드를 호출할 때 사용자의 권한 등 세부 조건을 검사하는 보안**이다.

| 구분 | Web Security | Method Security |
| --- | --- | --- |
| 검사 대상 | HTTP 요청, URL, HTTP 메서드 등 | Controller, Service 등의 메서드 호출 |
| 실행 위치 | Spring Security 필터 체인 | Spring AOP 기반의 메서드 호출 지점 |
| 프로젝트 설정 | `SecurityConfig`, `@EnableWebSecurity` | `@EnableMethodSecurity`, `@PreAuthorize` |
| 예시 | `/api/**`는 인증 필요 | 학생 목록 조회는 `ROLE_ADMIN`만 허용 |
| 대표 예외 처리 위치 | `AuthenticationEntryPoint`, `AccessDeniedHandler` | MVC 요청 중 발생하고 Advice가 처리하는 경우 `DefaultExceptionAdvice` |

#### 4-1. Web Security — URL 접근 검사

현재 프로젝트의 `SecurityConfig`는 아래 접근 규칙을 설정한다.

- `/api/userinfos/welcome`, `/api/userinfos/new`, `/api/userinfos/login`: 인증 없이 접근 가능.
- 그 외 `/api/**`: 인증된 사용자만 접근 가능.
- 나머지 요청: `permitAll()`.

따라서 JWT 없이 `GET /api/students`에 요청하면 `DispatcherServlet`에 도착하기 전에 차단된다.

#### 4-2. Method Security — 메서드 접근 검사

`StudentController`의 클래스 단위에는 다음 조건이 설정되어 있다.

```java
@PreAuthorize("hasAnyAuthority('ROLE_USER','ROLE_ADMIN')")
```

그리고 학생 전체 목록 조회 메서드에는 다음 조건이 별도로 지정되어 있다.

```java
@PreAuthorize("hasAuthority('ROLE_ADMIN')")
```

메서드에 선언한 `@PreAuthorize`는 해당 메서드에서 클래스 수준의 조건을 대신 적용한다. 별도의 메서드 조건이 없는 경우 클래스의 조건을 적용받는다.

예를 들어 `ROLE_USER` 사용자가 유효한 JWT를 가지고 `GET /api/students`로 요청하면 Web Security의 인증 검사는 통과한다. 그러나 학생 전체 목록 조회는 관리자 권한이 필요하므로 Method Security에서 접근을 거부한다. 이때 컨트롤러 메서드 본문은 실행되지 않는다.

### 5. 보안 AUDIT 로그를 두 곳에 남겨야 하는 이유

AUDIT(감사) 로그는 쉽게 말하면 **어떤 요청에서 어떤 보안 문제가 발생했는지 나중에 확인할 수 있도록 남기는 기록**이다.

401 인증 실패가 반복되는지, 403 접근 거부가 특정 API에서 반복되는지 등을 파악할 수 있으며, 보안 사고를 조사하거나 비정상적인 접근을 발견하는 데 활용한다. 실패가 기록되었다고 해서 반드시 공격이라는 의미는 아니다.

핵심은 예외가 발생하는 위치에 따라 예외 처리 담당자가 달라진다는 것이다.

```mermaid
flowchart TD
    A[클라이언트 요청] --> B[Security Filter Chain]
    B --> C{Web Security 통과?}
    C -- 아니오 --> D[SecurityConfig의 401/403 핸들러]
    D --> E[AUDIT 로그 및 JSON 응답]
    C -- 예 --> F[DispatcherServlet]
    F --> G{PreAuthorize 권한 검사}
    G -- 권한 부족 --> H[DefaultExceptionAdvice]
    H --> I[AUDIT 로그 및 403 응답]
    G -- 통과 --> J[Controller 메서드 실행]
    J --> K[정상 응답 또는 MVC 예외 처리]
```

#### 5-1. SecurityConfig에서 처리하는 경우

Spring Security 필터 체인은 `DispatcherServlet` 이전에 실행된다. 이 단계에서 요청이 차단되면 MVC까지 요청이 전달되지 않으므로 `@RestControllerAdvice`의 예외 처리 메서드는 일반적으로 호출되지 않는다.

- `AuthenticationEntryPoint`: 인증되지 않은 사용자의 보호된 리소스 접근을 처리한다(401).
- `AccessDeniedHandler`: 웹 보안 단계에서 인증된 사용자에게 필요한 권한이 없을 때 접근 거부를 처리한다(403).

첨부 프로젝트는 두 핸들러에서 직접 `[AUDIT]` 로그를 출력하고 `writeError()`로 JSON 오류 응답을 작성한다.

#### 5-2. DefaultExceptionAdvice에서 처리하는 경우

컨트롤러의 `@PreAuthorize` 검사는 `DispatcherServlet`이 해당 메서드를 호출하려는 시점에 이루어진다. 권한이 부족하면 일반적인 호출 흐름에서 `AccessDeniedException`이 발생한다.

이번 프로젝트의 `DefaultExceptionAdvice`는 해당 예외를 `@ExceptionHandler(AccessDeniedException.class)`로 처리하고 403 응답과 감사 로그를 남긴다.

또한 로그인 API는 `permitAll()`이므로 JWT 없이도 컨트롤러까지 접근한다. 여기서 이메일 또는 비밀번호가 잘못되어 `AuthenticationManager.authenticate()`가 `AuthenticationException`을 발생시키면 Advice에서 401 응답과 감사 로그를 처리한다.

즉, 401이라고 항상 필터에서 처리하는 것도 아니고, 403이라고 항상 Advice에서 처리하는 것도 아니다. **HTTP 상태 코드가 아니라 예외가 발생한 계층과 해당 예외를 처리하는 설정을 기준으로 구분해야 한다.**

MVC에서 처리되지 않은 보안 예외가 필터 체인으로 전파되는 경우에는 Spring Security의 예외 처리기가 처리할 수도 있다. 위 설명은 첨부 프로젝트의 명시적인 Advice 설정을 기준으로 한다.

#### 5-3. 요청별 예상 결과

아래 표는 소스 코드의 보안 규칙을 바탕으로 정리한 예상 결과이며, 실제 서버를 실행해 측정한 결과는 아니다.

| 요청 상황 | 예상 상태 | 처리 위치 |
| --- | --- | --- |
| 잘못된 비밀번호로 `POST /api/userinfos/login` | 401 | DefaultExceptionAdvice |
| JWT 없이 `GET /api/students` | 401 | SecurityConfig — AuthenticationEntryPoint |
| 만료되거나 서명이 틀린 JWT로 `GET /api/students` | 401 | JwtAuthenticationFilter에서 인증 실패 → SecurityConfig |
| 일반 사용자 JWT로 `GET /api/students` | 403 | DefaultExceptionAdvice — AccessDeniedException |
| 관리자 JWT로 `GET /api/students` | 200(정상 조회 시) | StudentController |
| 일반 사용자 JWT로 `GET /api/departments` | 200(정상 조회 시) | DepartmentController |
| 인증된 사용자가 URL 자체의 권한 조건을 위반 | 403 | SecurityConfig — AccessDeniedHandler (URL별 권한 규칙 추가 시) |

현재 Web Security는 `/api/**`에 대해 인증 여부만 요구하며 관리자 전용 URL 규칙을 별도로 두지 않았다. 따라서 마지막 사례는 필터 단계의 403을 이해하기 위한 설명용 상황이다.

#### 5-4. AUDIT 로그에 남기는 내용

첨부 소스의 로그 형식은 HTTP 메서드, 요청 URI, 클라이언트 IP, 예외 메시지를 기록한다.

아래는 설명용 예상 로그이며 실제 실행 로그가 아니다.

```text
[AUDIT] 인증 실패(401) - GET /api/students from 127.0.0.1 : ...
[AUDIT] 접근 거부(403) - GET /api/students from 127.0.0.1 : ...
```

로그에는 실제 JWT, Authorization 헤더, 비밀번호, Secret 값을 남기지 않아야 한다.

추가 보안 점검 사항: 현재 `clientIp()`는 `X-Forwarded-For` 헤더의 첫 번째 IP를 사용한다. 운영에서는 신뢰할 수 있는 프록시가 이 헤더를 관리하는 환경에서만 사용해야 하며, 외부 요청이 임의로 보낸 헤더를 그대로 신뢰하면 감사 기록이 부정확해질 수 있다. 예외 메시지에 민감한 정보가 섞이지 않는지도 확인해야 한다.

## 오늘 직접 작성한 코드

> 첨부된 GitHub 프로젝트에서 오늘 학습 주제에 해당하는 핵심 코드를 발췌했다. 직접 작성 여부는 확인되지 않아 복습용 코드로 기록한다. 아래 발췌 코드는 전체 파일을 대체하는 것이 아니며, import와 일부 주변 코드는 생략했다.

기준 패키지: `src/main/java/com/inspirecamp7/myspringbootproject4/`

### 1. UserInfoController.java — 로그인 및 JWT 발급

경로: `security/controller/UserInfoController.java`

```java
@PostMapping("/login")
public ResponseEntity<AuthResponse> authenticateAndGetToken(
        @Valid @RequestBody AuthRequest authRequest) {
    Authentication authentication = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                    authRequest.getEmail(),
                    authRequest.getPassword()
            ));

    UserInfoUserDetails userDetails =
            (UserInfoUserDetails) authentication.getPrincipal();

    String token = jwtService.generateToken(userDetails.getUsername());

    return ResponseEntity.ok(AuthResponse.of(
            token,
            jwtService.getAccessExpireSeconds(),
            UserInfoResponse.from(userDetails)));
}
```

- `authenticate()`: 로그인 정보 확인.
- `getPrincipal()`: 인증된 사용자의 정보 반환.
- `generateToken()`: 인증에 성공한 사용자에 대한 JWT 생성.
- `AuthResponse.of()`: 토큰과 사용자 정보를 응답 객체로 구성.

### 2. JwtService.java — 토큰 생성과 서명 검증

경로: `security/jwt/JwtService.java`

```java
private static final SecureDigestAlgorithm<SecretKey, SecretKey> ALGORITHM =
        Jwts.SIG.HS256;

public String generateToken(String userName) {
    Date expireDate = Date.from(
            Instant.now().plusSeconds(accessExpireSeconds));

    return Jwts.builder()
            .signWith(key, ALGORITHM)
            .subject(userName)
            .issuedAt(new Date())
            .expiration(expireDate)
            .compact();
}

private Claims extractAllClaims(String token) {
    return Jwts.parser()
            .verifyWith(key)
            .build()
            .parseSignedClaims(token)
            .getPayload();
}
```

- `signWith()`: 비밀 키로 토큰 서명을 생성하도록 설정.
- `subject()`: 사용자 이메일 저장.
- `expiration()`: 만료 시각 설정.
- `compact()`: JWT 문자열 생성.
- `verifyWith()`, `parseSignedClaims()`: 서명된 JWT 검증 및 파싱. 검증 실패 또는 만료 등은 예외로 처리된다.

### 3. JwtAuthenticationFilter.java — 요청별 인증 정보 설정

경로: `security/jwt/JwtAuthenticationFilter.java`

```java
String authHeader = request.getHeader("Authorization");

if (authHeader != null && authHeader.startsWith(BEARER_PREFIX)
        && SecurityContextHolder.getContext().getAuthentication() == null) {
    String token = authHeader.substring(BEARER_PREFIX.length());
    authenticate(request, token);
}

filterChain.doFilter(request, response);
```

인증 메서드의 핵심 부분:

```java
String username = jwtService.extractUsername(token);
UserDetails userDetails = userDetailsService.loadUserByUsername(username);

if (jwtService.validateToken(token, userDetails)) {
    UsernamePasswordAuthenticationToken authToken =
            new UsernamePasswordAuthenticationToken(
                    userDetails, null, userDetails.getAuthorities());

    authToken.setDetails(
            new WebAuthenticationDetailsSource().buildDetails(request));

    SecurityContextHolder.getContext().setAuthentication(authToken);
}
```

토큰을 읽는 것만으로 인증이 끝나는 것이 아니라, 유효한 토큰과 실제 사용자 정보를 확인한 후 `Authentication` 객체를 만들어 등록해야 한다.

### 4. SecurityConfig.java — Web Security 및 감사 로그

경로: `security/config/SecurityConfig.java`

보안 필터 체인 핵심 설정:

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers(
                "/api/userinfos/welcome", "/api/userinfos/new",
                "/api/userinfos/login").permitAll()
        .requestMatchers("/api/**").authenticated()
        .anyRequest().permitAll())
.sessionManagement(session ->
        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
.addFilterBefore(jwtAuthenticationFilter,
        UsernamePasswordAuthenticationFilter.class)
.exceptionHandling(ex -> ex
        .authenticationEntryPoint(authenticationEntryPoint())
        .accessDeniedHandler(auditedAccessDeniedHandler()))
```

필터 단계의 401 및 403 처리 코드:

```java
private AuthenticationEntryPoint authenticationEntryPoint() {
    return (request, response, authException) -> {
        log.warn("[AUDIT] 인증 실패(401) - {} {} from {} : {}",
                request.getMethod(), request.getRequestURI(),
                clientIp(request), authException.getMessage());

        writeError(response, HttpServletResponse.SC_UNAUTHORIZED,
                "인증이 필요합니다 ( 유효한 토큰이 없습니다 )");
    };
}

private AccessDeniedHandler auditedAccessDeniedHandler() {
    return (request, response, accessDeniedException) -> {
        log.warn("[AUDIT] 접근 거부(403) - {} {} from {} : {}",
                request.getMethod(), request.getRequestURI(),
                clientIp(request), accessDeniedException.getMessage());

        writeError(response, HttpServletResponse.SC_FORBIDDEN,
                "접근 권한이 없습니다");
    };
}
```

`writeError()`는 HTTP 상태 코드와 JSON 응답을 설정한다. 로그 출력만 하고 끝내는 것이 아니라 클라이언트에게 오류 원인도 전달한다.

### 5. StudentController.java — Method Security

경로: `controller/StudentController.java`

```java
@GetMapping
@PreAuthorize("hasAuthority('ROLE_ADMIN')")
public ResponseEntity<List<StudentDTO.Response>> getAllStudents() {
    List<StudentDTO.Response> students = studentService.getAllStudents();
    return ResponseEntity.ok(students);
}
```

인증에 성공하더라도 `ROLE_ADMIN` 권한이 없으면 학생 전체 목록을 조회할 수 없다.

### 6. DefaultExceptionAdvice.java — MVC 단계의 감사 로그

경로: `exception/advice/DefaultExceptionAdvice.java`

```java
@ExceptionHandler(AuthenticationException.class)
protected ResponseEntity<ErrorObject> handleException(
        AuthenticationException e, HttpServletRequest request) {
    ErrorObject errorObject = new ErrorObject();
    errorObject.setStatusCode(HttpStatus.UNAUTHORIZED.value());
    errorObject.setMessage(e.getMessage());

    log.warn("[AUDIT] 인증 실패(401) - {} {} from {} : {}",
            request.getMethod(), request.getRequestURI(),
            clientIp(request), e.getMessage());

    return new ResponseEntity<>(errorObject, HttpStatus.UNAUTHORIZED);
}

@ExceptionHandler(AccessDeniedException.class)
protected ResponseEntity<ErrorObject> handleException(
        AccessDeniedException e, HttpServletRequest request) {
    ErrorObject errorObject = new ErrorObject();
    errorObject.setStatusCode(HttpStatus.FORBIDDEN.value());
    errorObject.setMessage(e.getMessage());

    log.warn("[AUDIT] 접근 거부(403) - {} {} from {} : {}",
            request.getMethod(), request.getRequestURI(),
            clientIp(request), e.getMessage());

    return new ResponseEntity<>(errorObject, HttpStatus.FORBIDDEN);
}
```

두 예외 처리 위치 모두 같은 형식의 감사 로그를 남기지만, 필터에서는 `HttpServletResponse`에 직접 응답을 작성하고 Advice에서는 `ResponseEntity<ErrorObject>`를 반환한다.

## 어려웠던 점 & 해결 과정

> 실제로 발생한 실습 오류가 별도로 제공되지 않았으므로, 오늘 수업에서 혼동하기 쉬운 개념과 코드상 해결 원리를 정리한다.

| 문제 | 시도 | 해결 | 교훈 |
| --- | --- | --- | --- |
| JWT를 암호화된 사용자 정보로 생각하기 쉬움 | Header, Payload, Signature 구분 | Base64URL 인코딩과 서명 개념을 분리 | 민감한 정보는 Payload에 저장하지 않기 |
| Secret을 properties에 두면 안전한지 혼동 | `@Value`와 `${JWT_SECRET}` 비교 | 실제 값은 외부에서 주입 | 설정 이름과 실제 비밀 값을 구분 |
| Advice 하나로 모든 보안 예외를 처리할 수 있는지 혼동 | 요청 흐름을 필터와 MVC로 나누어 분석 | 두 계층에 각각 보안 오류 핸들러 및 AUDIT 로그 구성 | 예외 발생 위치를 먼저 파악 |
| 401과 403의 차이 혼동 | 로그인 실패와 일반 사용자 관리자 API 접근 비교 | 인증 실패는 401, 인증 후 권한 부족은 403 | 인증과 인가는 다른 과정 |

## 내일 계획 & 아직 모르는 것

### 내일 이어서 할 내용

- [ ] `JwtService`의 `generateToken()`과 `extractAllClaims()`를 직접 타이핑하며 복습하기.
- [ ] `JwtAuthenticationFilter`에서 JWT가 어떻게 `Authentication` 객체로 바뀌는지 다시 확인하기.
- [ ] Postman에서 로그인하여 토큰을 발급받고 보호된 API 요청의 Authorization 헤더에 전달하기.
- [ ] 토큰 없음, 잘못된 로그인 정보, 일반 사용자 권한, 관리자 권한을 각각 테스트하여 401/403/200 응답과 콘솔의 `[AUDIT]` 로그 비교하기.
- [ ] 운영용 `jwt.allow-insecure-secret=false` 설정의 의미와 안전한 환경변수 관리 방법 복습하기.

### 아직 흐릿한 것

- `SecurityContextHolder`에 저장한 인증 정보가 요청 종료 시 어떻게 정리되는지.
- Spring AOP가 `@PreAuthorize`를 실제 메서드 호출 전에 어떻게 평가하는지.
- 액세스 토큰 만료 이후 재로그인 또는 Refresh Token을 통해 인증을 갱신하는 방식(이번 소스의 구현 범위 밖에 있는 추가 학습 주제).
- 키 유출 시 기존 토큰을 무효화하고 서명 키를 교체하는 운영 절차.

### 오늘의 핵심 요약

1. JWT는 인증 정보를 전달하는 토큰이며, 이번 프로젝트의 서명된 JWT는 Payload를 암호화하지 않는다.
2. HS256에서는 서명 키를 안전하게 관리해야 하며 실제 Secret 값은 소스 코드 및 저장소에 남기지 않는다.
3. Web Security는 DispatcherServlet 이전에, 컨트롤러 Method Security는 메서드 호출 시점에 권한을 확인한다.
4. 401은 유효한 인증 정보가 부족한 상황, 403은 인증된 사용자의 권한이 부족한 상황을 대표한다.
5. 보안 예외가 발생하는 계층이 다르기 때문에 이번 프로젝트에서는 SecurityConfig와 DefaultExceptionAdvice 양쪽에서 AUDIT 로그를 기록한다.

---

참고 자료: 2026.12.09 수업 필기, `SpringBoot4_Project-student_jwt_2-5 (1).zip` (Spring Boot 4.0.10, Java 17, JJWT 0.12.7), 프로젝트의 `TIL작성 양식.md`.

작성 기준: Day 번호는 확인되지 않아 양식의 `Day N`을 유지했다. 수업 필기의 `Jason Web Token`은 정확한 명칭인 `JSON Web Token`으로 정정했다. 현재 코드와 운영 개선 예시를 구분했으며 실제 키 값은 포함하지 않았다. 소스 정적 분석을 기반으로 작성했으며 서버 실행 및 테스트는 수행하지 않았다.
