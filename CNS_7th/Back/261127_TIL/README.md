# [Backend Day 9] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.11.27 (금) | 과목: Backend - Spring Boot

## 오늘 학습한 주제

**Spring Boot / Spring Data JPA, Repository**

- 학습 자료: Spring Boot 입문과 활용 PDF (50~60페이지)
- 실습 저장소: [SpringBoot4_Project](https://github.com/ROX0124/SpringBoot4_Project)

| 교재 페이지 | 학습 내용 |
|---|---|
| 50p | Dialect(방언) |
| 51p | Entity 클래스 작성 |
| 52p | Primary Key 자동 생성 전략 |
| 53~54p | Repository 및 Query Method |
| 55p | 데이터베이스 자동 초기화 |
| 56p | Optional |
| 57p | JPA Repository 테스트 |
| 58~59p | validate와 update 비교 |
| 60p | Spring Data JPA 아키텍처 |

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Dialect(방언)

#### Dialect란?

Dialect는 쉽게 말하면 **사용하는 데이터베이스에 맞게 SQL을 생성하도록 도와주는 번역 규칙**이다.

SQL에는 ANSI SQL이라는 표준 문법이 존재하지만, 데이터베이스마다 독자적인 문법과 기능이 있다. 예를 들어 조회 결과를 5개로 제한할 때 다음과 같은 차이가 있다.

```sql
-- MariaDB
SELECT * FROM customer LIMIT 5;

-- Oracle (12c 이상)
SELECT * FROM customer FETCH FIRST 5 ROWS ONLY;
```

JPA의 구현체인 Hibernate는 Dialect를 이용하여 해당 데이터베이스에 적합한 SQL을 생성한다.

```mermaid
flowchart TD
    A[Java 애플리케이션] --> B[Hibernate / Dialect]
    B --> C[MariaDB 전용 SQL]
    B --> D[Oracle 전용 SQL]
    B --> E[H2 전용 SQL]
```

#### Dialect 설정 방법

`application.properties`

```properties
spring.jpa.database-platform=org.hibernate.dialect.MariaDBDialect
```

Hibernate는 일반적으로 데이터베이스 연결 정보를 통해 Dialect를 자동 감지할 수도 있다.

**핵심:** Dialect를 이용하면 데이터베이스별 SQL 문법 차이를 줄이고 Java 코드 중심으로 개발할 수 있다.

### 2. Entity 클래스

Entity는 쉽게 말하면 **데이터베이스에 저장할 데이터를 Java 클래스로 표현한 객체**이다.

고객 정보를 관리하는 `customer` 테이블과 매핑되는 Java 클래스를 작성한다.

```java
@Entity
@Getter
@Setter
public class Customer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true)
    private String customerId;

    @Column
    private String customerName;
}
```

| 어노테이션 | 역할 |
|---|---|
| `@Entity` | JPA가 관리하는 엔티티 클래스임을 지정 |
| `@Id` | 기본키(Primary Key) 지정 |
| `@GeneratedValue` | 기본키 자동 생성 전략 지정 |
| `@Column` | 데이터베이스 컬럼 매핑 |
| `@Column(unique = true)` | 스키마 생성 시 중복을 방지하는 유니크 제약조건 지정 |
| `@Getter` | Getter 메서드 자동 생성 |
| `@Setter` | Setter 메서드 자동 생성 |

`@Getter`와 `@Setter`는 JPA가 아닌 Lombok에서 제공하는 어노테이션이다.

#### id와 customerId의 차이

| 구분 | id | customerId |
|---|---|---|
| 역할 | DB 레코드 식별 | 서비스에서 고객 식별 |
| 자료형 | Long | String |
| 값 생성 | 자동 생성 | 직접 입력 |
| 예시 | 1 | A001 |

데이터가 저장되면 다음과 같은 형태가 된다(기본적인 Spring Boot 컬럼 명명 전략을 가정한 예시).

| id (PK) | customer_id | customer_name |
|---:|---|---|
| 1 | A001 | 스프링 |
| 2 | A002 | 자바 |
| 3 | A003 | 홍길동 |

**핵심:** Entity는 Java 객체와 데이터베이스 테이블을 연결하는 역할을 한다.

### 3. Primary Key 자동 생성 전략

Primary Key(PK)는 쉽게 말하면 **데이터베이스에 저장된 각각의 데이터를 구별하기 위한 고유 식별자**이다.

데이터를 추가할 때마다 개발자가 직접 기본키를 지정하는 대신 `@GeneratedValue`를 사용할 수 있다.

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

| 전략 | 설명 |
|---|---|
| AUTO | JPA 구현체가 적절한 전략 선택 (기본값) |
| IDENTITY | 데이터베이스에 기본키 생성 위임 |
| SEQUENCE | 데이터베이스의 Sequence 기능 사용 |
| TABLE | 별도의 테이블을 이용하여 기본키 생성 |

#### IDENTITY 동작 원리

```mermaid
flowchart TD
    A[Customer 객체 생성: id = null] --> B[Repository.save 호출]
    B --> C[INSERT 실행 및 DB 기본키 생성]
    C --> D[객체에 생성된 기본키 할당]
```

MariaDB에서는 `AUTO_INCREMENT`를 활용하는 IDENTITY 전략을 사용할 수 있다.

**핵심:** `@Id`는 기본키를 지정하고, `@GeneratedValue`는 기본키 값을 생성하는 방법을 지정한다.

### 4. Repository

Repository는 쉽게 말하면 **Java 코드에서 데이터베이스에 접근하여 데이터를 저장하고 조회하고 수정하고 삭제할 수 있도록 도와주는 인터페이스**이다.

기존 JDBC에서는 SQL 작성, 데이터베이스 연결, SQL 실행, 결과 처리 등의 과정을 직접 구현해야 했다. Spring Data JPA에서는 `JpaRepository`를 상속받아 이러한 작업을 간편하게 수행할 수 있다.

```java
public interface CustomerRepository
        extends JpaRepository<Customer, Long> {
    Customer findByCustomerId(String customerId);
}
```

- `Customer`: 관리할 Entity 클래스
- `Long`: Entity의 기본키 자료형

Spring Data JPA가 인터페이스의 구현체를 자동으로 생성하고 Spring Bean으로 등록하기 때문에 개발자가 구현 클래스를 직접 작성하지 않아도 된다.

#### JpaRepository의 기본 제공 메서드

| 메서드 | 역할 | CRUD |
|---|---|---|
| `save()` | 데이터 저장 및 수정 | Create / Update |
| `findById()` | 기본키로 데이터 조회 | Read |
| `findAll()` | 전체 데이터 조회 | Read |
| `deleteById()` | 기본키로 데이터 삭제 | Delete |
| `count()` | 전체 데이터 개수 조회 | Read |
| `existsById()` | 데이터 존재 여부 확인 | Read |

#### JDBC와 Spring Data JPA 비교 (복습용 예시)

```java
// JDBC 방식
String sql = "SELECT * FROM customer";
PreparedStatement pstmt = connection.prepareStatement(sql);
ResultSet rs = pstmt.executeQuery();
```

```java
// Spring Data JPA 방식
List<Customer> customers = customerRepository.findAll();
```

Spring Data JPA를 사용하면 기본적인 SQL을 직접 작성하지 않고도 데이터를 조회할 수 있다. JDBC 예시는 자원 해제 등을 생략한 비교용 코드이다.

### 5. Query Method

Query Method는 쉽게 말하면 **메서드 이름을 정해진 규칙에 맞게 작성하면 Spring Data JPA가 해당 조건에 맞는 조회 기능을 만들어 주는 방식**이다.

```java
Customer findByCustomerId(String customerId);
```

- `find`: 조회한다.
- `By`: 다음 조건을 기준으로 한다.
- `CustomerId`: Entity의 customerId 필드를 조건으로 사용한다.

의미상 대응되는 SQL:

```sql
SELECT * FROM customer WHERE customer_id = ?;
```

#### Query Method의 주요 키워드 (교재 54p)

| 키워드 | 역할 |
|---|---|
| And | 두 조건을 모두 만족 |
| Or | 두 조건 중 하나 이상 만족 |
| Between | 특정 범위의 데이터 조회 |
| LessThan | 특정 값보다 작은 데이터 조회 |
| GreaterThanEqual | 특정 값보다 크거나 같은 데이터 조회 |
| Like | 문자열 패턴 검색 |
| IsNull | 값이 NULL인 데이터 조회 |
| In | 여러 값 중 하나에 해당하는 데이터 조회 |
| OrderBy | 조회 결과 정렬 |

#### 추가 복습용 예제

```java
// 고객 이름으로 조회
List<Customer> findByCustomerName(String name);

// 고객 ID와 이름으로 조회
Optional<Customer> findByCustomerIdAndCustomerName(
        String customerId, String customerName);

// 고객 이름을 오름차순으로 정렬
List<Customer> findAllByOrderByCustomerNameAsc();
```

#### 주의할 점

Query Method는 데이터베이스의 컬럼명이 아닌 **Entity 클래스의 필드명**을 기준으로 작성한다.

```java
private String customerId;
```

- 올바른 작성: `findByCustomerId(String customerId)`
- 잘못된 작성: `findByCustomerNumber(String customerId)`

Entity에 `customerNumber`라는 필드가 없으므로 Repository 초기화 과정에서 오류가 발생할 수 있다.

### 6. JPA 데이터베이스 자동 초기화

JPA 구현체인 Hibernate는 Entity 클래스에 작성된 정보를 기반으로 데이터베이스 테이블을 생성하거나 변경할 수 있다.

`application.properties`

```properties
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

| 설정 | 동작 | 기존 데이터 |
|---|---|---|
| create | 시작 시 기존 테이블 삭제 후 재생성 | 삭제 |
| create-drop | 시작 시 재생성하고 종료 시 삭제 | 삭제 |
| update | 스키마 변경 사항 반영 | 일반적으로 유지 |
| validate | Entity와 테이블의 구조 검증 | 유지 |
| none | 자동 스키마 관리 기능 사용 안 함 | 유지 |

#### validate와 update의 차이 (교재 58~59p)

기존 Entity에 다음 필드를 추가했다고 가정한다.

```java
@Column
private String customerEmail;
```

기존 DB 테이블에는 `customer_email` 컬럼이 없다.

| 설정 | 예상 결과 |
|---|---|
| validate | 컬럼이 없음을 발견하고 오류 발생. 테이블은 변경하지 않음 |
| update | 새로운 컬럼을 추가하는 SQL 실행 가능 |
| create | 테이블을 삭제하고 새로운 구조로 재생성. 기존 데이터 삭제 |

`validate` 설정에서 예상되는 오류:

```text
SchemaManagementException: Schema-validation: missing column
```

`update` 설정에서 생성될 수 있는 SQL 예시:

```sql
ALTER TABLE customer ADD COLUMN customer_email VARCHAR(255);
```

#### 개발 환경과 운영 환경의 차이

| 환경 | 설정 예시 | 이유 |
|---|---|---|
| 개발 환경 | update | Entity 변경 사항을 쉽게 반영 |
| 초기 실습 환경 | create | 테이블을 초기화하여 테스트 |
| 운영 환경 | validate | 의도하지 않은 자동 스키마 변경 방지 |

운영 환경에서는 `create` 또는 `create-drop`으로 인한 데이터 손실에 주의해야 한다. `update` 역시 모든 종류의 스키마 변경을 안전하게 처리하는 것은 아니다.

**핵심:** `validate`는 검사만 수행하고, `update`는 필요한 스키마 변경을 수행한다.

### 7. Optional

Optional은 쉽게 말하면 **값이 존재할 수도 있고 존재하지 않을 수도 있다는 것을 표현하는 객체**이다.

Java 8에서 도입되었으며, 조회 결과가 없는 경우를 명시적으로 처리할 수 있도록 도와준다.

#### Optional을 사용하지 않는 경우

```java
Customer customer = customerRepository.findByCustomerId("A001");
System.out.println(customer.getCustomerName());
```

고객이 존재하지 않아 `customer`가 `null`이라면 `NullPointerException`이 발생할 수 있다.

#### Optional을 사용하는 경우

```java
public interface CustomerRepository
        extends JpaRepository<Customer, Long> {
    Optional<Customer> findByCustomerId(String customerId);
}
```

| 조회 결과 | Optional 상태 | 확인 방법 |
|---|---|---|
| 고객 존재 | Customer 객체를 포함 | `isPresent()` → true |
| 고객 미존재 | 빈 Optional | `isEmpty()` → true |

#### Optional의 주요 메서드 (추가 복습)

| 메서드 | 역할 |
|---|---|
| `isPresent()` | 값이 존재하는지 확인 |
| `isEmpty()` | 값이 존재하지 않는지 확인 (Java 11 이상) |
| `get()` | 내부에 있는 값 반환 |
| `orElse()` | 값이 없다면 기본값 반환 |
| `orElseThrow()` | 값이 없다면 예외 발생 |
| `ifPresent()` | 값이 있을 때만 특정 작업 실행 |

```java
Optional<Customer> customer = customerRepository.findByCustomerId("A001");

if (customer.isPresent()) {
    System.out.println(customer.get().getCustomerName());
} else {
    System.out.println("고객이 존재하지 않습니다.");
}
```

빈 Optional에서 `get()`을 호출하면 `NoSuchElementException`이 발생한다. Optional을 사용한다고 모든 예외가 자동으로 방지되는 것은 아니다.

**핵심:** Optional은 데이터가 존재하지 않는 상황을 명확하게 처리하도록 도와준다.

### 8. JPA Repository 테스트

Repository 작성 후 데이터가 정상적으로 저장되고 조회되는지 확인하기 위해 JUnit과 AssertJ를 활용한다.

| 어노테이션 | 역할 |
|---|---|
| `@SpringBootTest` | Spring Boot 애플리케이션 환경을 로드하여 테스트 |
| `@Autowired` | Spring Bean을 자동으로 주입 |
| `@Test` | 해당 메서드를 테스트 대상으로 지정 |

AssertJ는 실제 실행 결과가 개발자의 예상과 일치하는지 검증하는 라이브러리이다.

```java
assertThat(addCustomer).isNotNull();
assertThat(addCustomer.getCustomerName()).isEqualTo("스프링");
assertThat(existCustomer).isNotEmpty();
assertThat(notExistOptional).isEmpty();
```

단순히 `System.out.println()`으로 값을 출력하는 것과 달리 AssertJ는 예상 결과와 실제 결과가 다르면 테스트를 실패 처리한다.

### 9. Spring Data JPA 아키텍처 (교재 60p)

```mermaid
flowchart TD
    A[Client / Frontend] <-->|HTTP / JSON| B[Controller / RestController]
    B <--> C[Service / Transactional]
    C <--> D[Repository / Spring Data JPA]
    D <-->|Hibernate / SQL| E[(Database)]
    F[DTO] -. 데이터 전달 .-> B
    G[Entity] -. DB 매핑 .-> D
```

| 구성 요소 | 역할 |
|---|---|
| Controller | 클라이언트 요청을 받고 결과 반환 |
| Service | 실제 서비스의 비즈니스 로직 처리 |
| Repository | 데이터베이스 접근 및 CRUD 수행 |
| Entity | 데이터베이스 테이블과 매핑 |
| DTO | 계층 간 또는 클라이언트와 데이터 전달 |
| Database | 실제 데이터 저장 |

#### Entity와 DTO의 차이

Entity는 데이터베이스와 연결하기 위한 객체이고, DTO(Data Transfer Object)는 데이터를 전달하기 위한 객체이다.

```java
// Entity의 필드 예시
public class Customer {
    private Long id;
    private String customerId;
    private String customerName;
    private String customerEmail;
}
```

```java
// DTO의 필드 예시
public class CustomerDTO {
    private String customerId;
    private String customerName;
}
```

DTO를 사용하면 필요한 데이터만 클라이언트에 전달할 수 있다. 교재에서는 Entity와 DTO의 변환을 위해 ModelMapper와 MapStruct를 소개한다.

#### 고객 조회 기능의 전체 동작 과정 (복습용 예시)

```mermaid
sequenceDiagram
    participant F as Client
    participant C as Controller
    participant S as Service
    participant R as Repository
    participant D as Database
    F->>C: 고객 조회 요청
    C->>S: 조회 기능 호출
    S->>R: findById 호출
    R->>D: SELECT (Hibernate를 통해)
    D-->>R: 조회 데이터
    R-->>S: 조회 결과 (Entity 또는 Optional)
    S-->>C: DTO 반환
    C-->>F: JSON 응답
```

이전에 프론트엔드에서 학습했던 REST API와 연결하면, 프론트엔드는 데이터를 요청하고 백엔드는 Controller, Service, Repository를 거쳐 실제 데이터를 가져와 JSON으로 반환하는 구조이다.

## 오늘 직접 작성한 코드

> 아래는 교재를 기반으로 재구성한 복습용 코드이다. 실제 직접 작성 여부, GitHub 코드와의 일치 여부 및 실행 결과는 확인되지 않았다.

### 1. Customer.java

역할: 고객 데이터를 데이터베이스 테이블에 매핑하는 Entity 클래스

```java
package com.basic.boot.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.Getter;
import lombok.Setter;

@Entity
@Getter
@Setter
public class Customer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true)
    private String customerId;

    @Column
    private String customerName;
}
```

### 2. CustomerRepository.java

역할: 고객 데이터 저장 및 조회

```java
package com.basic.boot.repository;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import com.basic.boot.entity.Customer;

public interface CustomerRepository
        extends JpaRepository<Customer, Long> {
    Optional<Customer> findByCustomerId(String customerId);
}
```

### 3. CustomerRepositoryTest.java

역할: 고객 데이터 저장 및 조회 기능 테스트

```java
package com.basic.boot.repository;

import static org.assertj.core.api.Assertions.assertThat;
import java.util.Optional;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import com.basic.boot.entity.Customer;

@SpringBootTest
public class CustomerRepositoryTest {
    @Autowired
    CustomerRepository customerRepository;

    @Test
    public void customer() {
        // 1. 고객 객체 생성
        Customer customer = new Customer();
        customer.setCustomerId("A001");
        customer.setCustomerName("스프링");

        // 2. 데이터베이스에 고객 저장
        Customer addCustomer = customerRepository.save(customer);
        System.out.println(addCustomer.getCustomerId() + " "
                + addCustomer.getCustomerName());

        // 3. 저장 결과 확인
        assertThat(addCustomer).isNotNull();
        assertThat(addCustomer.getCustomerName()).isEqualTo("스프링");

        // 4. 존재하는 고객 조회
        Optional<Customer> existCustomer = customerRepository
                .findByCustomerId(addCustomer.getCustomerId());
        assertThat(existCustomer).isNotEmpty();

        // 5. 존재하지 않는 고객 조회
        Optional<Customer> notExistOptional = customerRepository
                .findByCustomerId("B001");
        assertThat(notExistOptional).isEmpty();
    }
}
```

#### 코드 실행 순서

| 순서 | 코드 | 역할 |
|---:|---|---|
| 1 | `new Customer()` | 고객 객체 생성 |
| 2 | `setCustomerId()` | 고객 ID 입력 |
| 3 | `setCustomerName()` | 고객 이름 입력 |
| 4 | `save()` | 데이터베이스에 저장 요청 |
| 5 | `isNotNull()` | 저장된 객체 확인 |
| 6 | `isEqualTo()` | 저장된 이름 검증 |
| 7 | `findByCustomerId()` | 고객 조회 |
| 8 | `isNotEmpty()` | 존재하는 고객 검증 |
| 9 | `isEmpty()` | 존재하지 않는 고객 검증 |

#### 예상 실행 결과

DB 연결이 정상이고 초기 DB에 A001과 B001이 없는 상태를 가정한다.

```text
A001 스프링
```

예상 검증 결과: 고객 객체 저장 확인, 고객 이름 일치 확인, A001 고객 존재 확인, B001 고객 미존재 확인 모두 통과. 실제 테스트 실행 결과는 아직 확인하지 않았다.

### 4. application.properties

```properties
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

`ddl-auto=update`는 Entity 변경 사항을 스키마에 반영하기 위한 설정이며, `show-sql=true`는 Hibernate가 생성한 SQL을 확인하기 위한 설정이다.

## 어려웠던 점 & 해결 과정

실제 오류 기록이 없으므로 교재의 오류 사례와 학습 중 혼동하기 쉬운 부분을 중심으로 정리한다.

### 1. Repository의 구현 클래스가 없어도 실행되는 이유

- **문제:** Repository는 인터페이스인데 어떻게 메서드를 실행할 수 있는가?
- **시도:** `JpaRepository` 상속 구조와 Query Method 규칙을 확인한다.
- **해결:** Spring Data JPA가 Repository 구현체를 자동으로 생성하고 Spring Bean으로 등록한다.
- **교훈:** Spring은 객체의 생성과 의존관계 관리뿐 아니라 Repository 구현체 생성도 지원한다.

### 2. validate 설정에서 발생하는 오류

- **문제:** Entity에 `customerEmail`을 추가했지만 DB에 해당 컬럼이 없어 스키마 검증 오류가 발생한다.
- **시도:** `ddl-auto` 설정과 Entity 및 테이블 구조를 비교한다.
- **해결:** 개발용 DB에서 `validate`를 `update`로 변경하여 새 컬럼을 반영할 수 있다.
- **교훈:** `validate`는 검증만 수행하며 `update`는 스키마 변경을 수행한다. 운영 DB에서는 임의로 자동 변경 설정을 적용하지 않는다.

### 3. Customer와 Optional의 차이

- **문제:** 왜 `Customer` 대신 `Optional<Customer>`를 반환하는가?
- **시도:** 조회 결과가 존재하는 경우와 존재하지 않는 경우를 비교한다.
- **해결:** Optional을 사용하여 데이터가 존재하지 않을 가능성을 명시적으로 표현한다.
- **교훈:** 조회 결과가 항상 존재하는 것은 아니므로 존재 여부를 고려하여 코드를 작성한다.

### 4. 테스트 반복 실행 시 발생할 수 있는 오류 (추가 복습)

- **문제:** 유니크 제약조건이 적용된 DB에 A001을 반복 저장하면 중복 오류가 발생할 수 있다.
- **시도:** 이전 테스트에서 저장된 데이터가 남아 있는지 확인한다.
- **해결:** 격리된 테스트 DB, 테스트 데이터 초기화 또는 테스트 트랜잭션 롤백 등을 추가 학습한다.
- **교훈:** 테스트 코드는 반복 실행하더라도 동일한 조건에서 검증할 수 있도록 작성한다.

## 내일 계획 & 아직 모르는 것

### 다음 학습 계획

- [ ] Customer Entity 클래스 직접 작성하기
- [ ] CustomerRepository 인터페이스 직접 작성하기
- [ ] Query Method로 다양한 조회 조건 만들기
- [ ] Optional 주요 메서드 직접 실습하기
- [ ] JUnit과 AssertJ를 활용한 Repository 테스트
- [ ] validate와 update 설정 변경 후 SQL 로그 비교하기
- [ ] Controller, Service, Repository의 관계 복습하기
- [ ] JPA 영속성 컨텍스트 및 Entity 생명주기 학습하기

### 아직 흐릿한 것

- Spring Data JPA가 Repository 구현체를 생성하는 내부 원리
- Entity 객체가 실제로 데이터베이스에 저장되는 시점
- `save()`가 새 Entity와 기존 Entity를 구분하는 기준
- 영속성 컨텍스트(Persistence Context)의 역할
- `@Transactional`의 동작 원리
- DTO와 Entity의 변환 방법

## 오늘의 핵심 요약

| 핵심 개념 | 한 문장으로 정리 |
|---|---|
| Dialect | 데이터베이스에 적합한 SQL 문법을 생성하도록 돕는 기능 |
| Entity | 데이터베이스 테이블과 매핑되는 Java 객체 |
| Primary Key | 각각의 데이터를 구별하는 고유 식별자 |
| Repository | 데이터베이스에 접근하기 위한 인터페이스 |
| JpaRepository | 기본적인 CRUD 기능을 제공하는 인터페이스 |
| Query Method | 메서드 이름을 기반으로 조회 기능을 생성하는 방식 |
| Optional | 값의 존재 여부를 명확하게 표현하는 객체 |
| ddl-auto | 데이터베이스 스키마 자동 관리 설정 |
| AssertJ | 실제 결과와 예상 결과가 일치하는지 검증 |
| DTO | 데이터를 전달하기 위한 객체 |
| Service | 비즈니스 로직을 처리하는 계층 |
| Controller | 클라이언트의 요청과 응답을 처리하는 계층 |

**오늘의 한 줄 정리:** Spring Data JPA를 사용하면 기본적인 SQL을 직접 작성하지 않더라도 Entity와 Repository를 통해 데이터베이스에 접근할 수 있으며, 테스트 코드로 데이터 저장 및 조회가 정상적으로 이루어지는지 검증할 수 있다.
