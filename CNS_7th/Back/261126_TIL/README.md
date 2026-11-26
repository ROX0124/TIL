# [Backend Day 8] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.11.26 (목) | 과목: 백엔드 – Spring Boot

## 오늘 학습한 주제
Spring Boot / Profile을 활용한 환경 분리, Spring Data JPA를 활용한 데이터베이스 연동

- 학습 자료: Spring Boot 입문과 활용, 30~51쪽
- 실습 저장소: [SpringBoot4_Project](https://github.com/ROX0124/SpringBoot4_Project.git)

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Profile (프로파일) — 30~32쪽

Profile은 쉽게 말하면 **같은 프로그램을 실행하더라도 실행 환경에 따라 다른 설정과 Bean을 사용하게 해주는 기능**이다.

개발·테스트 환경에서는 실험용 DB를 사용하고, 운영 환경에서는 실제 데이터를 보관하는 DB를 사용해야 한다. 매번 자바 코드를 수정하는 대신 Profile을 바꾸면 환경에 맞는 설정을 선택할 수 있다.

| 설정 파일 | 역할 |
| --- | --- |
| `application.properties` | 공통 설정 |
| `application-test.properties` | test 환경 전용 설정 |
| `application-prod.properties` | prod 환경 전용 설정 |

`spring.profiles.active=test`로 설정하면 공통 설정과 test 전용 설정이 함께 적용되고, 같은 키가 있으면 해당 프로파일 설정이 공통 설정을 덮어쓴다.

`@Profile("test")`는 test 프로파일이 활성화됐을 때만 해당 Bean 또는 설정 클래스를 등록하도록 하는 어노테이션이다. 교재에서는 `CustomVO`의 mode와 rate를 test(테스트 환경, 0.5), prod(운영 환경, 0.8)로 구분한다.

JAR 실행 시 `--spring.profiles.active=prod`를 전달하면 일반적인 properties 파일 설정보다 우선 적용된다. 단, 실제 운영 DB에 연결하기 전에 접속 정보와 스키마 변경 설정을 확인해야 한다.

### 2. Logging (로깅) — 33~36쪽

Logging은 쉽게 말하면 **프로그램이 어떤 작업을 수행했고 어떤 문제가 발생했는지 기록하는 기능**이다.

`System.out.println()`과 달리 로그는 중요도에 따라 출력 여부를 조절하거나 파일에 저장할 수 있어 오류 추적과 유지보수에 유용하다.

| 로그 레벨 (상세 → 심각) | 의미 |
| --- | --- |
| TRACE | 매우 세밀한 실행 흐름 |
| DEBUG | 개발 중 확인할 상세 정보 |
| INFO | 정상 실행 및 주요 이벤트 |
| WARN | 주의가 필요한 상황 |
| ERROR | 오류 발생 |

로깅 퍼사드(Facade)는 로깅 기능을 호출하는 공통 인터페이스이고, 로거 구현체는 실제 로그를 출력하는 도구이다. SLF4J, Commons Logging은 퍼사드의 예이고, Logback, Log4j2, JUL은 로깅 구현 기술의 예이다.

일반적인 Spring Boot starter 구성에서는 Logback을 기본으로 사용한다.

```text
Java 코드 → SLF4J API → Logback → 콘솔 또는 로그 파일
```

- `logging.level.패키지명=DEBUG`: 특정 패키지의 상세 로그 출력
- `logging.file.path=logs`: logs 디렉터리에 기본적으로 spring.log 파일 기록
- `--debug`, `--trace`: 일부 관련 로거의 상세 로그 활성화 (모든 로거가 일괄 변경되는 것은 아니다)
- `logback-spring.xml`: 로그 출력 형식, 레벨 등을 세부 설정
- Log4j2로 교체할 때는 기본 logging starter가 중복 유입되지 않도록 제외하고 `spring-boot-starter-log4j2`를 추가한다.

### 3. Spring Boot DevTools — 37쪽

DevTools는 쉽게 말하면 **개발 중 코드가 변경됐을 때 애플리케이션을 더 편리하게 다시 실행할 수 있도록 돕는 도구**이다.

클래스패스의 변경을 감지하여 애플리케이션을 재시작하고, 지원하는 일부 캐시 설정을 개발에 적합하게 조정한다. 자바 소스 파일은 IDE에서 컴파일되어 클래스패스에 반영되어야 재시작이 발생할 수 있다.

자동 재시작을 끄려면 `spring.devtools.restart.enabled=false`를 설정한다.

### 4. ORM, JPA, Hibernate, Spring Data JPA — 38~41쪽

Java는 객체를 사용하지만 관계형 DB는 테이블에 행과 열로 데이터를 저장한다. 이 구조의 차이를 연결하는 기술을 ORM이라고 한다.

| 용어 | 쉽게 이해한 의미 |
| --- | --- |
| ORM (Object-Relational Mapping) | 자바 객체와 관계형 DB 테이블을 연결하는 기술 |
| JPA (Jakarta Persistence API) | ORM을 자바에서 사용하기 위한 표준 규약 |
| Hibernate | JPA 규약을 실제로 구현한 ORM 도구 |
| Spring Data JPA | Repository를 통해 JPA 사용을 간편하게 해주는 Spring 모듈 |

교재 39쪽의 그림은 객체와 관계형 DB 사이를 ORM이 연결하는 모습을 보여준다. 41쪽의 그림은 Spring Data JPA를 사용하는 경로와 EntityManager 등으로 JPA를 직접 사용하는 경로의 차이를 설명한다.

```text
애플리케이션
    ↓
Spring Data JPA (Repository)
    ↓
JPA API / Hibernate (구현체)
    ↓
JDBC
    ↓
관계형 데이터베이스
```

Spring Data JPA는 Repository 인터페이스의 구현체를 자동 생성하고 Bean으로 등록하며, 정해진 규칙에 따른 메서드 이름을 기반으로 조회 쿼리도 만들 수 있다. 구체적인 Repository 작성은 다음 학습 범위에서 이어서 공부한다.

### 5. H2 데이터베이스 — 42~44쪽

H2는 쉽게 말하면 **별도 DB 서버를 설치하지 않고도 자바 애플리케이션에서 실행할 수 있는 경량 관계형 데이터베이스**이다.

교재의 `jdbc:h2:mem:testdb`는 메모리 모드이다. 빠르게 테스트할 수 있지만 일반적으로 애플리케이션 종료 시 데이터가 사라진다. H2는 파일 저장 모드도 지원하므로 항상 데이터가 사라지는 것은 아니다.

`DataSource`는 DB 연결을 얻기 위한 표준 인터페이스이다. `getConnection()`으로 연결을 얻어 URL과 사용자 이름을 확인할 수 있다. 교재 44쪽의 H2 Console 화면에서는 JDBC URL과 계정을 입력하여 접속하고 SQL을 실행한다.

- 접속 주소: `http://localhost:8080/h2-console` (8080 포트와 콘솔 활성화를 가정)
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`

### 6. MariaDB와 DBCP — 45~47쪽

MariaDB는 쉽게 말하면 **별도의 DB 서버에서 테이블과 데이터를 지속적으로 관리할 수 있는 관계형 데이터베이스**이다.

| 구분 | H2 (교재의 메모리 모드) | MariaDB (교재의 서버 구성) |
| --- | --- | --- |
| 저장 위치 | 메모리 | 일반적으로 디스크 |
| 서버 설치 | 임베디드 방식은 불필요 | 별도 DB 서버 필요 |
| 종료 후 데이터 | 일반적으로 사라짐 | 정상 저장 데이터 유지 |
| 활용 예시 | 테스트 및 실습 | 개발 및 운영 |

DBCP(Database Connection Pooling)는 쉽게 말하면 **DB 연결을 미리 준비하거나 유지해 두고 필요한 요청에서 재사용하는 방식**이다. 연결을 매번 새로 생성하는 비용을 줄일 수 있다.

Spring Boot에서 JPA starter를 사용하는 일반적인 환경의 기본 커넥션 풀은 HikariCP이며, 교재는 Tomcat CP와 Commons DBCP2도 소개한다.

```text
애플리케이션 → DataSource / HikariCP → JDBC 드라이버 → MariaDB
```

MariaDB에 연결하려면 DB 서버, 데이터베이스, 접속 계정과 권한, JDBC 드라이버 및 접속 설정이 필요하다.

### 7. JPA 데이터베이스 초기화 (ddl-auto) — 48~49쪽

`ddl-auto`는 쉽게 말하면 **Hibernate가 엔티티와 DB 테이블의 구조를 시작 시점 등에 어떻게 관리할지 결정하는 설정**이다.

| 값 | 동작 |
| --- | --- |
| create | 시작 시 기존 매핑 테이블을 삭제하고 다시 생성 |
| create-drop | 시작 시 재생성하고 정상 종료 시 생성한 스키마 삭제 |
| update | 기존 스키마를 가능한 범위에서 수정 |
| validate | 엔티티와 스키마가 일치하는지 검증, 변경하지 않음 |
| none | 자동 스키마 관리 안 함 |

교재는 `update`를 개발 환경에 적합한 설정으로 소개하지만 모든 변경에서 데이터 보존을 보장하지는 않는다. `create`, `create-drop`은 데이터를 삭제할 수 있으므로 실제 운영 DB에는 사용하지 않도록 주의해야 한다.

`spring.jpa.show-sql=true`는 Hibernate가 실행하는 SQL을 확인할 수 있는 설정이다.

### 8. Dialect (방언) — 50쪽

Dialect는 쉽게 말하면 **Hibernate가 사용하는 DB 종류에 맞는 SQL을 만들도록 도와주는 규칙**이다.

MariaDB, Oracle 등은 공통 SQL 문법도 있지만 DB마다 다른 문법과 기능을 제공한다. Hibernate는 Dialect를 통해 해당 DB에 맞는 SQL을 생성한다.

교재의 MariaDB 설정은 `spring.jpa.database-platform=org.hibernate.dialect.MariaDBDialect`이다. 참고로 일반적인 Hibernate 환경에서는 DB 연결 메타데이터를 통해 Dialect를 자동으로 판단할 수도 있다.

### 9. Entity 클래스 — 51쪽

Entity는 쉽게 말하면 **DB에 저장할 데이터를 자바 객체로 표현한 클래스**이다.

| 어노테이션 | 의미 |
| --- | --- |
| `@Entity` | JPA가 관리하는 엔티티 클래스 지정 |
| `@Id` | 엔티티의 기본키 지정 |
| `@GeneratedValue` | 기본키 생성 방식 지정 |
| `@Column` | 필드와 컬럼의 매핑 정보 지정 |
| `@Column(unique = true)` | 스키마 생성 시 고유 제약조건 지정 |
| `@Getter`, `@Setter` | Lombok으로 getter, setter 생성 (JPA 어노테이션은 아님) |

교재에서는 `Customer` 클래스의 `id`를 기본키로 사용하며 `GenerationType.IDENTITY`로 DB가 기본키를 생성하도록 설정한다. `customerId`는 중복을 허용하지 않는 고객 식별 값이고, `customerName`은 고객 이름이다.

교재 51쪽은 AUTO, IDENTITY, SEQUENCE, TABLE의 네 가지 생성 전략을 소개한다. 각 전략의 상세한 차이는 다음 학습 범위인 52쪽에서 복습할 예정이다.

## 오늘 직접 작성한 코드

> GitHub 소스를 열지 못했으므로 아래 코드는 교재의 내용을 기반으로 재구성한 복습용 코드이다. 파일 경로와 패키지명은 교재 기준이며 실제 작성 여부와 실행 결과는 확인되지 않았다.

### 1. Maven 의존성 (`pom.xml` 내부 dependencies 예시)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.mariadb.jdbc</groupId>
        <artifactId>mariadb-java-client</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>
</dependencies>
```

기존 프로젝트의 dependencies에 필요한 항목만 추가한다. Spring Boot 의존성 관리가 적용된 Maven 프로젝트를 가정하였다. H2 Console은 교재의 Boot 3 웹 환경을 기준으로 하며, 실제 Boot 4 프로젝트에서는 추가 모듈이 필요할 수 있다.

### 2. 프로파일 분리

`src/main/resources/application.properties`

```properties
spring.profiles.active=test
```

`src/main/resources/application-test.properties`

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
logging.file.path=logs
logging.level.com.basic.boot=DEBUG
```

`src/main/resources/application-prod.properties`

```properties
spring.datasource.url=jdbc:mariadb://127.0.0.1:3306/boot_db
spring.datasource.username=boot
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.database-platform=org.hibernate.dialect.MariaDBDialect
```

교재의 prod 예제는 실습을 위해 `ddl-auto=create` 및 예제 비밀번호를 사용하지만, 위 복습 예시는 데이터 삭제와 비밀번호 노출을 방지하기 위해 `validate`와 환경변수를 사용했다. prod 실행 전에 테이블을 별도로 준비해야 한다.

### 3. MariaDB 데이터베이스 생성 (로컬 실습 예시)

```sql
CREATE DATABASE boot_db;
CREATE USER 'boot'@'localhost' IDENTIFIED BY 'replace-with-local-password';
GRANT ALL PRIVILEGES ON boot_db.* TO 'boot'@'localhost';
```

교재에서는 `'boot'@'%'`와 예제 비밀번호를 사용하지만, 여기서는 로컬 실습으로 제한했다. 실제 DB 연결 환경에 맞는 계정 호스트와 비밀번호를 설정한다. 위 명령은 관리자 계정으로 실행한다.

### 4. DatabaseRunner.java

```java
package com.basic.boot.runner;

import java.sql.Connection;
import javax.sql.DataSource;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class DatabaseRunner implements ApplicationRunner {

    private static final Logger log =
            LoggerFactory.getLogger(DatabaseRunner.class);

    private final DataSource dataSource;

    public DatabaseRunner(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        try (Connection connection = dataSource.getConnection()) {
            log.debug("DB URL: {}", connection.getMetaData().getURL());
            log.debug("DB User: {}", connection.getMetaData().getUserName());
        }
    }
}
```

동작 순서: Spring Boot 실행 → Runner 호출 → DataSource에서 DB 연결 획득 → 로그 출력 → try-with-resources로 연결 반환.

test 설정에서 예상되는 로그의 일부 (실행 미확인):

```text
DB URL: jdbc:h2:mem:testdb
DB User: SA
```

### 5. Customer.java

```java
package com.basic.boot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true)
    private String customerId;

    @Column
    private String customerName;

    protected Customer() {
    }

    public Customer(String customerId, String customerName) {
        this.customerId = customerId;
        this.customerName = customerName;
    }

    public Long getId() {
        return id;
    }

    public String getCustomerId() {
        return customerId;
    }

    public String getCustomerName() {
        return customerName;
    }
}
```

교재는 Lombok의 `@Getter`, `@Setter`를 사용하지만 이 예제는 Lombok 없이 이해할 수 있도록 생성자와 getter를 직접 작성했다. JPA용 기본 생성자도 추가했다.

일반적인 Spring Boot 네이밍 설정에서 예상하는 매핑:

| Java 필드 | DB 컬럼 | 역할 |
| --- | --- | --- |
| id | id | PK, 자동 생성 |
| customerId | customer_id | 고객 식별 값, UNIQUE |
| customerName | customer_name | 고객 이름 |

### 6. 실행 및 확인 방법

Maven Wrapper가 있는 프로젝트 루트의 Windows PowerShell에서 실행하는 예시이다.

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=test"
```

1. 콘솔에서 활성 프로파일이 test인지 확인한다.
2. DB URL과 사용자 이름 로그를 확인한다.
3. H2 Console이 활성화된 웹 프로젝트라면 `http://localhost:8080/h2-console`에 접속한다.
4. JDBC URL `jdbc:h2:mem:testdb`, 사용자 `sa`, 빈 비밀번호로 연결한다.
5. CUSTOMER 테이블이 생성됐는지 확인하고 `SELECT * FROM CUSTOMER;`를 실행한다. 데이터를 따로 저장하지 않았다면 조회 결과는 비어 있을 수 있다.

## 어려웠던 점 & 해결 과정

> 실제 오류 경험이 제공되지 않아 아래는 복습하면서 확인할 혼동 지점과 해결 방법을 정리한 것이다.

- 문제: ORM, JPA, Hibernate, Spring Data JPA의 차이 구분 / 시도: 각 기술을 DB 접근 흐름에 따라 비교 / 해결: ORM은 기술, JPA는 표준, Hibernate는 구현체, Spring Data JPA는 편의 계층으로 구분 / 교훈: 같은 역할을 하는 동의어가 아니다.
- 문제: test와 prod 설정이 어떻게 선택되는지 혼동 / 시도: 공통 properties와 프로파일별 properties 비교 / 해결: 활성 프로파일에 따라 전용 설정이 추가 적용되고 중복 키는 우선순위에 따라 덮어써짐 / 교훈: 실행 전 활성 프로파일을 확인한다.
- 문제: ddl-auto 옵션에 따른 데이터 삭제 위험 / 시도: create, update, validate 비교 / 해결: create는 재생성, update는 변경 시도, validate는 검증으로 구분 / 교훈: 운영 DB에는 자동 스키마 변경을 신중하게 적용한다.
- 문제: H2 Console에 연결하지 못할 수 있음 / 시도: JDBC URL, 계정, 활성 프로파일 비교 / 해결: DataSource의 실제 URL과 콘솔 입력 URL을 동일하게 설정 / 교훈: DB 접속 문제는 실제 연결 정보부터 확인한다.

## 내일 계획 & 아직 모르는 것

- 내일 이어서 할 내용: 기본키 생성 전략 4가지(52쪽), Repository 인터페이스와 Query Method(53~54쪽), JPA 저장 및 조회 테스트.
- 아직 흐릿한 것: Repository 구현체가 자동 생성되는 원리, Hibernate가 SQL을 생성하는 시점, DB별 기본키 생성 전략의 차이.
- 복습 실습: test 프로파일 실행 → H2 연결 확인 → Customer 테이블 확인 → 실제 GitHub 프로젝트의 설정과 비교.

### 오늘의 핵심 정리

Profile은 실행 환경을 선택하고, Logging은 실행 과정을 기록하며, DevTools는 개발 중 반복 작업을 줄인다. JPA는 ORM의 표준이고 Hibernate는 이를 구현하는 도구이며, Spring Data JPA는 Repository를 통해 사용을 간편하게 만든다. Entity는 자바 객체와 DB 테이블을 연결하는 출발점이다.
