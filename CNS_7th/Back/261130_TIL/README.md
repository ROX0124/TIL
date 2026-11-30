# [2026-11-30] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.11.30 (월) | 과목: Spring Boot

- 학습 자료: Spring Boot 입문과 활용 p.61~81
- GitHub: [SpringBoot4_Project](https://github.com/ROX0124/SpringBoot4_Project.git)

## 오늘 학습한 주제

Spring Data JPA / 영속성 관리(Persistence Context), Spring Boot Web MVC / REST API

| 학습 범위 | 학습 내용 |
|---|---|
| p.61~63 | EntityManager, 영속성 컨텍스트, Entity 생명주기 |
| p.64~68 | 1차 캐시, 동일성 보장, 쓰기 지연, 변경 감지, Flush |
| p.69~72 | Web MVC, Jackson, 직렬화와 역직렬화 |
| p.73~77 | REST API의 개념, 구성요소, 제약조건 |
| p.78~81 | CRUD 구현, 사용자 정의 Exception |

## 오늘 배운 것 — 나만의 언어로 설명

### 1. EntityManagerFactory와 EntityManager (p.61)

EntityManagerFactory는 쉽게 말하면 **EntityManager를 만들어 주는 공장**이다. EntityManager는 자바 객체와 데이터베이스 사이에서 Entity를 관리하고 데이터를 등록, 조회, 수정, 삭제할 수 있도록 도와주는 관리자이다.

```mermaid
flowchart TD
    A[EntityManagerFactory] --> B[EntityManager 1]
    A --> C[EntityManager 2]
    B --> D[영속성 컨텍스트 1]
    C --> E[영속성 컨텍스트 2]
    D --> F[(Database)]
    E --> F
```

| 구분 | 역할 |
|---|---|
| EntityManagerFactory | EntityManager 생성 |
| EntityManager | Entity 관리 및 DB 접근 |
| Persistence Context | Entity를 관리하는 논리적인 공간 |
| Database | 실제 데이터 저장 |

EntityManagerFactory는 일반적으로 영속성 유닛마다 하나를 생성하여 공유한다. EntityManager는 필요에 따라 생성되며 DB 커넥션을 이용한다. JPA의 데이터 변경 작업은 트랜잭션 안에서 수행해야 한다.

### 2. 영속성 컨텍스트(Persistence Context) (p.62)

영속성 컨텍스트란 쉽게 말하면 **JPA가 Entity 객체를 관리하는 공간**이다. JPA는 객체의 변경 사항을 관리하고 필요한 시점에 데이터베이스와 동기화한다.

```java
User user = new User();
user.setName("Spring");
em.persist(user);
```

1. `new User()`로 자바 객체를 생성한다.
2. `setName()`으로 값을 설정한다.
3. `persist()`로 객체를 영속성 컨텍스트의 관리 대상으로 등록한다.
4. Flush를 통해 변경 사항을 DB에 반영한다.

단순히 객체를 생성하는 것과 JPA가 해당 객체를 관리하는 것은 서로 다른 개념이다. 위 코드는 EntityManager와 트랜잭션이 준비된 상황의 개념 예시이며, 실제 저장 시 필수 필드도 설정해야 한다.

### 3. Entity의 생명주기 (p.63)

```mermaid
flowchart TD
    A[비영속 New] -->|persist| B[영속 Managed]
    B -->|detach| C[준영속 Detached]
    B -->|remove| D[삭제 Removed]
```

| 상태 | 의미 | 관련 코드 |
|---|---|---|
| 비영속 | JPA가 관리하지 않는 새로운 객체 | `new User()` |
| 영속 | JPA가 관리하는 객체 | `em.persist(user)` |
| 준영속 | 관리되다가 관리 대상에서 분리된 객체 | `em.detach(user)` |
| 삭제 | DB에서 삭제하도록 표시된 객체 | `em.remove(user)` |

```java
User user = new User(); // 비영속
em.persist(user);       // 영속
em.detach(user);        // 준영속
```

영속 상태의 Entity는 JPA의 변경 감지 기능을 적용받을 수 있다.

### 4. 영속성 컨텍스트의 관리 전략 (p.64~67)

| 기능 | 의미 |
|---|---|
| 1차 캐시 | 관리 중인 Entity를 저장하고 재사용 |
| 동일성 보장 | 동일한 Entity 인스턴스를 반환 |
| 쓰기 지연 | SQL 실행을 필요한 시점까지 지연 |
| 변경 감지 | Entity 변경 사항을 자동으로 감지 |
| 지연 로딩 | 연관 데이터를 필요한 시점에 조회 |

#### 4-1. 1차 캐시(First Level Cache)

1차 캐시는 쉽게 말하면 JPA가 관리 중인 Entity를 다시 사용하기 위해 저장하는 공간이다.

```java
User user1 = em.find(User.class, 1L);
User user2 = em.find(User.class, 1L);
```

같은 영속성 컨텍스트에서 해당 Entity가 처음에는 캐시에 없다고 가정하면 다음과 같이 동작한다.

```text
첫 번째 조회 → 1차 캐시 확인 → DB 조회 → 1차 캐시에 저장
두 번째 조회 → 1차 캐시 확인 → 저장된 Entity 반환
```

두 번째 조회에서는 일반적으로 DB에 다시 접근하지 않아도 된다.

#### 4-2. 동일성 보장(Identity)

같은 영속성 컨텍스트에서 같은 식별자로 존재하는 Entity를 조회하면 동일한 객체 인스턴스를 반환한다.

```java
User user1 = em.find(User.class, 1L);
User user2 = em.find(User.class, 1L);
System.out.println(user1 == user2);
```

예상 결과: `true`

단순히 두 객체의 값이 같은 것이 아니라 같은 객체를 참조한다는 의미이다.

#### 4-3. 쓰기 지연(Transactional Write-Behind)

쓰기 지연이란 쉽게 말하면 SQL 실행을 바로 하지 않고 필요한 시점까지 모아 두는 기능이다.

```java
transaction.begin();
em.persist(user1);
em.persist(user2);
transaction.commit();
```

```text
persist(user1) ─┐
               ├→ 쓰기 지연 SQL 저장소 → Flush → DB
persist(user2) ─┘
```

교재 p.65에서는 SQL을 모아 두었다가 커밋 시 Flush를 통해 DB에 전달하는 과정을 설명한다.

보충: 모든 INSERT가 반드시 커밋까지 지연되는 것은 아니다. 기본키 생성 전략이 `IDENTITY`인 경우 등에는 INSERT가 더 일찍 실행될 수 있다.

#### 4-4. 변경 감지(Dirty Checking)

변경 감지는 쉽게 말하면 JPA가 관리하는 객체의 값이 변경되었을 때 이를 감지하여 UPDATE SQL을 생성하는 기능이다.

```java
transaction.begin();
User user = em.find(User.class, 1L);
user.setName("Spring Boot");
transaction.commit();
```

위 코드는 직접 UPDATE SQL을 작성하지 않아도 영속 상태의 Entity의 변경 사항을 DB에 반영할 수 있다.

1. 최초 조회 시 상태를 스냅샷으로 저장한다.
2. Entity의 값을 변경한다.
3. Flush 시 스냅샷과 현재 상태를 비교한다.
4. 변경 사항이 있다면 UPDATE SQL을 생성한다.
5. SQL을 DB에 전달한다.

| 최초 스냅샷 | 현재 Entity |
|---|---|
| id: 1 | id: 1 |
| name: Spring | name: Spring Boot |

예상 SQL(개념 예시):

```sql
UPDATE user SET name = 'Spring Boot' WHERE id = 1;
```

실제 SQL은 매핑과 Hibernate 설정에 따라 달라질 수 있다.

#### 4-5. 지연 로딩(Lazy Loading)

연관된 Entity의 데이터를 처음부터 모두 조회하지 않고 필요한 시점에 조회하는 방식이다. 예를 들어 사용자 정보만 먼저 조회한 후 주문 정보에 접근할 때 주문 정보를 조회할 수 있다.

교재 p.64에서 관리 전략 중 하나로 소개되었으며 구체적인 구현은 추가 복습이 필요하다.

#### 4-6. Entity 삭제

```java
User user = em.find(User.class, 1L);
em.remove(user);
```

`remove()`를 호출하면 Entity를 삭제 대상으로 처리하고 이후 Flush 시 DELETE SQL을 실행한다.

### 5. Flush (p.68)

Flush란 쉽게 말하면 **영속성 컨텍스트의 변경 내용을 DB와 동기화하는 작업**이다. 변경 감지를 수행하고 쓰기 지연 SQL 저장소에 있는 등록, 수정, 삭제 쿼리를 DB에 전송한다.

| Flush 발생 시점 | 설명 |
|---|---|
| `em.flush()` | 개발자가 직접 호출 |
| 트랜잭션 Commit | 자동으로 Flush 실행 |
| JPQL 쿼리 실행 | 기본 AUTO 모드에서 필요한 경우 실행 |

#### Flush와 Commit의 차이

| 구분 | Flush | Commit |
|---|---|---|
| 역할 | 변경 내용을 DB와 동기화 | 트랜잭션 작업 확정 |
| SQL 실행 | O | 필요한 Flush 후 확정 |
| Rollback | 트랜잭션 진행 중 가능 | 성공적으로 종료된 후에는 불가능 |
| 영속성 컨텍스트 초기화 | X | 관리 범위에 따라 달라짐 |

Flush를 호출한다고 영속성 컨텍스트가 비워지는 것은 아니며, SQL이 실행되었다고 트랜잭션이 확정된 것도 아니다.

### 6. Spring Boot Web MVC (p.69~70)

Spring Boot Web MVC는 쉽게 말하면 클라이언트의 HTTP 요청을 처리하고 결과를 응답하는 기능이다. Spring Boot는 `WebMvcAutoConfiguration`을 통해 필요한 MVC 설정을 자동으로 제공한다.

추가 설정이 필요한 경우 `WebMvcConfigurer`를 구현할 수 있다.

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
}
```

### 7. @RestController (p.71~72)

`@RestController`는 쉽게 말하면 HTML 화면 대신 반환값을 HTTP 응답 본문에 담는 Controller이다.

```text
@RestController = @Controller + @ResponseBody
```

| 어노테이션 | 역할 |
|---|---|
| `@Controller` | 클라이언트 요청 처리 |
| `@ResponseBody` | 반환값을 HTTP 응답 본문에 담음 |
| `@RestController` | 위 두 기능을 함께 제공 |
| `@RequestBody` | HTTP 요청 본문을 자바 객체로 변환 |
| `@PathVariable` | URL 경로의 변수 값을 전달받음 |

### 8. Jackson과 직렬화, 역직렬화 (p.71~72)

Jackson은 쉽게 말하면 **Java 객체와 JSON 사이에서 변환을 수행하는 라이브러리**이다.

```text
Java Object ── 직렬화(Serialization) ──→ JSON
Java Object ←─ 역직렬화(Deserialization) ─ JSON
```

| 구분 | 변환 방향 | 관련 어노테이션 |
|---|---|---|
| 직렬화 | Java → JSON | `@ResponseBody` |
| 역직렬화 | JSON → Java | `@RequestBody` |

클라이언트 요청 예시:

```json
{
  "name": "Spring",
  "email": "spring@example.com"
}
```

```java
@PostMapping("/users")
public User create(@RequestBody User user) {
    return userRepository.save(user);
}
```

1. 클라이언트가 JSON 데이터를 전송한다.
2. `@RequestBody`를 통해 요청 본문을 읽는다.
3. Jackson을 사용하는 HTTP 메시지 컨버터가 JSON을 User 객체로 변환한다.
4. Repository의 `save()`를 실행한다.
5. 반환된 User 객체를 JSON으로 변환한다.
6. 클라이언트에게 응답한다.

개발자가 직접 JSON 문자열을 분리하거나 생성할 필요가 없다.

### 9. REST API (p.73~75)

- API(Application Programming Interface): 서로 다른 프로그램이 정해진 규칙으로 기능이나 데이터를 주고받도록 하는 인터페이스.
- REST(Representational State Transfer): HTTP의 특성을 활용하는 분산 시스템 설계 아키텍처 스타일.
- RESTful API: REST의 아키텍처 원칙을 충족하는 API. 단순히 HTTP로 JSON을 주고받는다고 모든 원칙을 충족하는 것은 아니다.

REST가 필요한 이유:

- 프론트엔드와 백엔드를 분리할 수 있다.
- 웹 브라우저, 모바일 앱, 외부 서비스에서 데이터를 공유할 수 있다.
- 기능별로 시스템을 분리하고 유지보수성과 확장성을 높일 수 있다.

```mermaid
flowchart TD
    A[웹 브라우저] --> D[Spring Boot REST API]
    B[모바일 앱] --> D
    C[외부 서비스] --> D
    D --> E[(Database)]
```

### 10. REST의 구성요소 (p.76)

REST에서는 URI로 자원을 표현하고 HTTP Method로 자원에 수행할 행위를 표현한다.

| Method | CRUD | URI | 역할 |
|---|---|---|---|
| POST | Create | `/users` | 사용자 등록 |
| GET | Read | `/users` | 전체 사용자 조회 |
| GET | Read | `/users/1` | 개별 사용자 조회 |
| PUT | Update | `/users/1` | 자원 전체 수정·대체 |
| DELETE | Delete | `/users/1` | 사용자 삭제 |

URI에는 동사보다 자원을 나타내는 명사를 사용하는 것이 좋다.

```text
권장하지 않는 방식: GET /getUsers, POST /createUser
권장하는 방식: GET /users, POST /users, DELETE /users/1
```

같은 URI라도 HTTP Method가 다르면 서로 다른 기능을 수행할 수 있다.

### 11. REST의 제약조건 (p.77)

| 제약조건 | 의미 |
|---|---|
| Client / Server | 클라이언트와 서버의 역할 분리 |
| Stateless | 이전 요청의 클라이언트 상태에 의존하지 않고 요청 처리 |
| Cache | HTTP 캐시 기능 활용 |
| Layered System | 서버를 여러 계층으로 구성 가능 |
| Uniform Interface | 일관된 인터페이스를 통해 자원 접근 |

Stateless는 서버에 데이터를 저장하지 않는다는 의미가 아니다. 각 요청을 처리할 때 이전 요청의 클라이언트 상태에 의존하지 않는다는 의미이다.

교재의 Uniform Interface에는 자원의 식별, 자기 서술적 메시지, 하이퍼링크를 통한 상태 전이(HATEOAS) 등이 포함된다.

## 오늘 직접 작성한 코드

> 실제 작성 여부를 확인하지 못했으므로 아래는 교재 p.78~81을 바탕으로 정리한 복습용 코드이다. 주요 import를 보충하였으며 조회 메서드는 교재의 `@RequestMapping` 대신 `@GetMapping`을 사용하였다.

### 1. 프로젝트 패키지 구조

```text
src/main/java/com/basic/boot/
├── entity/
│   └── User.java
├── repository/
│   └── UserRepository.java
├── controller/
│   └── UserRestController.java
└── exception/
    └── BusinessException.java
```

### 2. User.java (p.78)

```java
package com.basic.boot.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import org.hibernate.annotations.CreationTimestamp;
import java.time.LocalDateTime;

@Entity
@Getter
@Setter
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false, updatable = false)
    @CreationTimestamp
    private LocalDateTime createdAt = LocalDateTime.now();
}
```

| 코드 | 의미 |
|---|---|
| `@Entity` | DB에 매핑할 Entity 지정 |
| `@Id` | 기본키 지정 |
| `@GeneratedValue` | 기본키 자동 생성 |
| `GenerationType.IDENTITY` | DB의 기본키 생성 기능 사용 |
| `@Getter`, `@Setter` | Lombok으로 Getter, Setter 생성 |
| `nullable = false` | NULL을 허용하지 않도록 매핑 |
| `unique = true` | 중복 값을 허용하지 않도록 매핑 |
| `updatable = false` | JPA가 생성하는 UPDATE 문에서 제외 |
| `@CreationTimestamp` | Entity 생성 시각 자동 기록 |

### 3. UserRepository.java (p.78)

```java
package com.basic.boot.repository;

import com.basic.boot.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByName(String name);
}
```

`User`는 관리할 Entity 클래스, `Long`은 기본키의 자료형이다. JpaRepository를 상속하면 기본 CRUD 메서드를 직접 구현하지 않아도 사용할 수 있다.

| 메서드 | 역할 |
|---|---|
| `save()` | Entity 저장 또는 수정 |
| `findById()` | 기본키로 조회 |
| `findAll()` | 전체 조회 |
| `delete()` | Entity 삭제 |
| `findByName()` | 이름 기준 조회 쿼리 메서드 |

`Optional<User>`는 조회 결과가 없을 수 있음을 명시한다. 단일 결과를 기대하는 `findByName()`에서 여러 사용자가 같은 이름을 가진 경우 예외가 발생할 수 있다.

### 4. UserRestController.java (p.79~80)

```java
package com.basic.boot.controller;

import com.basic.boot.entity.User;
import com.basic.boot.repository.UserRepository;
import com.basic.boot.exception.BusinessException;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
public class UserRestController {
    @Autowired
    private UserRepository userRepository;

    // 사용자 등록
    @PostMapping("/users")
    public User create(@RequestBody User user) {
        return userRepository.save(user);
    }

    // 사용자 개별 조회
    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        return userRepository.findById(id)
                .orElseThrow(() -> new BusinessException(
                        "User Not Found", HttpStatus.NOT_FOUND));
    }

    // 사용자 전체 조회
    @GetMapping(value = "/users", produces = "application/json")
    public List<User> getUsers() {
        return userRepository.findAll();
    }

    // 사용자 수정
    @PutMapping("/users/{id}")
    public User updateUser(@PathVariable Long id,
                           @RequestBody User userDetail) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new BusinessException(
                        "User Not Found", HttpStatus.NOT_FOUND));
        user.setName(userDetail.getName());
        user.setEmail(userDetail.getEmail());
        return userRepository.save(user);
    }

    // 사용자 삭제
    @DeleteMapping("/users/{id}")
    public ResponseEntity<?> deleteUser(@PathVariable Long id) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new BusinessException(
                        "User Not Found", HttpStatus.NOT_FOUND));
        userRepository.delete(user);
        return ResponseEntity.ok().build();
    }
}
```

#### CRUD 기능별 실행 원리

| 기능 | 실행 과정 |
|---|---|
| POST | JSON을 User 객체로 변환한 후 `save()`로 저장 |
| GET (개별) | `@PathVariable`로 id를 받아 `findById()`로 조회 |
| GET (전체) | `findAll()`을 호출하여 List 반환 |
| PUT | 기존 사용자 조회 → 이름·이메일 변경 → `save()` |
| DELETE | 기존 사용자 조회 → `delete()` → HTTP 200 반환 |

### 5. BusinessException.java (p.81)

```java
package com.basic.boot.exception;

import org.springframework.http.HttpStatus;
import lombok.Getter;

@Getter
public class BusinessException extends RuntimeException {
    private static final long serialVersionUID = 1L;
    private String message;
    private HttpStatus httpStatus;

    public BusinessException(String message) {
        this(message, HttpStatus.EXPECTATION_FAILED);
    }

    public BusinessException(String message, HttpStatus httpStatus) {
        this.message = message;
        this.httpStatus = httpStatus;
    }
}
```

BusinessException은 개발자가 서비스의 상황에 맞게 직접 정의한 예외 클래스이다.

```java
.orElseThrow(() -> new BusinessException(
    "User Not Found", HttpStatus.NOT_FOUND
));
```

사용자를 조회했지만 존재하지 않는 경우 예외를 발생시킨다.

| 상태 코드 | 의미 |
|---|---|
| 200 OK | 요청 성공 |
| 201 Created | 데이터 생성 성공 |
| 400 Bad Request | 잘못된 요청 |
| 404 Not Found | 요청 자원 없음 |
| 417 Expectation Failed | 요청의 Expect 조건을 충족할 수 없음 |
| 500 Internal Server Error | 서버 내부 오류 |

**주의:** BusinessException에 `HttpStatus.NOT_FOUND`를 저장하는 것만으로 실제 HTTP 응답이 404가 되는 것은 아니다. `@ExceptionHandler` 등 별도의 예외 처리 방식이 필요하다. 이 부분은 오늘 교재 범위 이후의 학습 내용이다. 교재의 등록 메서드는 별도의 상태 코드를 지정하지 않아 정상 등록 시 기본적으로 HTTP 200을 반환한다.

### 6. REST API 실행 테스트 (예상 결과)

서버가 localhost:8080에서 실행되고, 등록 및 조회가 성공한다고 가정한 복습 시나리오이다. 실제로 실행하지는 않았다.

#### POST /users — 사용자 등록

Request Body (Content-Type: application/json):

```json
{
  "name": "Spring",
  "email": "spring@example.com"
}
```

예상 응답 (200 OK):

```json
{
  "id": 1,
  "name": "Spring",
  "email": "spring@example.com",
  "createdAt": "2026-11-30T10:00:00"
}
```

id와 생성 시각은 예시이며 실제 값은 DB와 실행 시점에 따라 달라진다.

#### GET /users — 전체 사용자 조회

예상 응답 (200 OK):

```json
[
  {
    "id": 1,
    "name": "Spring",
    "email": "spring@example.com",
    "createdAt": "2026-11-30T10:00:00"
  }
]
```

#### GET /users/1 — 개별 사용자 조회

예상 응답은 등록 시 반환된 User JSON과 같다.

#### PUT /users/1 — 사용자 수정

Request Body:

```json
{
  "name": "Spring Boot",
  "email": "boot@example.com"
}
```

예상 응답 (200 OK):

```json
{
  "id": 1,
  "name": "Spring Boot",
  "email": "boot@example.com",
  "createdAt": "2026-11-30T10:00:00"
}
```

#### DELETE /users/1 — 사용자 삭제

예상 응답: HTTP 200 OK, 응답 본문 없음.

### 7. 전체 실행 흐름

```mermaid
flowchart TD
    A[Client - Postman / Frontend] -->|HTTP 요청| B[UserRestController]
    B --> C[UserRepository]
    C --> D[JPA / Hibernate]
    D --> E[(Database)]
    E -.-> D
    D -.-> C
    C -.-> B
    B -.->|HTTP / JSON 응답| A
```

교재 p.78~80의 실습은 Controller에서 Repository를 직접 호출하는 구조이다.

## 어려웠던 점 & 해결 과정

### 1. 영속성 컨텍스트와 데이터베이스의 차이

- 문제: 객체 생성과 데이터베이스 저장의 차이가 혼동될 수 있다.
- 시도: `new`, `persist()`, `flush()`, `commit()`의 역할을 구분한다.
- 해결: 객체 생성, 영속성 관리, DB 동기화, 트랜잭션 확정은 서로 다른 과정임을 정리한다.
- 교훈: JPA를 이해하려면 SQL뿐 아니라 Entity의 상태도 알아야 한다.

### 2. @RequestBody와 @ResponseBody의 차이

- 문제: 데이터 변환 방향이 혼동될 수 있다.
- 시도: 클라이언트와 서버 사이의 요청·응답 흐름을 구분한다.
- 해결: RequestBody는 JSON → Java 객체, ResponseBody는 반환값 → 응답 본문에 사용한다.
- 교훈: Request는 들어오는 요청, Response는 나가는 응답이다.

### 3. Flush와 Commit의 차이

- 문제: Flush가 실행되면 DB 작업이 확정된다고 생각하기 쉽다.
- 시도: SQL 실행 시점과 트랜잭션 종료 시점을 구분한다.
- 해결: Flush는 동기화, Commit은 트랜잭션 확정이다.
- 교훈: SQL이 실행되는 것과 트랜잭션이 확정되는 것은 다르다.

### 4. 동일한 URL에서 서로 다른 기능을 처리하는 방법

- 문제: 기능마다 다른 URL을 만들어야 한다고 생각하기 쉽다.
- 시도: URI와 HTTP Method의 역할을 구분한다.
- 해결: URI는 자원을, HTTP Method는 행위를 나타낸다.
- 교훈: REST API는 자원 중심으로 설계한다.

## 내일 계획 & 아직 모르는 것

### 내일 이어서 할 내용

- [ ] User Entity와 Repository 직접 타이핑하기
- [ ] REST Controller의 CRUD 메서드 직접 작성하기
- [ ] Postman으로 HTTP 요청 테스트하기
- [ ] 콘솔에서 JPA가 생성하는 SQL 확인하기
- [ ] 존재하지 않는 사용자 조회 시 예외 처리 확인하기
- [ ] 사용자 정의 Exception을 HTTP 응답과 연결하는 방법 학습하기

### 아직 흐릿한 것

- EntityManager와 JpaRepository의 내부적인 관계
- `save()`를 호출하지 않아도 변경 감지가 동작하는 조건
- 트랜잭션 시작 및 종료 시점
- 지연 로딩의 구체적인 작동 원리
- BusinessException이 실제 HTTP 상태 코드로 전달되는 과정
- Controller와 Service 계층을 분리하는 방법

---

## 오늘의 핵심 요약

| 핵심 키워드 | 한 줄 정리 |
|---|---|
| EntityManager | Entity를 관리하는 객체 |
| Persistence Context | JPA가 Entity를 관리하는 논리적인 공간 |
| 1차 캐시 | 관리 중인 Entity를 저장하고 재사용하는 공간 |
| Dirty Checking | Entity 변경 내용을 자동으로 감지하는 기능 |
| Flush | 영속성 컨텍스트 변경 내용을 DB와 동기화 |
| Commit | 트랜잭션 작업 확정 |
| Jackson | Java 객체와 JSON 사이의 변환 처리 |
| RequestBody | 요청 본문을 Java 객체로 변환 |
| ResponseBody | 반환값을 HTTP 응답 본문에 전달 |
| RestController | 데이터 응답 중심의 Controller |
| REST API | 자원과 HTTP Method 중심으로 설계하는 API |
| JpaRepository | 기본적인 DB 접근 기능을 제공하는 인터페이스 |
| BusinessException | 개발자가 직접 정의한 예외 클래스 |

**오늘의 핵심은 JPA가 내부적으로 Entity를 어떻게 관리하는지 이해하고, Spring Boot에서 이러한 Entity를 REST API를 통해 클라이언트와 어떻게 주고받는지 연결하여 이해하는 것이다.**
