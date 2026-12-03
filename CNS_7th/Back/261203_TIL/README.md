# [Backend Day 13] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.12.03 (목) | 과목: Backend - Spring Boot

## 오늘 학습한 주제

Spring Security / JPA 1:1 연관관계와 LAZY, EAGER

- GitHub: [SpringBoot4_Project - student_detail_2-2](https://github.com/ROX0124/SpringBoot4_Project/tree/student_detail_2-2/src)
- Spring Boot 3 입문과 활용 (119~130페이지)
- [수업중 2-2] Student-StudentDetail (1~7페이지)

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Spring Security

#### 1-1. Spring Security란?

Spring Security는 쉽게 말하면 사용자가 서버에 접근할 때 누구인지 확인하고, 해당 기능을 사용할 권한이 있는지 검사하는 보안 프레임워크이다.

개발자가 로그인, 사용자 권한 확인, 비밀번호 관리 등의 보안 기능을 처음부터 구현하지 않아도 사용할 수 있도록 지원한다.

대표적인 기능은 다음과 같다.

- 사용자 인증(Authentication)
- 사용자 인가(Authorization)
- 비밀번호 해시 처리
- URL 단위 접근 제어
- 메서드 단위 접근 제어
- CSRF 공격 방어

#### 1-2. 인증(Authentication)과 인가(Authorization)

| 구분 | 인증 | 인가 |
|---|---|---|
| 영문 | Authentication | Authorization |
| 의미 | 사용자의 신원 확인 | 사용자의 권한 확인 |
| 확인 대상 | 아이디, 비밀번호 | 사용자 역할 및 권한 |
| 예시 | 로그인 | 관리자 페이지 접근 |
| 대표적인 실패 상태 코드 | 401 | 403 |

인증은 사용자가 누구인지 확인하는 과정이고, 인가는 해당 사용자가 무엇을 할 수 있는지 확인하는 과정이다.

예를 들어 일반 사용자가 정상적으로 로그인했더라도 관리자 전용 페이지에는 접근하지 못할 수 있다.

#### 1-3. Spring Security 의존성

Maven 프로젝트에서는 pom.xml에 다음 의존성을 추가하여 Spring Security를 사용할 수 있다.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

별도의 사용자 및 보안 설정이 없다면 Spring Boot의 자동 설정에 의해 기본 사용자가 생성된다.

- Username: user
- Password: 애플리케이션 실행 시 자동 생성
- 생성된 비밀번호는 콘솔에서 확인 가능

application.properties에서 기본 사용자를 직접 설정할 수도 있다.

```properties
spring.security.user.name=boot3
spring.security.user.password=test1234
```

단, 실제 운영 환경에서는 비밀번호를 소스 코드에 그대로 작성하지 않아야 한다.

현재 실습 중인 SpringBoot4_Project에는 아직 Security 의존성이 추가되어 있지 않으므로 해당 내용은 강의 자료를 기반으로 학습하였다.

#### 1-4. 인증 방식의 종류

| 방식 | 설명 |
|---|---|
| Basic 인증 | HTTP Authorization 헤더에 인증 정보를 전달하는 방식 |
| Form 인증 | 로그인 화면을 통해 아이디와 비밀번호를 입력하는 방식 |
| OAuth | 외부 서비스에 대한 접근 권한을 위임하는 방식 |
| LDAP | 디렉터리 서버의 사용자 정보를 이용하는 인증 방식 |

Basic 인증은 아이디와 비밀번호를 Base64로 인코딩하지만, Base64는 암호화가 아니므로 HTTPS를 사용해야 한다.

#### 1-5. Spring Security의 인증 과정

```text
사용자 로그인 요청
        ↓
UsernamePasswordAuthenticationFilter
        ↓
AuthenticationManager
        ↓
AuthenticationProvider
        ↓
UserDetailsService
        ↓
Repository → Database
```

인증 과정은 다음과 같다.

1. 사용자가 로그인 화면에서 아이디와 비밀번호를 입력한다.
2. UsernamePasswordAuthenticationFilter가 로그인 요청을 가로챈다.
3. 입력받은 정보를 UsernamePasswordAuthenticationToken 객체로 만든다.
4. AuthenticationManager가 AuthenticationProvider에 인증을 위임한다.
5. UserDetailsService를 통해 사용자의 정보를 조회한다.
6. AuthenticationProvider가 입력한 비밀번호와 저장된 비밀번호 해시를 비교한다.
7. 인증에 성공하면 Authentication 객체를 SecurityContextHolder를 통해 관리한다.
8. 인증 성공 또는 실패에 따른 Handler가 실행된다.

| 구성 요소 | 역할 |
|---|---|
| Authentication | 인증 요청 및 인증된 사용자 정보 |
| AuthenticationManager | 인증 처리 관리 및 위임 |
| AuthenticationProvider | 실제 인증 수행 |
| UserDetailsService | 사용자 정보 조회 |
| UserDetails | 사용자 이름, 비밀번호, 권한 등의 정보 |
| PasswordEncoder | 비밀번호 해시 처리 및 검증 |
| SecurityContextHolder | 현재 인증 정보 관리 |

#### 1-6. SecurityFilterChain

SecurityFilterChain은 쉽게 말하면 HTTP 요청에 대해 어떤 보안 규칙을 적용할 것인지 설정하는 기능이다.

다음 코드는 강의 자료의 설정 예제를 정리한 것이다.

```java
@Bean
public SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    return http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> {
                auth.requestMatchers("/users/welcome")
                    .permitAll()
                    .requestMatchers("/users/**")
                    .authenticated();
            })
            .formLogin(withDefaults())
            .build();
}
```

| 코드 | 역할 |
|---|---|
| requestMatchers() | 보안 규칙을 적용할 URL 지정 |
| permitAll() | 인증 없이 접근 허용 |
| authenticated() | 인증된 사용자만 접근 허용 |
| formLogin() | Form 로그인 사용 |
| build() | 설정된 SecurityFilterChain 생성 |

강의 예제에서는 `/users/welcome`에 누구나 접근할 수 있도록 설정하고 나머지 `/users/**` 경로에는 인증을 요구한다.

※ csrf.disable()은 강의 실습용 설정이며, 실제 Form 로그인 기반 서비스에서는 CSRF 보호를 무조건 비활성화하면 안 된다.

#### 1-7. 메서드 단위 권한 설정

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
}
```

@EnableMethodSecurity를 사용하면 메서드 단위의 권한 검사를 활성화할 수 있다.

```java
@PreAuthorize("hasAuthority('ROLE_ADMIN')")
```

위 어노테이션은 해당 메서드를 실행하기 전에 사용자가 관리자 권한을 가지고 있는지 확인한다.

```java
@PreAuthorize("hasRole('ADMIN')")
```

기본 설정에서는 위 두 코드 모두 ROLE_ADMIN 권한을 검사한다.

- hasRole(): 기본적으로 ROLE_ 접두사를 추가한다.
- hasAuthority(): 입력받은 권한 문자열을 그대로 검사한다.

#### 1-8. PasswordEncoder와 BCrypt

PasswordEncoder는 쉽게 말하면 비밀번호를 안전한 해시 형태로 변환하고 입력한 비밀번호가 일치하는지 확인하는 기능이다.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

```java
userInfo.setPassword(
    passwordEncoder.encode(userInfo.getPassword())
);
```

BCrypt는 단방향 해시 방식이므로 저장된 해시를 복호화하여 원래 비밀번호를 알아내는 방식이 아니다.

로그인할 때는 입력한 비밀번호와 저장된 해시가 일치하는지 확인한다.

#### 1-9. 사용자 정보 관리

Spring Security에서 사용자 정보를 관리하는 방식은 다음과 같다.

| 구분 | InMemoryUserDetailsManager | DB 기반 인증 |
|---|---|---|
| 저장 위치 | 메모리 | 데이터베이스 |
| 데이터 유지 | 서버 종료 시 사라짐 | 지속적으로 저장 가능 |
| 주요 용도 | 테스트 및 학습 | 실제 서비스 |

DB 기반 인증에서는 UserDetailsService를 구현하여 Repository를 통해 사용자 정보를 조회할 수 있다.

```java
@Override
public UserDetails loadUserByUsername(String username)
        throws UsernameNotFoundException {

    return repository.findByEmail(username)
            .map(UserInfoUserDetails::new)
            .orElseThrow(() ->
                new UsernameNotFoundException(
                    "user not found " + username
                )
            );
}
```

위 코드는 사용자가 입력한 이메일로 DB를 조회하고, 조회한 사용자 정보를 Spring Security에서 사용할 수 있는 UserDetails 객체로 변환한다.

---

### 2. JPA Entity 연관관계

#### 2-1. 연관관계란?

연관관계는 쉽게 말하면 서로 관련된 데이터를 가지고 있는 Entity들을 연결하는 것이다.

Java 객체와 관계형 데이터베이스는 데이터를 찾아가는 방식이 서로 다르다.

Java에서는 객체의 참조를 이용한다.

```java
StudentDetail detail = student.getStudentDetail();
```

데이터베이스에서는 외래키를 이용하여 JOIN을 수행한다.

```sql
SELECT *
FROM students s
JOIN student_details sd
ON s.student_id = sd.student_id;
```

JPA의 연관관계 매핑은 객체의 참조 방식과 데이터베이스의 외래키 방식 사이의 차이를 해결해 준다.

#### 2-2. 연관관계의 종류

| 관계 | 어노테이션 | 예시 |
|---|---|---|
| 1:1 | @OneToOne | 학생 - 학생 상세정보 |
| 1:N | @OneToMany | 학과 - 소속 학생들 |
| N:1 | @ManyToOne | 학생들 - 학과 |
| N:M | @ManyToMany | 학생들 - 수강 과목들 |

오늘 실습에서는 Student와 StudentDetail을 이용한 1:1 연관관계를 학습하였다.

#### 2-3. Student와 StudentDetail

기존 실습에서는 Student Entity만 사용했지만 이번 실습에서는 학생의 기본정보와 상세정보를 분리하였다.

```text
students                    student_details
------------------          --------------------
student_id (PK)  <--------- student_id (FK, UQ)
name                        student_detail_id (PK)
student_number              address
                            phone_number
                            email
                            date_of_birth
```

- Student: 학생의 기본정보 관리
- StudentDetail: 학생의 주소, 전화번호, 이메일, 생년월일 관리

학생 한 명은 최대 하나의 상세정보를 가지도록 student_details 테이블의 student_id에 UNIQUE 제약조건을 설정한다.

#### 2-4. 연관관계의 주인(Owner)

연관관계의 주인은 쉽게 말하면 Entity 사이의 관계를 데이터베이스에 반영하기 위해 외래키를 관리하는 Entity이다.

이번 실습에서는 StudentDetail이 외래키를 가지고 있으므로 연관관계의 주인이다.

| 구분 | Student | StudentDetail |
|---|---|---|
| 연관관계의 주인 | X | O |
| 외래키 보유 | X | O |
| 연관관계 설정 | mappedBy | @JoinColumn |
| 외래키 직접 관리 | X | O |

Student.java

```java
@OneToOne(
    fetch = FetchType.LAZY,
    mappedBy = "student",
    cascade = CascadeType.ALL
)
private StudentDetail studentDetail;
```

StudentDetail.java

```java
@OneToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "student_id", unique = true)
private Student student;
```

mappedBy의 값은 상대 Entity에 있는 Java 필드명이다.

```java
mappedBy = "student"     // 올바른 설정
mappedBy = "student_id"  // 잘못된 설정
```

student_id는 DB 컬럼명이고 student는 StudentDetail.java에 선언된 필드명이기 때문이다.

#### 2-5. 단방향과 양방향 연관관계

단방향은 한쪽 객체에서만 상대 객체를 참조할 수 있는 관계이다.

```text
StudentDetail → Student
```

양방향은 양쪽 객체에서 서로를 참조할 수 있는 관계이다.

```text
Student ↔ StudentDetail
```

현재 실습에서는 양방향 연관관계를 사용한다.

```java
student.setStudentDetail(detail);
detail.setStudent(student);
```

두 객체를 모두 연결하는 이유는 다음과 같다.

| 코드 | 역할 |
|---|---|
| student.setStudentDetail(detail) | Student 객체에 상세정보 연결 |
| detail.setStudent(student) | StudentDetail 객체에 학생 연결 및 FK 매핑 |

연관관계 주인 쪽에 값을 설정해야 외래키가 DB에 반영된다.

반대쪽에도 값을 설정하면 Java 객체의 상태와 데이터베이스의 상태를 일치시킬 수 있다.

#### 2-6. Cascade

Cascade는 쉽게 말하면 하나의 Entity에 수행한 영속성 작업을 연관된 Entity에도 전달하는 기능이다.

```java
cascade = CascadeType.ALL
```

현재 Student에는 CascadeType.ALL이 설정되어 있다.

따라서 양방향 연관관계를 올바르게 설정한 후 Student를 저장하면 StudentDetail도 함께 저장할 수 있다.

```java
studentRepository.save(student);
```

StudentDetailRepository의 save()를 별도로 호출하지 않아도 영속성 작업이 전파된다.

| CascadeType | 의미 |
|---|---|
| PERSIST | 영속화 전파 |
| MERGE | 병합 전파 |
| REMOVE | 삭제 전파 |
| REFRESH | 새로고침 전파 |
| DETACH | 준영속 상태 전파 |
| ALL | 모든 영속성 작업 전파 |

Cascade와 Fetch는 서로 다른 개념이다.

- Cascade: 영속성 작업을 어떻게 전파할 것인가?
- Fetch: 연관 데이터를 언제 조회할 것인가?

---

### 3. LAZY(지연 로딩)와 EAGER(즉시 로딩) ★

#### 3-1. FetchType이란?

FetchType은 쉽게 말하면 현재 Entity를 조회할 때 연관된 Entity의 데이터를 어느 시점에 가져올 것인지 결정하는 전략이다.

학생 정보를 조회하는 화면에서는 이름과 학번만 필요할 수도 있고, 주소와 전화번호까지 필요할 수도 있다.

이러한 상황에 따라 연관 데이터를 조회하는 시점을 결정할 수 있다.

```java
FetchType.LAZY
FetchType.EAGER
```

#### 3-2. LAZY — 지연 로딩

LAZY는 연관된 데이터를 실제로 사용하는 시점까지 조회를 미루는 방식이다.

```java
@OneToOne(fetch = FetchType.LAZY)
private Student student;
```

현재 프로젝트에서 외래키를 가지고 있는 StudentDetail을 조회하는 상황을 예로 들 수 있다.

```java
StudentDetail detail =
    studentDetailRepository.findById(1L).orElseThrow();
```

지연 로딩이 정상적으로 적용되면 다음과 같이 동작한다.

```sql
SELECT *
FROM student_details
WHERE student_detail_id = 1;
```

이 시점에는 Student의 실제 데이터를 아직 조회하지 않는다.

이후 학생의 이름이 필요한 경우 다음 코드를 실행한다.

```java
String name = detail.getStudent().getName();
```

```sql
SELECT *
FROM students
WHERE student_id = ?;
```

실제로 Student의 데이터가 필요한 시점에 추가 조회가 발생한다.

장점:

- 필요하지 않은 연관 데이터를 조회하지 않아도 된다.
- 초기 조회 부담을 줄일 수 있다.
- 불필요한 메모리 사용을 줄일 수 있다.

단점:

- 연관 데이터에 접근할 때 추가 SQL이 발생할 수 있다.
- 목록 조회에서 N+1 문제가 발생할 수 있다.
- 영속성 컨텍스트가 종료된 후 초기화되지 않은 프록시에 접근하면 LazyInitializationException이 발생할 수 있다.

#### 3-3. EAGER — 즉시 로딩

EAGER는 현재 Entity를 조회할 때 연관된 Entity의 데이터도 즉시 로딩하는 방식이다.

```java
@OneToOne(fetch = FetchType.EAGER)
private Student student;
```

StudentDetail을 조회하면 연관된 Student도 함께 로딩한다.

JOIN으로 처리되는 경우 다음과 같은 SQL이 실행될 수 있다.

```sql
SELECT sd.*, s.*
FROM student_details sd
LEFT JOIN students s
ON sd.student_id = s.student_id
WHERE sd.student_detail_id = 1;
```

학생의 이름이나 학번을 사용하지 않더라도 연관 데이터는 로딩된다.

장점:

- 연관 데이터가 필요한 경우 바로 사용할 수 있다.
- 이미 로딩된 연관 데이터에 접근할 때 별도의 조회가 필요하지 않다.

단점:

- 사용하지 않는 데이터까지 가져올 수 있다.
- 연관관계가 많아질수록 조회 성능에 부담을 줄 수 있다.
- JOIN이 복잡해지거나 추가 조회로 인해 N+1 문제가 발생할 수 있다.

EAGER라고 해서 반드시 한 번의 SQL로 처리되는 것은 아니다.

#### 3-4. LAZY와 EAGER 동작 흐름 비교

```text
[ LAZY ]

StudentDetail 조회
        ↓
StudentDetail 데이터 로딩
        ↓
Student 프록시 객체
        ↓
Student의 실제 데이터 사용
        ↓
추가 SELECT 실행
        ↓
Student 데이터 로딩
```

```text
[ EAGER ]

StudentDetail 조회
        ↓
StudentDetail + Student 데이터 로딩
        ↓
Student의 실제 데이터 사용
        ↓
이미 로딩된 데이터 반환
```

| 구분 | LAZY | EAGER |
|---|---|---|
| 명칭 | 지연 로딩 | 즉시 로딩 |
| 연관 데이터 조회 시점 | 실제로 필요할 때 | 최초 Entity 조회 시 |
| 프록시 사용 | 가능 | 로딩 완료된 상태 |
| 초기 조회 부담 | 상대적으로 낮음 | 상대적으로 높을 수 있음 |
| 불필요한 데이터 조회 | 줄일 수 있음 | 발생할 수 있음 |
| N+1 문제 | 발생 가능 | 발생 가능 |
| 일반적인 권장 방식 | 기본 조회 전략 | 필요한 경우 신중히 사용 |

#### 3-5. 프록시(Proxy) 객체

프록시 객체는 쉽게 말하면 실제 객체의 데이터가 필요할 때까지 대신 존재하는 대리 객체이다.

LAZY로 설정한 연관관계에서는 Hibernate가 실제 객체 대신 프록시 객체를 사용할 수 있다.

```java
StudentDetail detail =
    studentDetailRepository.findById(1L).orElseThrow();

Student student = detail.getStudent();
```

지연 로딩이 정상적으로 적용된 경우 getStudent()를 통해 프록시 객체의 참조를 가져올 수 있다.

```java
String name = student.getName();
```

실제 데이터가 필요해지는 순간 추가 SQL이 실행되고 프록시가 초기화된다.

```text
프록시 객체
    ↓
실제 데이터 접근
    ↓
SELECT 실행
    ↓
프록시 초기화
```

이러한 과정을 통해 사용하지 않는 데이터의 조회를 미룰 수 있다.

#### 3-6. LAZY로 설정했는데 즉시 조회되는 이유 ★

이번 실습에서 가장 중요하게 이해해야 하는 부분이다.

현재 프로젝트에서는 Student와 StudentDetail 모두 LAZY로 설정되어 있다.

Student.java

```java
@OneToOne(
    fetch = FetchType.LAZY,
    mappedBy = "student",
    cascade = CascadeType.ALL
)
private StudentDetail studentDetail;
```

StudentDetail.java

```java
@OneToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "student_id", unique = true)
private Student student;
```

하지만 같은 LAZY 설정이어도 어느 Entity를 먼저 조회하느냐에 따라 동작이 달라질 수 있다.

**① StudentDetail을 먼저 조회하는 경우**

```text
StudentDetail
    student_id = 1 (FK)
           ↓
       Student
```

StudentDetail은 student_id라는 외래키를 가지고 있다.

따라서 연결된 Student의 ID를 알 수 있으므로 실제 데이터를 즉시 조회하지 않고 프록시 객체를 생성할 수 있다.

**② Student를 먼저 조회하는 경우**

```text
Student
    student_id = 1 (PK)
           ↓
    StudentDetail이 존재하는가?
           ↓
    추가 조회가 필요할 수 있음
```

Student에는 StudentDetail을 가리키는 외래키가 없다.

students 테이블만 조회해서는 해당 학생에게 상세정보가 존재하는지, 존재하지 않는지 알 수 없다.

Hibernate는 연관 필드에 프록시 객체를 넣을지 null을 넣을지 판단해야 한다.

따라서 강의 실습 환경에서는 Student를 조회할 때 StudentDetail도 추가로 조회하게 된다.

| 조회 방향 | 외래키 보유 | 강의 실습 환경에서의 동작 |
|---|---|---|
| StudentDetail → Student | O | 지연 로딩 가능 |
| Student → StudentDetail | X | 상세정보 추가 조회 발생 |

결론적으로 LAZY를 설정했다고 해서 모든 상황에서 지연 로딩이 보장되는 것은 아니다.

Hibernate의 구현 방식이나 바이트코드 향상 설정 등에 따라 동작이 달라질 수 있으므로 실제 SQL 로그를 확인해야 한다.

#### 3-7. 연관관계별 FetchType 기본값

| 어노테이션 | 기본값 | 일반적인 권장 설정 |
|---|---|---|
| @OneToOne | EAGER | LAZY 직접 지정 |
| @ManyToOne | EAGER | LAZY 직접 지정 |
| @OneToMany | LAZY | 기본값 유지 |
| @ManyToMany | LAZY | 기본값 유지 |

일반적으로 연관관계에는 LAZY를 기본 조회 전략으로 사용하고, 연관 데이터가 필요한 경우 Fetch Join을 활용한다.

---

### 4. N+1 문제

#### 4-1. N+1 문제란?

N+1 문제는 쉽게 말하면 여러 개의 데이터를 한 번에 조회했지만 각각의 연관 데이터를 가져오기 위해 추가 SQL이 반복적으로 실행되는 현상이다.

현재 프로젝트의 StudentService.java에서는 다음과 같이 학생 목록을 조회한다.

```java
public List<StudentDTO.Response> getAllStudents() {
    return studentRepository.findAll()
            .stream()
            .map(StudentDTO.Response::fromEntity)
            .toList();
}
```

findAll()을 호출하면 전체 학생을 조회한다.

```sql
SELECT * FROM students;
```

현재와 같은 양방향 1:1 연관관계에서 학생별 상세정보의 추가 조회가 발생한다면 다음과 같은 SQL이 반복될 수 있다.

```sql
SELECT * FROM student_details
WHERE student_id = 1;

SELECT * FROM student_details
WHERE student_id = 2;

SELECT * FROM student_details
WHERE student_id = 3;

SELECT * FROM student_details
WHERE student_id = 4;
```

| 학생 수 | 최초 조회 | 추가 조회 | 전체 SQL 실행 횟수 |
|---:|---:|---:|---:|
| 1명 | 1회 | 1회 | 2회 |
| 4명 | 1회 | 4회 | 5회 |
| 8명 | 1회 | 8회 | 9회 |
| 100명 | 1회 | 100회 | 101회 |
| 1,000명 | 1회 | 1,000회 | 1,001회 |

학생마다 한 번씩 추가 조회가 발생하는 상황을 가정한 결과이다.

학생 수가 증가할수록 SQL 실행 횟수가 증가하기 때문에 성능 문제가 발생할 수 있다.

#### 4-2. 현재 프로젝트에서 발생할 수 있는 N+1 문제

현재 StudentDTO.java의 fromEntity()는 다음과 같다.

```java
public static Response fromEntity(Student student) {
    return Response.builder()
            .id(student.getId())
            .name(student.getName())
            .studentNumber(student.getStudentNumber())
            .build();
}
```

현재 DTO에서는 StudentDetail의 정보를 사용하지 않는다.

하지만 Student는 양방향 1:1 연관관계의 비주인 쪽이므로 StudentDetail에 직접 접근하지 않아도 존재 여부를 확인하는 추가 SQL이 발생할 수 있다.

따라서 N+1 문제의 원인이 반드시 DTO에서 연관 객체를 사용했기 때문이라고 볼 수는 없다.

#### 4-3. EAGER로 변경하면 해결되는가?

EAGER로 변경한다고 해서 N+1 문제가 반드시 해결되는 것은 아니다.

EAGER는 연관 데이터를 즉시 로딩하는 전략이지, SQL을 반드시 한 번만 실행하도록 하는 전략은 아니기 때문이다.

이를 해결하는 대표적인 방법으로 Fetch Join이 있다.

---

### 5. JPQL과 Fetch Join

#### 5-1. JPQL이란?

JPQL(Java Persistence Query Language)은 쉽게 말하면 데이터베이스 테이블이 아닌 Java Entity 객체를 대상으로 작성하는 쿼리 언어이다.

SQL

```sql
SELECT *
FROM student_details sd
JOIN students s
ON sd.student_id = s.student_id;
```

JPQL

```sql
SELECT sd
FROM StudentDetail sd
JOIN FETCH sd.student
```

| 구분 | SQL | JPQL |
|---|---|---|
| 조회 대상 | 테이블 | Entity |
| 이름 표현 | student_details | StudentDetail |
| 컬럼 및 필드 표현 | student_id | student, id |
| JOIN 조건 | 직접 작성 | Entity의 연관관계 이용 |
| 실행 방식 | DB에서 직접 실행 | JPA가 SQL로 변환 |

#### 5-2. 현재 프로젝트의 Fetch Join

StudentDetailRepository.java에는 다음 메서드가 구현되어 있다.

```java
@Query("SELECT sd FROM StudentDetail sd JOIN FETCH sd.student WHERE sd.id = :id")
Optional<StudentDetail> findByIdWithStudent(
        @Param("id") Long id);
```

| 코드 | 의미 |
|---|---|
| @Query | JPQL 직접 작성 |
| SELECT sd FROM StudentDetail sd | StudentDetail Entity 조회 |
| JOIN FETCH sd.student | 연관된 Student까지 함께 조회 |
| WHERE sd.id = :id | 상세정보 ID를 기준으로 조회 |
| @Param("id") | 메서드 인자와 JPQL 파라미터 연결 |

Fetch Join을 사용하면 Entity의 LAZY 설정을 유지하면서 특정 조회에서만 연관 Entity를 함께 가져올 수 있다.

#### 5-3. EAGER와 Fetch Join의 차이

| 구분 | EAGER | Fetch Join |
|---|---|---|
| 설정 위치 | Entity | Repository의 JPQL |
| 적용 범위 | 기본 조회 전략 | 특정 조회 메서드 |
| 연관 데이터 | 즉시 로딩 | 필요한 조회에서 함께 로딩 |
| N+1 문제 | 해결 보장 없음 | 해당 연관관계의 문제 해결 가능 |

EAGER는 기본적으로 연관 데이터를 항상 즉시 로딩하도록 설정하는 것이고, Fetch Join은 필요한 조회를 선택하여 연관 데이터를 함께 로딩하는 것이다.

#### 5-4. StudentRepository 개선 방향 (추가 복습)

현재 StudentRepository에는 아직 Fetch Join이 구현되어 있지 않다.

```java
public interface StudentRepository
        extends JpaRepository<Student, Long> {

    Optional<Student> findByStudentNumber(
            String studentNumber);

    boolean existsByStudentNumber(
            String studentNumber);

    List<Student> findByName(String studentName);
}
```

향후 학생 목록과 상세정보가 모두 필요한 조회에서는 다음과 같은 메서드를 추가할 수 있다.

```java
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.studentDetail")
List<Student> findAllWithStudentDetail();
```

이후 Service의 findAll()을 해당 메서드로 변경하여 SQL 실행 횟수를 비교할 수 있다.

LEFT JOIN FETCH를 사용하면 상세정보가 없는 학생도 조회 결과에 포함할 수 있다.

※ 해당 코드는 현재 GitHub 프로젝트에 구현된 코드가 아니라 향후 개선 방향을 정리한 것이다.

---

## 오늘 직접 작성한 코드

실제 GitHub 프로젝트에 포함된 주요 실습 코드를 정리하였다.

### 1. 프로젝트 구조

```text
src/main/java/com/inspirecamp7/myspringbootproject4/
├── config/
├── controller/
│   ├── StudentController.java
│   └── dto/
│       └── StudentDTO.java
├── entity/
│   ├── Student.java
│   └── StudentDetail.java
├── repository/
│   ├── StudentRepository.java
│   └── StudentDetailRepository.java
├── runner/
│   └── DataInitRunner.java
└── service/
    └── StudentService.java
```

### 2. Student.java

```java
package com.inspirecamp7.myspringbootproject4.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "students")
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Getter
@Setter
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "student_id")
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String studentNumber;

    @OneToOne(fetch = FetchType.LAZY,
            mappedBy = "student",
            cascade = CascadeType.ALL)
    private StudentDetail studentDetail;
}
```

핵심은 StudentDetail을 참조하는 필드를 추가한 것이다.

- @OneToOne: 1:1 연관관계 설정
- FetchType.LAZY: 지연 로딩 설정
- mappedBy: 연관관계의 주인 지정
- CascadeType.ALL: 영속성 작업 전파

### 3. StudentDetail.java

```java
package com.inspirecamp7.myspringbootproject4.entity;

import jakarta.persistence.*;
import lombok.*;

import java.time.LocalDate;

@Entity
@Table(name = "student_details")
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Getter
@Setter
public class StudentDetail {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "student_detail_id")
    private Long id;

    @Column
    private String address;

    @Column(nullable = false, unique = true)
    private String phoneNumber;

    @Column(unique = true)
    private String email;

    @Column
    private LocalDate dateOfBirth;

    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "student_id", unique = true)
    private Student student;
}
```

StudentDetail은 외래키를 가지고 있으므로 연관관계의 주인이다.

현재 프로젝트에서 각 필드에 적용된 제약조건은 다음과 같다.

| 필드 | 필수 입력 | 중복 허용 |
|---|---|---|
| address | X | O |
| phoneNumber | O | X |
| email | X | 입력된 값은 중복 불가 |
| dateOfBirth | X | O |
| student | X (매핑 설정 기준) | 동일 학생 연결 불가 |

강의 자료에서는 address에 nullable = false를 설정했지만 실제 프로젝트에서는 @Column만 사용하고 있다.

따라서 주소가 없는 상세정보도 저장할 수 있다.

### 4. StudentDetailRepository.java

```java
package com.inspirecamp7.myspringbootproject4.repository;

import com.inspirecamp7.myspringbootproject4.entity.StudentDetail;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface StudentDetailRepository
        extends JpaRepository<StudentDetail, Long> {

    Optional<StudentDetail> findByStudentId(
            Long studentId);

    @Query("SELECT sd FROM StudentDetail sd JOIN FETCH sd.student WHERE sd.id = :id")
    Optional<StudentDetail> findByIdWithStudent(
            @Param("id") Long id);

    boolean existsByPhoneNumber(String phoneNumber);

    boolean existsByEmail(String email);
}
```

| 메서드 | 역할 |
|---|---|
| findByStudentId() | 학생 ID로 상세정보 조회 |
| findByIdWithStudent() | 상세정보와 학생 정보 함께 조회 |
| existsByPhoneNumber() | 전화번호 중복 여부 확인 |
| existsByEmail() | 이메일 중복 여부 확인 |

### 5. DataInitRunner.java

DataInitRunner는 애플리케이션이 시작될 때 초기 데이터를 생성하는 클래스이다.

```java
@Component
@Order(1)
@RequiredArgsConstructor
@Slf4j
public class DataInitRunner implements CommandLineRunner {

    private final StudentRepository studentRepository;

    @Override
    @Transactional
    public void run(String... args) throws Exception {
        log.info("Starting data initialization...");

        createStudents();

        log.info("Data initialization completed successfully");
    }
}
```

실제 클래스의 일부를 발췌한 코드이다.

#### 5-1. 학생과 상세정보 객체 생성

```java
private Student createStudentWithDetail(
        String name,
        String studentNumber,
        String address,
        String phoneNumber,
        String email,
        LocalDate dateOfBirth) {

    StudentDetail detail = StudentDetail.builder()
            .address(address)
            .phoneNumber(phoneNumber)
            .email(email)
            .dateOfBirth(dateOfBirth)
            .build();

    Student student = Student.builder()
            .name(name)
            .studentNumber(studentNumber)
            .studentDetail(detail)
            .build();

    detail.setStudent(student);

    return student;
}
```

코드 실행 순서는 다음과 같다.

1. StudentDetail 객체를 생성한다.
2. Student 객체를 생성한다.
3. Student 객체에 StudentDetail을 연결한다.
4. StudentDetail 객체에 Student를 연결한다.
5. 양방향 연관관계가 설정된 Student를 반환한다.

```text
Student
   ↕
StudentDetail
```

#### 5-2. 일부 상세정보만 가지고 있는 학생 생성

```java
StudentDetail detail8 = StudentDetail.builder()
        .phoneNumber("010-6789-0789")
        .email("helen@example.com")
        .build();

Student student8 = Student.builder()
        .name("Helen Lee")
        .studentNumber("CS003")
        .studentDetail(detail8)
        .build();

detail8.setStudent(student8);
```

Helen Lee 학생은 주소와 생년월일이 없지만 전화번호와 이메일은 가지고 있다.

따라서 StudentDetail 자체가 존재하지 않는 것이 아니라 상세정보의 일부 필드가 null인 상태이다.

#### 5-3. 초기 데이터 저장

```java
List<Student> students = studentRepository.saveAll(
        List.of(
            student1,
            student2,
            student3,
            student4,
            student5,
            student6,
            student7,
            student8
        )
);
```

Student에 CascadeType.ALL을 설정했기 때문에 Student와 연결된 StudentDetail도 함께 저장할 수 있다.

현재 초기 데이터는 학생 8명과 연결된 상세정보 8개를 생성하도록 작성되어 있다.

### 6. StudentService.java

```java
public List<StudentDTO.Response> getAllStudents() {
    return studentRepository.findAll()
            .stream()
            .map(StudentDTO.Response::fromEntity)
            .toList();
}
```

코드 동작 순서:

```text
findAll()
    ↓
List<Student>
    ↓
stream()
    ↓
Stream<Student>
    ↓
map(StudentDTO.Response::fromEntity)
    ↓
Stream<StudentDTO.Response>
    ↓
toList()
    ↓
List<StudentDTO.Response>
```

현재 Service에서는 일반 findAll()을 이용하여 학생 목록을 조회하고 있다.

따라서 이후 Hibernate의 SQL 로그를 확인하여 N+1 문제가 발생하는지 검증하고 Fetch Join을 적용한 코드와 비교할 필요가 있다.

---

## 어려웠던 점 & 해결 과정

※ 실제 오류 발생 기록이 아닌 오늘 학습 내용에서 혼동하기 쉬운 개념을 중심으로 정리하였다.

### 1. LAZY로 설정했는데 연관 데이터가 바로 조회되는 이유

- 문제: LAZY는 필요한 시점에 조회하는 방식인데 Student 조회 시 StudentDetail도 조회되는 이유를 이해하기 어려울 수 있다.
- 시도: Student와 StudentDetail의 외래키 위치 및 연관관계 주인을 비교하였다.
- 해결: Student는 외래키를 가지고 있지 않아 상세정보의 존재 여부를 즉시 판단할 수 없다. 따라서 강의 실습 환경에서는 이를 확인하기 위한 추가 조회가 발생한다.
- 교훈: LAZY라는 설정만으로 실제 SQL 실행 시점을 단정해서는 안 된다.

### 2. mappedBy와 @JoinColumn의 차이

- 문제: 양쪽 모두 @OneToOne을 사용하지만 한쪽에는 mappedBy를 사용하고 다른 쪽에는 @JoinColumn을 사용하는 이유가 혼동될 수 있다.
- 시도: 데이터베이스의 외래키 위치를 기준으로 비교하였다.
- 해결: 외래키를 가진 StudentDetail이 연관관계의 주인이므로 @JoinColumn을 사용하고 Student에서는 mappedBy를 사용한다.
- 교훈: 연관관계의 주인을 판단할 때 객체의 중요도가 아닌 외래키의 위치를 확인해야 한다.

### 3. Cascade와 FetchType의 차이

- 문제: 두 설정 모두 연관관계에 적용되기 때문에 역할을 혼동할 수 있다.
- 시도: 데이터의 저장 시점과 조회 시점을 구분하였다.
- 해결: Cascade는 영속성 작업의 전파를 담당하고 FetchType은 연관 데이터의 조회 시점을 담당한다.
- 교훈: 함께 저장하는 것과 함께 조회하는 것은 별개의 개념이다.

### 4. EAGER와 Fetch Join의 차이

- 문제: 두 방식 모두 연관 데이터를 함께 가져오는데 왜 EAGER 대신 Fetch Join을 사용하는지 혼동될 수 있다.
- 시도: Entity에 설정하는 방식과 Repository에서 조회 메서드를 작성하는 방식을 비교하였다.
- 해결: EAGER는 기본적인 조회 전략이고 Fetch Join은 필요한 조회에 선택적으로 적용할 수 있다.
- 교훈: LAZY를 기본으로 설정하고 필요한 조회에 Fetch Join을 사용하는 것이 효율적인 설계 방향이다.

---

## 내일 계획 & 아직 모르는 것

### 내일 이어서 할 내용

- [ ] Spring Security의 인증과 인가 개념 복습
- [ ] AuthenticationManager와 AuthenticationProvider의 역할 구분
- [ ] Student와 StudentDetail의 연관관계 직접 작성
- [ ] mappedBy와 @JoinColumn의 역할 복습
- [ ] LAZY와 EAGER 설정을 변경하면서 SQL 로그 비교
- [ ] StudentService의 findAll() 실행 시 N+1 발생 여부 확인
- [ ] StudentRepository에 Fetch Join을 적용하고 SQL 실행 횟수 비교
- [ ] JPQL의 일반 JOIN과 JOIN FETCH 차이 학습

### 아직 흐릿한 것

- Hibernate가 프록시 객체를 생성하고 초기화하는 구체적인 시점
- 양방향 1:1 연관관계에서 지연 로딩이 제한되는 이유
- 영속성 컨텍스트와 LazyInitializationException의 관계
- Spring Security의 인증 객체 전달 과정
- Fetch Join을 사용하는 적절한 시점

---

## 오늘의 핵심 요약

| 핵심 개념 | 한 줄 정리 |
|---|---|
| Spring Security | 인증과 인가를 담당하는 보안 프레임워크 |
| Authentication | 사용자가 누구인지 확인 |
| Authorization | 사용자가 무엇을 할 수 있는지 확인 |
| PasswordEncoder | 비밀번호 해시 처리 및 검증 |
| @OneToOne | 1:1 연관관계 설정 |
| Owner | 외래키를 관리하는 Entity |
| mappedBy | 상대 Entity의 주인 필드명 지정 |
| @JoinColumn | 외래키 컬럼 설정 |
| Cascade | 영속성 작업 전파 |
| LAZY | 연관 데이터가 필요한 시점까지 조회 지연 |
| EAGER | 연관 데이터를 즉시 로딩 |
| Proxy | 실제 데이터를 대신하는 대리 객체 |
| N+1 | 연관 데이터의 반복적인 추가 조회 문제 |
| JPQL | Entity 객체를 대상으로 작성하는 쿼리 |
| Fetch Join | 특정 조회에서 연관 Entity를 함께 조회 |

**오늘 가장 중요하게 기억해야 할 내용**

LAZY와 EAGER는 연관 데이터를 언제 조회할 것인지 결정하는 전략이다.

LAZY를 사용한다고 해서 무조건 추가 조회가 발생하지 않는 것은 아니며, EAGER를 사용한다고 해서 모든 데이터를 한 번의 SQL로 가져오는 것도 아니다.

특히 양방향 1:1 연관관계에서는 외래키의 위치와 연관관계의 주인에 따라 지연 로딩의 동작이 달라질 수 있다.

따라서 기본적으로 LAZY를 사용하고 필요한 조회에 Fetch Join을 적용하며, 실제로 실행되는 SQL을 확인하는 것이 중요하다.