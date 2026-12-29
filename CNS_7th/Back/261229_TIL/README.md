# [MSA Day 4] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.12.29 (화) | 과목: MSA(Microservices Architecture, 백엔드)

## 오늘 학습한 주제

Spring Cloud Netflix Eureka를 이용한 서비스 디스커버리, 서비스 이름 기반 통신과 로드 밸런싱, 주문 서비스의 수평 확장 및 장애 인스턴스 제외 실습

- 실습 A-1: `discovery-service` 생성, Eureka 서버 구축 및 Docker 실행 (TODO D4-1)
- 실습 A-2: Gateway, Monolith, Order Service의 Eureka Client 설정 및 서비스 등록 (TODO D4-2, D4-3)
- 실습 A-3: 고정 인스턴스 목록과 기존 헬스 체크를 제거하고 Eureka 기반 라우팅 적용 (TODO D4-4)
- 실습 A-4: `@LoadBalanced` RestClient를 이용한 서비스 간 이름 기반 호출 (TODO D4-5)
- 실습 B: 주문 서비스 3대 확장, 라운드 로빈 확인 및 컨테이너 강제 종료를 통한 장애 실험 (TODO D4-6)

> 실습 범위: `day04-start`의 README, 직접 작성한 Java·Gradle·YAML 코드, Docker 상태, Eureka 대시보드와 CMD/PowerShell 실행 결과를 기준으로 정리하였다. Eureka 서버를 두 대 구성하는 선택 자습은 진행하지 않았다.

## 오늘 배운 것 — 나만의 언어로 설명

### 1. 서비스 디스커버리(Service Discovery)가 필요한 이유

서비스 디스커버리는 쉽게 말하면 **실행 중인 서비스가 어디에 있는지 이름으로 찾아주는 기능**이다.

Day 4 시작 코드에서는 Gateway에 주문 서비스의 주소를 직접 지정했다. 서비스가 추가되거나 삭제될 때마다 인스턴스 목록을 수정해야 하고, 서비스 호출 코드나 설정에 포트가 고정되어 있었다. 이러한 방식은 컨테이너 수가 자주 변하는 MSA 환경에서 관리가 어려워진다.

```yaml
# Day 4 시작 코드의 정적 인스턴스 목록 (변경 전)
spring:
  cloud:
    discovery:
      client:
        simple:
          instances:
            order-service:
              - uri: http://order-service:8081
              - uri: http://order-service-2:8081
```

Eureka를 도입하면 서비스는 자신의 이름, 주소, 포트 및 상태 정보를 등록하고, 다른 서비스는 등록된 인스턴스 목록을 조회할 수 있다. Gateway는 해당 목록을 이용해 요청을 전달한다. Eureka는 실제 상품·주문 요청을 중계하는 프록시가 아니라 서비스의 위치를 관리하는 등록소(Registry)이다.

```mermaid
flowchart LR
    F[Frontend :3000] --> G[Gateway :8000]
    E[Eureka Server :8761]
    G -. 서비스 목록 조회 및 등록 .-> E
    M[Shop Monolith :8080] -. 등록 및 조회 .-> E
    O1[Order Service 1 :8081] -. 등록 및 조회 .-> E
    O2[Order Service 2 :8081] -. 등록 및 조회 .-> E
    O3[Order Service 3 :8081] -. 등록 및 조회 .-> E
    G -->|lb://shop-monolith| M
    G -->|lb://order-service| O1
    G --> O2
    G --> O3
    M --> S[(shopdb)]
    O1 --> D[(orderdb)]
    O2 --> D
    O3 --> D
```

점선은 Eureka 등록·조회 통신을, 실선은 실제 API 전달 및 DB 접근을 의미한다. 모놀리식과 주문 서비스 사이에서도 `@LoadBalanced` RestClient를 사용하여 서로의 서비스 이름으로 호출한다.

### 2. Eureka Server와 Eureka Client

| 구분 | 역할 | 이번 실습 대상 |
|---|---|---|
| Eureka Server | 서비스 인스턴스 등록 정보 관리 | discovery-service |
| Eureka Client | 자신의 인스턴스 정보 등록 및 다른 서비스 목록 조회 | gateway-service, shop-monolith, order-service |
| Load Balancer | 조회된 인스턴스 중 실제 요청을 처리할 인스턴스 선택 | Gateway, 서비스 간 RestClient |

Eureka Server는 8761번 포트에서 실행하였다. 단일 Eureka 서버를 구성했기 때문에 자기 자신을 등록하거나 다른 Eureka 서버의 목록을 조회할 필요가 없어 `register-with-eureka`, `fetch-registry`를 모두 `false`로 설정하였다.

Eureka Client는 `spring.application.name`을 서비스 이름으로 사용한다. 동일한 이름의 Order Service 컨테이너가 여러 개 실행되면 하나의 애플리케이션 이름 아래 여러 인스턴스로 표시된다. 실제 대시보드에서 대문자 `ORDER-SERVICE`와 개별 컨테이너 호스트 이름을 확인하였다.

### 3. Docker 내부 주소와 Eureka 등록

컨테이너 내부에서 `localhost`는 해당 컨테이너 자신을 뜻한다. 따라서 다른 컨테이너인 Eureka에 접근하려면 Compose 네트워크의 서비스 이름을 사용한다.

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://discovery-service:8761/eureka
  instance:
    prefer-ip-address: true
```

`prefer-ip-address: true`를 설정해 실제 인스턴스 IP 주소를 기반으로 서비스에 접근할 수 있게 한다. 컨테이너를 여러 개 실행하면 내부 포트가 모두 8081이어도 컨테이너별 IP가 다르므로 각각의 주문 인스턴스를 구분할 수 있다.

| 구성 요소 | 호스트에서 접근하는 포트 | 컨테이너 내부 포트 |
|---|---:|---:|
| Eureka | 8761 | 8761 |
| API Gateway | 8000 | 8000 |
| Frontend (Nginx) | 3000 | 80 |
| Shop Monolith | 8080 | 8080 |
| Order Service × 3 | 별도 매핑 없음 (B 실습 이후) | 각 8081 |
| Shop DB | 3306 | 3306 |
| Order DB | 3307 | 3306 |

주문 서비스의 외부 포트 매핑을 제거하더라도 Compose 네트워크 내부에서는 통신할 수 있다. 외부 클라이언트는 Gateway의 8000번 포트를 이용할 수 있다.

### 4. Gateway의 서비스 이름 기반 라우팅

`lb://order-service` 또는 `lb://shop-monolith`는 고정 IP 주소 대신 서비스 이름을 Load Balancer에 전달하는 URI 표현이다. Gateway는 Eureka에서 확인한 서비스 인스턴스 목록을 이용하여 실제 주소를 선택한다.

| 구분 | 실습 이전 | 실습 이후 |
|---|---|---|
| 주문 인스턴스 목록 | Gateway YAML에 직접 나열 | Eureka에서 조회 |
| 모놀리식 라우트 목적지 | `http://shop-monolith:8080` | `lb://shop-monolith` |
| 주문 서비스 확장 | 새 Compose 서비스 및 포트 등을 직접 추가 | Compose scale을 이용하여 인스턴스 확장 |

기존 Gateway의 수동 인스턴스 목록과 `health-check` 설정을 제거하였다. 이때 직접 헬스 체크를 위해 사용한 `spring-boot-starter-webclient` 의존성도 제거하였다. 기존 라우트, CORS, 연결·응답 타임아웃 설정은 유지하였다.

서비스 디스커버리와 로드 밸런싱은 서로 다른 역할이다. Eureka는 인스턴스 정보를 제공하고 실제 요청 분배는 Spring Cloud LoadBalancer가 담당한다.

### 5. `@LoadBalanced`와 서비스 간 통신

Gateway뿐 아니라 백엔드 서비스 사이에서도 이름 기반 통신이 필요하다.

- Order Service → Shop Monolith: 회원 존재 확인, 상품 정보 확인, 재고 차감
- Shop Monolith → Order Service: 회원별 주문 내역 조회

기존에는 `http://shop-monolith:8080`, `http://order-service:8081`처럼 주소와 포트를 직접 사용하였다. `@LoadBalanced RestClient.Builder`를 주입하면 `http://shop-monolith`, `http://order-service`처럼 서비스 이름만 지정하고 실제 인스턴스 선택을 LoadBalancer에 맡길 수 있다.

| 호출 위치 | URI 표현 |
|---|---|
| Spring Cloud Gateway 라우트 | `lb://서비스이름` |
| `@LoadBalanced RestClient` | `http://서비스이름` |

이번 실습에서는 `RestClient.Builder`를 두 개 등록했다. 일반 빌더에 `@Primary`를 지정하고 서비스 통신용 빌더에 `@LoadBalanced`를 지정하였다. Eureka Client의 초기화용 HTTP 요청이 LoadBalanced 빌더에 잘못 의존하면 순환 참조 문제가 발생할 수 있다는 수업 자료의 안내에 따라 두 종류를 분리하였다. 실제 실습에서는 해당 순환 참조 예외가 발생하지 않았다.

### 6. 라운드 로빈과 수평 확장(Scale-out)

수평 확장은 동일한 기능을 실행하는 인스턴스의 수를 늘려 요청을 나눠 처리하는 방식이다. 주문 서비스를 2대에서 3대로 늘리는 데 기존 Java 코드를 변경하지 않았다.

라운드 로빈은 쉽게 말하면 사용 가능한 인스턴스에 순서대로 요청을 보내는 방식이다. 같은 서비스 이름으로 등록된 세 인스턴스에 순차적으로 요청한 결과, 이번 실험에서 각 인스턴스가 두 번씩 요청을 처리했다.

`X-Served-By` 응답 헤더를 통해 실제 주문 요청을 처리한 컨테이너 호스트 이름을 식별했다. `X-Gateway`는 Gateway를 통해 응답이 전달되었음을 확인하는 실습용 헤더이다. 이 헤더들은 관찰용이며 인증·인가의 근거로 사용하지 않는다.

### 7. 하트비트, 서비스 상태 갱신과 자기 보호 모드

Eureka는 등록된 서비스로부터 주기적인 하트비트를 받으며 서비스 상태와 목록을 갱신한다. 모놀리식의 실제 기동 로그에서 하트비트 갱신 주기 30초(`renew interval is: 30`)를 확인했다.

컨테이너가 강제로 종료되더라도 Eureka와 Gateway가 즉시 장애를 알 수 있는 것은 아니다. 목록 조회·캐시 갱신의 지연이 존재하므로 종료된 인스턴스에 요청이 잠시 전달될 수 있다.

서비스 확장 과정에서 Eureka 대시보드에 다음 경고가 표시되었다.

> EMERGENCY! EUREKA MAY BE INCORRECTLY CLAIMING INSTANCES ARE UP WHEN THEY'RE NOT. RENEWALS ARE LESSER THAN THRESHOLD AND HENCE THE INSTANCES ARE NOT BEING EXPIRED JUST TO BE SAFE.

이는 하트비트 갱신 수가 기준치보다 낮아졌을 때 인스턴스를 섣불리 만료시키지 않는 자기 보호(Self-Preservation) 관련 경고이다. 네트워크 장애 등으로 등록소가 정상 서비스까지 잘못 삭제하는 상황을 줄이는 목적이 있지만, 장애 정보의 반영이 늦어질 수도 있다.

기존의 종료된 주문 서비스 두 인스턴스가 `DOWN`으로 남아 있었지만 새 주문 서비스 세 인스턴스는 `UP`으로 확인하였다. 이번에는 자기 보호 모드를 비활성화하지 않고 기본 설정을 유지한 상태로 장애 실험을 수행하였다.

## 오늘 직접 작성한 코드 및 실행 명령

### 1. discovery-service 프로젝트 구조 (A-1)

```text
discovery-service/
├── gradle/wrapper/
├── gradlew
├── gradlew.bat
├── build.gradle
├── settings.gradle
├── Dockerfile
└── src/main/
    ├── java/com/example/shop/discovery/
    │   └── DiscoveryServiceApplication.java
    └── resources/
        └── application.yml
```

기존 `gateway-service`의 Gradle Wrapper 파일을 복사하여 새 프로젝트를 구성하였다.

| 항목 | 버전 또는 설정 |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.3 |
| Spring Cloud BOM | 2025.1.3 |
| Dependency Management Plugin | 1.1.7 |
| 실행 포트 | 8761 |

#### discovery-service/build.gradle

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.1.3'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

ext {
    set('springCloudVersion', "2025.1.3")
}

dependencies {
    implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-server'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

#### discovery-service/settings.gradle

```groovy
rootProject.name = 'discovery-service'
```

#### DiscoveryServiceApplication.java

```java
package com.example.shop.discovery;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class DiscoveryServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServiceApplication.class, args);
    }
}
```

`@EnableEurekaServer`는 Spring Boot 애플리케이션에 Eureka 서버 기능을 활성화한다.

#### discovery-service/src/main/resources/application.yml

```yaml
server:
  port: 8761

spring:
  application:
    name: discovery-service

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

#### discovery-service/Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/*-SNAPSHOT.jar app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
EXPOSE 8761
ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### infra/compose.yaml — TODO D4-1

```yaml
  discovery-service:
    build: ../discovery-service
    ports: ["8761:8761"]
    cpus: 1.0
    mem_limit: 512m
```

Eureka는 DB에 의존하지 않으므로 DB 서비스에 대한 `depends_on`을 추가하지 않았다.

### 2. Eureka Client 의존성 및 등록 설정 (A-2)

Gateway의 기존 LoadBalancer 의존성을 Eureka Client로 교체하고, 모놀리식과 주문 서비스의 `dependencies`에도 다음 의존성을 추가하였다.

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
```

모놀리식과 주문 서비스에는 기존에 Spring Cloud BOM이 없었으므로 다음 설정도 추가하였다. Gateway에는 이미 존재하였다.

```groovy
ext {
    set('springCloudVersion', "2025.1.3")
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

Spring Cloud BOM은 관련 라이브러리들의 버전을 관리한다. 라이브러리별 버전을 직접 지정하지 않더라도 관리된 버전을 사용하도록 설정한다.

각 서비스의 `application.yml` 최상위 계층에 동일한 Eureka Client 접속 설정을 추가하였다.

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://discovery-service:8761/eureka
  instance:
    prefer-ip-address: true
```

### 3. Gateway 이름 기반 라우팅 (A-3)

`gateway-service/src/main/resources/application.yml`의 기존 `spring.cloud.discovery` 정적 목록 및 `spring.cloud.loadbalancer`의 직접 헬스 체크 블록을 삭제하였다. `monolith-route`는 다음과 같이 변경했다.

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          httpclient:
            connect-timeout: 2000
            response-timeout: 5s
          routes:
            - id: order-route
              uri: lb://order-service
              predicates:
                - Path=/orders/**
              filters:
                - AddRequestHeader=X-From-Gateway, true
            - id: order-v1-route
              uri: lb://order-service
              predicates:
                - Path=/v1/orders/**
              filters:
                - RewritePath=/v1/?(?<segment>.*), /$\{segment}
                - AddRequestHeader=X-From-Gateway, true
            - id: monolith-route
              uri: lb://shop-monolith
              order: 1
              predicates:
                - Path=/**
```

위 코드는 변경한 라우팅과 기존 타임아웃의 핵심 부분이며, 실제 파일의 이름·포트 설정, CORS, 기본 응답 헤더, 관리 엔드포인트 및 Eureka 설정은 유지한다.

추가로 `build.gradle`에서 직접 헬스 체크용 `spring-boot-starter-webclient` 의존성을 삭제하였다.

### 4. RestClientConfig.java (A-4)

`shop-monolith`와 `order-service`의 `com.example.shop.common`에 동일한 설정 클래스를 추가하였다.

```java
package com.example.shop.common;

import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    @Primary
    public RestClient.Builder restClientBuilder() {
        return RestClient.builder();
    }

    @Bean
    @LoadBalanced
    public RestClient.Builder loadBalancedRestClientBuilder() {
        return RestClient.builder();
    }
}
```

#### Client 클래스 3개의 생성자 수정

```java
import org.springframework.cloud.client.loadbalancer.LoadBalanced;

// shop-monolith / OrderClient.java
public OrderClient(@LoadBalanced RestClient.Builder builder,
                   @Value("${shop.order-service.url}") String baseUrl) {
    this.restClient = builder.baseUrl(baseUrl).build();
}

// order-service / MemberClient.java
public MemberClient(@LoadBalanced RestClient.Builder builder,
                    @Value("${shop.shop-monolith.url}") String baseUrl) {
    this.restClient = builder.baseUrl(baseUrl).build();
}

// order-service / ProductClient.java
public ProductClient(@LoadBalanced RestClient.Builder builder,
                     @Value("${shop.shop-monolith.url}") String baseUrl) {
    this.restClient = builder.baseUrl(baseUrl).build();
}
```

기존 API 요청 메서드와 비즈니스 예외 처리 코드는 수정하지 않았다. 각 호출 주소에서 고정 포트를 제거하였다.

```yaml
# shop-monolith/application.yml
shop:
  order-service:
    url: http://order-service
```

```yaml
# order-service/application.yml
shop:
  shop-monolith:
    url: http://shop-monolith
```

### 5. 주문 서비스 수평 확장 설정 (B)

`infra/compose.yaml`에서 별도의 `order-service-2` 서비스 블록과 `order-service` 호스트 포트 매핑을 삭제하였다. Gateway의 의존 서비스 목록에서도 `order-service-2`를 제거하였다.

```yaml
  order-service:
    build: ../order-service
    scale: 2
    depends_on:
      order-db: { condition: service_healthy }
    cpus: 1.0
    mem_limit: 768m

  gateway-service:
    build: ../gateway-service
    ports: ["8000:8000"]
    depends_on: [shop-monolith, order-service]
    cpus: 1.0
    mem_limit: 512m
```

`scale: 2`를 기본값으로 지정한 뒤 CLI의 `--scale order-service=3`으로 세 인스턴스를 실행하였다. `--remove-orphans`로 이전 Compose 설정에서 제거한 `order-service-2` 컨테이너를 정리하였으며, DB 볼륨은 유지하였다.

### 6. 주요 실행 명령 (Windows CMD)

```cmd
REM Eureka 빌드 및 실행 (day04-start 기준)
.\discovery-service\gradlew.bat -p discovery-service clean bootJar
docker compose -f infra/compose.yaml up -d --build discovery-service

REM Eureka Client 설정 후 각 서비스 빌드
.\gateway-service\gradlew.bat -p gateway-service bootJar
.\shop-monolith\gradlew.bat -p shop-monolith bootJar
.\order-service\gradlew.bat -p order-service bootJar
docker compose -f infra/compose.yaml up -d --build

REM Gateway 설정 변경 적용
.\gateway-service\gradlew.bat -p gateway-service bootJar
docker compose -f infra/compose.yaml up -d --build --no-deps gateway-service

REM RestClient 설정 변경 적용
.\shop-monolith\gradlew.bat -p shop-monolith bootJar
.\order-service\gradlew.bat -p order-service bootJar
docker compose -f infra/compose.yaml up -d --build --no-deps shop-monolith order-service order-service-2

REM 기동 상태 및 오류 원인 확인
docker compose -f infra/compose.yaml ps -a
docker compose -f infra/compose.yaml logs --tail=100 gateway-service
docker compose -f infra/compose.yaml logs --tail=100 shop-monolith

REM 서비스 등록 및 API 확인 (호스트 포트 매핑 제거 이전)
curl -i http://localhost:8000/products
curl -sS -D - -o NUL "http://localhost:8081/orders?memberId=1"
curl -sS -D - -o NUL "http://localhost:8082/orders?memberId=1"
curl -sS -D - -o NUL "http://localhost:8000/orders?memberId=1"

REM 주문 생성 및 회원 주문 내역 조회
curl -i -X POST "http://localhost:8000/orders" -H "Content-Type: application/json" -d "{\"memberId\":1,\"productId\":1,\"quantity\":1}"
curl -sS -D - -o NUL "http://localhost:8000/members/1/orders"

REM 확장 전 Compose 설정 검증 및 기존 서비스 정리
docker compose -f infra/compose.yaml config --quiet
docker compose -f infra/compose.yaml up -d --remove-orphans
docker compose -f infra/compose.yaml up -d --scale order-service=3 --no-recreate
docker compose -f infra/compose.yaml ps

REM 로드 밸런싱 테스트 및 장애 실험
for /L %i in (1,1,6) do @curl -sS -D - -o NUL "http://localhost:8000/orders?memberId=999999"
docker kill shop-order-service-3
docker compose -f infra/compose.yaml ps -a
for /L %i in (1,1,6) do @curl -sS -D - -o NUL "http://localhost:8000/orders?memberId=999999"
```

CMD의 대화형 명령에서는 반복 변수 `%i`를 사용한다. 배치 파일에서 같은 반복문을 사용할 때는 `%%i`로 작성한다. 기존 회원 1번의 주문 내역은 이전 부하 테스트 데이터가 누적되어 응답이 매우 길었으므로 `-D - -o NUL`로 응답 헤더만 확인하였다. 부하 분배 테스트에서는 주문 데이터가 없는 테스트용 회원 ID `999999`를 사용하였다. 응답의 `Content-Length: 2`를 통해 빈 배열 형태의 짧은 응답을 확인하였다.

> 장애 실험 종료 후 주문 서비스를 3대로 복구하는 명령은 `docker compose -f infra/compose.yaml up -d --scale order-service=3 --no-recreate`이다. 이번 기록에서는 명령을 안내한 뒤 실제 복구 결과까지는 확인하지 않았다.

## 실습 결과 분석

### 1. 서버 및 양방향 API 통신 검증

| 확인 항목 | 실제 결과 |
|---|---|
| Eureka 최초 빌드 및 대시보드 | BUILD SUCCESSFUL, localhost:8761 접속 성공 |
| Eureka Client 등록 | Gateway, Monolith, Order Service 등록 확인 |
| Gateway 상품 목록 조회 | 200, 상품 정보 정상 출력 |
| 주문 서비스 1 직접 조회 (8081) | 200, X-Served-By: 4652e062f7ac |
| 주문 서비스 2 직접 조회 (8082) | 200, X-Served-By: d6174eaecb1a |
| Gateway 주문 조회 (8000) | 200 OK, X-Gateway 및 X-Served-By 확인 |
| 주문 생성 (Order Service → Monolith) | 201 Created |
| 회원 주문 내역 (Monolith → Order Service) | 200 OK |
| 주문 서비스 3대 확장 | 컨테이너 3개 Up, Eureka UP(3) |

### 2. 3대 로드 밸런싱 실험

6번의 조회 요청 결과 다음과 같이 세 인스턴스가 각각 두 건씩 처리하였다.

| 인스턴스 ID | 처리 건수 | 비율 |
|---|---:|---:|
| b503a9a61fea | 2 | 33.3% |
| cf652b14c7ae | 2 | 33.3% |
| 13c6e3317288 | 2 | 33.3% |
| 합계 | 6 | 100% |

실제 요청 순서: `b503a9a61fea → cf652b14c7ae → 13c6e3317288 → b503a9a61fea → cf652b14c7ae → 13c6e3317288`.

### 3. 장애 발생 전·후 비교

`docker kill shop-order-service-3`으로 주문 인스턴스 하나를 강제 종료하였다. 해당 컨테이너는 `Exited (137)` 상태가 되었고, 나머지 두 컨테이너는 계속 실행되었다.

| 실험 구간 | 총 요청 | 성공(200) | 실패(500) | 성공률 |
|---|---:|---:|---:|---:|
| 정상 인스턴스 3대 | 6 | 6 | 0 | 100% |
| 인스턴스 강제 종료 직후 | 6 | 4 | 2 | 66.7% |
| 일정 시간 경과 후 재시험 | 6 | 6 | 0 | 100% |

강제 종료 직후에는 `b503a9a61fea`와 `13c6e3317288`이 각각 정상 응답을 반환했고, 세 번 중 한 번꼴로 500 오류가 발생했다. 응답 순서를 통해 `cf652b14c7ae`가 종료된 인스턴스로 추정된다.

첫 장애 직후 성공 응답 시각은 07:41:30 UTC, 이후 재시험의 첫 정상 응답 시각은 07:48:05 UTC로 약 6분 35초가 차이 난다(한국 시간 16:41:30 및 16:48:05). 중간 구간을 연속적으로 측정하지 않았기 때문에 실제 장애 인스턴스 제외까지 걸린 시간을 정확히 확정할 수는 없다.

재시험에서는 살아 있는 두 인스턴스만 서로 번갈아가며 각각 세 건씩 처리했고 모든 요청이 성공하였다. 이를 통해 Gateway의 요청 대상 목록에서 장애 인스턴스가 더 이상 선택되지 않는 상태를 확인하였다.

### 4. 장애 대응의 한계

Eureka를 사용하면 서비스 목록 변경에 대응하여 장애 인스턴스를 제외할 수 있지만, 반드시 즉각적인 장애 감지와 무중단 응답을 보장하는 것은 아니다. 이번 실험에서도 강제 종료 직후 두 요청이 실패하였다.

실제 운영 환경에서는 서비스 등록/해제 방식, readiness와 health check, 타임아웃, Circuit Breaker 등을 함께 고려해야 한다. 주문 생성처럼 DB를 변경하는 요청은 오류 응답이 돌아왔더라도 일부 작업이 이미 수행되었을 수 있으므로 무조건 재시도해서는 안 된다. 멱등성, 중복 방지와 트랜잭션/보상 처리도 중요하다.

## 어려웠던 점 & 해결 과정

| 문제 | 시도 및 해결 과정 | 배운 점 |
|---|---|---|
| Eureka 신규 프로젝트의 package 선언에 빨간 줄 | 실제 Java 파일 경로와 패키지 선언을 비교해 일치함을 확인 | IDE 진단과 실제 컴파일 오류를 구분해야 한다. |
| Eureka 최초 bootJar 실패 | 디스크의 실행 클래스 파일이 비어 있는 것을 확인했다. 코드를 다시 저장하고 `clean bootJar`를 실행해 성공 | 코드가 편집기에 보이더라도 저장되지 않으면 빌드에 반영되지 않는다. |
| Gradle 파일의 기존 코드가 보이지 않음 | 잘못된 경로에 있는 파일을 열었던 문제를 확인. 올바른 `day04-start` 아래 서비스별 build.gradle을 수정. PowerShell의 한글 주석 깨짐은 `-Encoding UTF8`로 확인 | 파일 경로와 문자 인코딩을 실제로 확인한다. |
| Monolith 빌드 실패 | `dependencyManagement`의 Spring Cloud BOM 설정이 빠진 것을 확인하고 추가하여 재빌드 | 의존성 추가와 버전 관리 설정은 함께 확인해야 한다. |
| Gateway만 Eureka 등록되지 않음 | 컨테이너는 Up이었지만 로그에 EurekaClient 초기화가 없었고 실제 build.gradle에는 기존 LoadBalancer 의존성이 남아 있었다. Eureka Client로 교체·저장 후 재빌드하고 해당 컨테이너만 재생성 | 앱이 기동했다고 해서 필요한 라이브러리나 등록 설정이 반영되었다는 뜻은 아니다. |
| A-3 상품 조회 시 연결 실패 (curl 7) | gateway application.yml에서 `order: 1s` 오타를 발견하여 `order: 1`로 수정한 후 재빌드·재실행. 상품 정보 정상 출력 확인 | 라우트 우선순위는 정수 값이다. YAML 설정 오류는 앱 기동 자체를 방해할 수 있다. |
| A-4 주문 생성 시 503 | 모놀리식 초기화 및 Eureka 등록이 완료되는 시점보다 먼저 주문 요청을 시도한 사실을 로그에서 확인. 이후 앱 정상 시작 및 등록은 확인되었고 재시험에서 정상 응답 | Docker Up과 애플리케이션의 실행 준비 상태, 서비스 목록 갱신은 별개이다. 503의 정확한 내부 원인은 추가 로그로 확정하지 않았다. |
| 주문 조회 시 504 | 기존 Gateway의 5초 응답 타임아웃과 대량 주문 데이터가 있음을 확인. 8081/8082/8000 포트에서 헤더만 비교하자 모두 200 반환 | 서비스 직접 접근과 Gateway 접근을 비교해 원인을 좁힌다. 당시 504의 정확한 원인은 측정하지 않았다. |
| 주문 조회 JSON이 지나치게 길게 출력됨 | `curl -sS -D - -o NUL`로 응답 헤더만 확인하고 분배 실험에는 주문이 없는 회원 ID 사용 | 검증 목적에 맞게 필요한 정보만 출력한다. |
| Eureka 자기 보호 경고 및 이전 인스턴스 DOWN | 이전 인스턴스 ID와 새로운 UP 인스턴스 ID를 비교했다. 설정을 변경하지 않고 실제 요청 분배를 테스트하여 정상 서비스 3대 처리 확인 | 등록소의 경고나 화면만 보고 판단하지 말고 실제 API 요청으로 검증한다. |
| 강제 종료 후 일부 주문 조회 500 | 장애 직후 6건 중 2건 실패. 잠시 경과한 뒤 재시험에서 정상 인스턴스 두 대만 응답하는 것을 확인 | 서비스 디스커버리의 상태 갱신에는 시간이 걸리며 즉시 장애 회피를 보장하지 않는다. |

## 내일 계획 & 아직 모르는 것

- Eureka의 하트비트 주기, 인스턴스 만료 조건, Self-Preservation 및 Gateway 목록 캐시의 관계를 복습하기.
- 단일 Eureka 서버 자체가 중단될 때 등록·조회가 어떻게 달라지는지 알아보기. 선택 자습인 Eureka 서버 2대 구성도 필요 시 실습하기.
- 장애가 발생했을 때 Eureka에서 해당 인스턴스가 제외되는 정확한 시간을 측정하는 실험을 별도로 진행하기.
- 로드 밸런싱, Health Check, Circuit Breaker의 역할을 구분하고 상황에 따른 적용 전략을 복습하기.
- 조회 API의 대량 응답 문제 및 기존 주문 데이터의 0원 총액 문제는 별도의 개선·검증 과제로 남겨 두기.

### 오늘의 한 줄 정리

Eureka를 활용하면 서비스 이름으로 인스턴스를 자동 발견하고 수평 확장과 장애 인스턴스 제외에 대응할 수 있지만, 상태 반영 지연으로 인한 일시적인 요청 실패까지 없애려면 별도의 장애 대응 전략이 필요하다.

### 참고 자료

- 교육 제공 `day04-start/README.md`, `infra/compose.yaml`, 각 서비스의 `build.gradle`과 `application.yml`, `requests.http`
- 2026년 12월 29일 직접 작성한 DiscoveryServiceApplication, RestClientConfig 및 Client 클래스 변경 사항
- 실제 Docker Compose 상태, Eureka 대시보드, 서비스 시작 로그, CMD 및 PowerShell HTTP 응답 기록
- 이전 TIL: 2026-12-28_TIL_MSA_Day3_API_Gateway.md
