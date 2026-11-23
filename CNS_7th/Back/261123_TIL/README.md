# [Backend Day 6] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.11.23 (월) | 과목: Spring Framework

## 오늘 학습한 주제

**Spring Java Config와 MyBatis-Spring 연동**

- 학습 자료: 스프링프레임워크입문과활용 PDF p.70~90
- GitHub: https://github.com/ROX0124/SpringFramework5_Project.git

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Spring Java Config (p.70~74)

**Java Config는 쉽게 말하면 XML 파일 대신 Java 코드를 사용하여 Spring Bean을 설정하는 방법이다.**

기존에는 Spring Bean을 XML 파일에 등록했지만, Java Config를 사용하면 어노테이션을 통해 객체를 등록하고 의존관계를 설정할 수 있다.

주요 어노테이션은 다음과 같다.

| 어노테이션 | 역할 |
|---|---|
| `@Configuration` | Spring 설정 클래스임을 알림 |
| `@Bean` | 메서드에서 반환하는 객체를 Bean으로 등록 |
| `@ComponentScan` | 지정된 패키지에서 Bean 등록 대상 클래스를 검색 |
| `@Autowired` | 필요한 Bean을 자동으로 주입 |
| `@Qualifier` | 동일한 타입의 Bean이 여러 개일 때 주입 대상을 지정 |

**@Bean과 @ComponentScan의 차이**

- `@Bean`: 개발자가 설정 클래스의 메서드를 통해 객체를 등록한다.
- `@ComponentScan`: Spring이 지정된 패키지를 검색하여 Bean 등록 대상 클래스를 자동으로 찾는다.

Java Config를 사용하는 이유는 설정 정보를 Java 코드로 관리하여 객체 간 의존관계를 명확하게 표현하고, XML 설정에 대한 의존도를 줄이기 위해서이다.

### 2. Properties 파일을 이용한 설정 분리 (p.75~76)

**Properties 파일은 쉽게 말하면 프로그램에서 사용하는 설정값을 별도의 파일로 관리하는 방법이다.**

예를 들어 데이터베이스 연결 정보는 개발 환경이나 운영 환경에 따라 달라질 수 있다.

이러한 설정을 Java 코드에 직접 작성하면 환경이 변경될 때마다 코드를 수정해야 한다.

Properties 파일을 사용하면 설정값을 코드와 분리하여 관리할 수 있다.

```properties
db.driverClass=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://localhost:3306/testdb
db.username=example
db.password=example
```

위 내용은 현대 MySQL JDBC 드라이버 이름을 사용한 설명용 예시이다.

XML 설정에서는 `${}`를 사용하여 Properties 파일에 저장된 값을 참조할 수 있다.

```xml
<property name="url" value="${db.url}" />
```

**정리**

- Properties 파일: 설정값을 저장하는 파일
- `${db.url}`: 설정 파일에 있는 값을 참조하는 표현식
- 장점: 환경별 설정 변경과 유지보수가 쉬워진다.

실제 비밀번호나 API 키 등의 민감한 정보는 공개 GitHub 저장소에 업로드하지 않도록 주의해야 한다.

### 3. MyBatis의 개념과 특징 (p.77~80)

**MyBatis는 쉽게 말하면 Java 프로그램에서 SQL을 실행하고, 데이터베이스 조회 결과를 Java 객체로 변환하는 작업을 도와주는 프레임워크이다.**

기존 JDBC에서는 데이터베이스 연결, SQL 실행, 결과 처리, 자원 정리 등의 코드를 직접 작성해야 한다.

MyBatis는 이러한 반복 작업을 줄이고 SQL문을 Java 코드와 분리하여 관리할 수 있도록 한다.

**MyBatis의 주요 특징**

- SQL을 Mapper XML 파일에 작성할 수 있다.
- SQL 실행에 필요한 반복적인 JDBC 코드를 줄여준다.
- SQL 실행 결과를 Java 객체로 매핑할 수 있다.
- 개발자가 SQL을 직접 작성하고 제어할 수 있다.

예를 들어 회원 정보를 조회하는 SQL은 다음과 같이 작성할 수 있다.

```xml
<select id="findById"
        parameterType="int"
        resultType="com.example.UserVO">

    SELECT id, name
    FROM users
    WHERE id = #{id}

</select>
```

여기서 `#{id}`는 전달받은 값을 SQL 파라미터에 바인딩하는 표현식이다.

**정리**

MyBatis를 사용하면 SQL 작성과 Java 비즈니스 로직을 분리하고, 데이터베이스 작업에서 반복되는 코드를 줄일 수 있다.

### 4. MyBatis의 주요 컴포넌트 (p.81~84)

MyBatis에서는 설정 파일과 여러 객체가 역할을 나누어 SQL을 실행한다.

| 컴포넌트 | 역할 |
|---|---|
| SqlMapConfig.xml | MyBatis의 환경과 Mapper 등을 설정 |
| SqlSessionFactoryBuilder | 설정 정보를 읽어 SqlSessionFactory 생성 |
| SqlSessionFactory | SqlSession 객체 생성 |
| SqlSession | SQL 실행 및 트랜잭션 관련 작업 |
| Mapper XML | 실제 SQL문과 매핑 정보 정의 |

**동작 순서**

```text
MyBatis 설정 파일
        ↓
SqlSessionFactoryBuilder
        ↓
SqlSessionFactory
        ↓
SqlSession
        ↓
Mapper XML의 SQL 실행
        ↓
Database
```

**SqlSessionFactory와 SqlSession의 차이**

- `SqlSessionFactory`: SQL 실행에 필요한 세션을 생성하는 역할
- `SqlSession`: 실제 SQL 실행을 담당하는 역할

여기서 주의할 점은 일반적인 `SqlSession` 객체가 Thread-Safe하지 않다는 것이다.

따라서 여러 스레드가 하나의 SqlSession을 공유하지 않도록 관리해야 한다.

### 5. MyBatis-Spring 연동 (p.85~87)

**MyBatis-Spring은 쉽게 말하면 MyBatis를 Spring의 Bean 관리 및 의존성 주입 기능과 연결하는 기술이다.**

MyBatis를 단독으로 사용하면 SqlSession의 생성과 자원 관리 등을 직접 신경 써야 한다.

Spring과 연동하면 이러한 작업을 더 편리하게 관리할 수 있다.

주요 컴포넌트는 다음과 같다.

**① SqlSessionFactoryBean**

- Spring 환경에서 SqlSessionFactory를 생성하도록 돕는다.
- DataSource와 Mapper 등의 설정 정보를 사용한다.
- Spring Bean으로 등록하여 관리할 수 있다.

**② SqlSessionTemplate**

- SqlSession 인터페이스를 구현한 클래스이다.
- SQL 실행에 사용된다.
- Thread-Safe하게 사용할 수 있다.
- Spring의 트랜잭션 및 세션 관리 기능과 연동된다.

**SqlSession과 SqlSessionTemplate의 차이**

| 구분 | SqlSession | SqlSessionTemplate |
|---|---|---|
| 사용 환경 | MyBatis | MyBatis-Spring |
| SQL 실행 | 가능 | 가능 |
| Thread-Safe | X | O |
| 세션 관리 | 직접 관리 필요 | Spring과 연동하여 관리 |

Spring 프로젝트에서는 SqlSessionTemplate을 통해 SQL을 실행하고 세션을 관리하는 방식이 사용된다.

### 6. Layered Architecture (p.88~90)

**Layered Architecture는 쉽게 말하면 프로그램을 역할에 따라 여러 계층으로 나누어 개발하는 구조이다.**

하나의 클래스가 모든 작업을 수행하면 코드가 복잡해지고 수정하기 어려워질 수 있다.

따라서 사용자 요청 처리, 비즈니스 로직, 데이터베이스 접근 등을 분리한다.

**① Presentation Layer**

- 사용자 요청을 받는 계층
- 요청을 적절한 서비스에 전달
- 처리 결과를 사용자에게 응답
- 대표적인 구성요소: Controller

**② Service Layer**

- 비즈니스 로직을 처리하는 계층
- 업무 규칙과 처리 절차를 담당
- 여러 데이터 처리 작업을 조합
- 대표적인 구성요소: Service

**③ Data Access Layer**

- 데이터베이스에 접근하는 계층
- SQL을 실행하고 조회 결과를 반환
- 대표적인 구성요소: DAO, Mapper

**전체 처리 흐름**

```text
사용자 요청
    ↓
Controller
(Presentation Layer)
    ↓
Service
(Service Layer)
    ↓
DAO / Mapper
(Data Access Layer)
    ↓
Database
```

처리된 데이터는 반대 방향으로 전달되어 최종적으로 사용자에게 응답된다.

**계층을 나누는 이유**

- 각 클래스의 책임을 명확하게 구분할 수 있다.
- 코드의 유지보수와 기능 변경이 쉬워진다.
- 각 계층을 독립적으로 테스트하기 편리하다.
- 여러 개발자가 역할을 나누어 작업할 수 있다.

## 오늘 직접 작성한 코드

※ 아래 코드는 교재 내용을 기반으로 정리한 복습용 예제이다. GitHub에 작성된 실제 코드와 실행 결과는 아직 대조하지 않았다.

### 1. Java Config를 이용한 Bean 등록

**HelloConfig.java**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class HelloConfig {

    @Bean
    public Printer printer() {
        return new ConsolePrinter();
    }

    @Bean
    public Hello hello() {
        Hello hello = new Hello();

        hello.setName("Spring");
        hello.setPrinter(printer());

        return hello;
    }
}
```

**코드 설명**

1. `@Configuration`을 사용하여 Spring 설정 클래스를 선언한다.
2. `@Bean`으로 Printer 객체를 등록한다.
3. Hello 객체를 생성한다.
4. `setName()`과 `setPrinter()`를 통해 값을 설정하고 객체를 연결한다.
5. 생성된 Hello 객체를 Spring Bean으로 등록한다.

이 예제는 Hello, Printer, ConsolePrinter 클래스가 구현되어 있다는 전제하에 동작한다.

### 2. MyBatis Mapper XML 작성

**UserMapper.xml**

```xml
<mapper namespace="userMapper">

    <select id="findById"
            parameterType="int"
            resultType="com.example.UserVO">

        SELECT id, name
        FROM users
        WHERE id = #{id}

    </select>

</mapper>
```

**코드 설명**

- `namespace`: Mapper를 구분하는 이름
- `id`: SQL문의 식별자
- `parameterType`: SQL에 전달하는 파라미터의 타입
- `resultType`: 조회 결과를 변환할 Java 객체 타입
- `#{id}`: SQL에 전달한 파라미터를 바인딩하는 표현식

### 3. SqlSessionTemplate을 이용한 SQL 실행

```java
public UserVO findById(int id) {

    return sqlSession.selectOne(
        "userMapper.findById", id
    );
}
```

**코드 설명**

1. `findById()` 메서드가 회원 번호를 전달받는다.
2. `selectOne()`을 호출한다.
3. `userMapper.findById`에 해당하는 SQL을 실행한다.
4. 조회 결과를 UserVO 객체로 반환한다.

`sqlSession`은 사전에 주입된 SqlSessionTemplate 객체라고 가정한다.

## 어려웠던 점 & 해결 과정

### 1. @Bean과 @ComponentScan의 차이

- **문제:** 두 어노테이션 모두 Spring Bean 등록에 사용되어 차이를 구분하기 어렵다.
- **시도:** Bean을 등록하는 방법을 기준으로 비교했다.
- **해결:** @Bean은 메서드로 객체를 명시적으로 등록하고, @ComponentScan은 패키지를 검색한다는 차이를 정리했다.
- **교훈:** Spring에서 Bean을 등록하는 방법과 의존성을 주입하는 방법은 구분해서 이해해야 한다.

### 2. SqlSession과 SqlSessionTemplate의 차이

- **문제:** 두 객체 모두 SQL 실행에 사용되므로 역할이 비슷해 보인다.
- **시도:** 일반 MyBatis와 MyBatis-Spring의 사용 환경을 비교했다.
- **해결:** SqlSessionTemplate은 Spring과 연동하여 세션과 트랜잭션 관리를 지원하며 Thread-Safe하다는 차이를 확인했다.
- **교훈:** SQL 실행 기능뿐 아니라 객체의 관리 방식도 중요하다.

### 3. 계층형 아키텍처의 역할 구분

- **문제:** Controller, Service, DAO가 각각 어떤 작업을 담당해야 하는지 혼동할 수 있다.
- **시도:** 사용자 요청부터 데이터베이스 조회까지의 흐름을 단계별로 정리했다.
- **해결:** Controller는 요청 처리, Service는 비즈니스 로직, DAO는 데이터 접근을 담당한다는 기준으로 구분했다.
- **교훈:** 계층형 아키텍처는 단순한 파일 분리가 아니라 책임을 분리하는 설계 방법이다.

※ 위 내용은 교재 복습 과정에서 혼동하기 쉬운 부분을 정리한 것으로, 실제 실습 중 발생한 오류 기록은 아니다.

## 내일 계획 & 아직 모르는 것

**내일 이어서 할 내용**

- Java Config를 활용한 Bean 등록 과정 복습
- MyBatis Mapper XML과 DAO 클래스의 연결 과정 확인
- SqlSessionFactoryBean과 SqlSessionTemplate의 동작 방식 복습
- Controller → Service → DAO의 데이터 처리 흐름을 실제 코드로 확인
- GitHub 프로젝트의 실제 소스와 교재 내용 비교

**아직 흐릿한 것**

- `@Bean`과 `@Component`를 각각 어떤 상황에서 사용하는지
- SqlSessionFactoryBean과 SqlSessionTemplate이 어떻게 연결되는지
- Mapper XML의 SQL 실행 결과가 Java 객체로 매핑되는 과정
- Controller, Service, DAO 사이의 의존성이 Spring에서 설정되는 과정

**오늘의 핵심 정리:** Spring은 객체의 생성과 의존관계를 관리하고, MyBatis는 SQL 실행과 데이터 매핑을 도와준다. 계층형 아키텍처는 각 기능의 책임을 나누어 유지보수하기 쉬운 애플리케이션 구조를 만든다.