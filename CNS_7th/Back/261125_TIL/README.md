# [Backend Day 7] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026.11.25 (수) | 과목: Backend - Spring Boot

- GitHub: [SpringBoot4_Project](https://github.com/ROX0124/SpringBoot4_Project.git)
- 참고 자료: Spring Boot 3 입문과 활용 PDF (4~25페이지)

## 오늘 학습한 주제

Spring Boot / 자동 설정(Auto Configuration), 외부 설정(Externalized Configuration)

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Spring Boot란?

Spring Boot는 쉽게 말하면 **Spring Framework를 더욱 쉽고 빠르게 사용할 수 있도록 도와주는 도구**이다.

기존 Spring Framework에서는 필요한 라이브러리와 환경 설정을 개발자가 직접 구성해야 하는 부분이 많았다. Spring Boot는 이러한 설정을 자동화하여 개발자가 실제 서비스의 기능 구현에 집중할 수 있도록 도와준다.

#### Spring Boot의 특징

- 내장 웹 서버(Tomcat 등)를 제공한다.
- 필요한 라이브러리의 의존성을 관리한다.
- 애플리케이션에 필요한 설정을 자동으로 구성한다.
- 복잡한 XML 설정을 줄일 수 있다.
- 실행 가능한 JAR 파일을 통해 독립적으로 실행할 수 있다.

| 구분 | Spring Framework | Spring Boot |
|---|---|---|
| 환경 설정 | 직접 설정하는 부분이 많음 | 자동 설정 지원 |
| 웹 서버 | 별도 구성 가능 | 내장 서버 제공 |
| 의존성 관리 | 직접 관리하는 부분이 많음 | Starter 및 버전 관리 지원 |
| 실행 | 환경 구성에 따라 실행 | main 메서드 또는 실행 가능 JAR |
| 목적 | 애플리케이션 개발 기반 제공 | Spring 개발 및 실행 간소화 |

Spring Boot는 Spring Framework를 대체하는 것이 아니라 Spring Framework를 편리하게 사용할 수 있도록 확장한 것이다.

### 2. Spring Boot 프로젝트 구조

Spring Boot 프로젝트는 소스 코드, 환경 설정 파일, 테스트 코드 등을 역할에 따라 구분하여 관리한다.

```text
SpringBoot4_Project/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── static/
│   │       └── templates/
│   └── test/
│       └── java/
├── target/
├── pom.xml
├── mvnw
└── mvnw.cmd
```

위 구조는 교재에 나오는 일반적인 Maven 기반 Spring Boot 프로젝트 구조이다.

| 파일 및 폴더 | 역할 |
|---|---|
| `src/main/java` | Java 소스 코드 작성 |
| `src/main/resources` | 설정 파일 및 리소스 관리 |
| `application.properties` | 애플리케이션 환경 설정 |
| `static` | HTML, CSS, JavaScript 등의 정적 파일 |
| `templates` | Thymeleaf 등의 화면 템플릿 |
| `src/test/java` | 테스트 코드 작성 |
| `pom.xml` | Maven 의존성 및 빌드 설정 |
| `target` | 빌드 결과물 저장 |
| `mvnw.cmd` | Windows용 Maven Wrapper |

### 3. Maven과 Dependency

#### Maven이란?

Maven은 쉽게 말하면 **Java 프로젝트에 필요한 라이브러리와 빌드 과정을 관리해 주는 도구**이다.

프로젝트에 필요한 라이브러리를 하나씩 직접 다운로드하지 않고 `pom.xml`에 작성하면 Maven이 필요한 의존성을 가져온다.

#### Dependency(의존성)란?

Dependency는 쉽게 말하면 프로그램이 정상적으로 작동하기 위해 필요로 하는 다른 라이브러리나 구성 요소이다.

예를 들어 웹 서버를 개발하려면 HTTP 요청 처리, JSON 변환, 웹 서버 실행 등의 기능이 필요하다. Spring Boot에서는 Starter를 통해 관련 라이브러리를 함께 관리할 수 있다.

```text
Spring Boot Web Starter
├── Spring MVC : HTTP 요청 처리
├── Tomcat     : 웹 서버 실행
└── Jackson    : JSON 데이터 처리
```

Spring Boot는 관리 대상 라이브러리의 버전도 관리하므로 개발자가 각각의 버전을 직접 지정해야 하는 부담이 줄어든다.

### 4. @SpringBootApplication

`@SpringBootApplication`은 쉽게 말하면 **Spring Boot 애플리케이션을 실행하기 위한 핵심 설정을 하나로 묶어 놓은 어노테이션**이다.

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

| 어노테이션 | 역할 |
|---|---|
| `@SpringBootConfiguration` | Spring Boot 설정 클래스 지정 |
| `@ComponentScan` | 컴포넌트를 탐색하여 Bean으로 등록 |
| `@EnableAutoConfiguration` | 필요한 설정을 자동으로 구성 |

#### Component Scan

Component Scan은 쉽게 말하면 Spring이 관리해야 하는 클래스를 자동으로 찾아주는 기능이다.

대표적으로 `@Component`, `@Controller`, `@Service`, `@Repository`, `@Configuration`이 붙은 클래스를 탐색한다.

기본적으로 `@SpringBootApplication`이 선언된 클래스의 패키지와 그 하위 패키지를 탐색한다.

```text
com.basic.boot
├── Application.java
├── controller/
├── service/
├── repository/
└── runner/
```

따라서 메인 실행 클래스는 프로젝트의 최상위 기본 패키지에 위치시키는 것이 좋다.

#### Auto Configuration

Auto Configuration은 쉽게 말하면 프로젝트에 필요한 환경을 Spring Boot가 조건에 따라 자동으로 설정해 주는 기능이다.

예를 들어 웹 개발에 필요한 의존성을 추가하면 Spring Boot가 웹 애플리케이션 실행에 필요한 설정을 자동으로 구성할 수 있다.

| 구분 | Component Scan | Auto Configuration |
|---|---|---|
| 목적 | 컴포넌트 탐색 및 등록 | 필요한 환경 자동 설정 |
| 대상 | 개발자가 작성한 컴포넌트 | Spring Boot 자동 설정 |
| 핵심 어노테이션 | `@ComponentScan` | `@EnableAutoConfiguration` |

**Component Scan은 개발자가 작성한 클래스를 찾는 것이고, Auto Configuration은 필요한 환경을 자동으로 구성하는 것이다.**

참고: 교재 6페이지, 10~12페이지.

### 5. SpringApplication

SpringApplication은 쉽게 말하면 Spring Boot 애플리케이션의 실행과 초기화를 담당하는 클래스이다.

```java
SpringApplication.run(Application.class, args);
```

위 코드가 실행되면 Spring 컨테이너가 구성되고 Bean 등록, 의존성 주입 등이 이루어진다. 웹 애플리케이션이라면 내장 웹 서버도 실행된다.

개략적인 실행 흐름:

```text
main() 실행
    ↓
SpringApplication 실행
    ↓
Spring 컨테이너 초기화, Bean 등록 및 의존성 주입
    ↓
내장 웹 서버 시작 (웹 애플리케이션)
    ↓
ApplicationRunner 실행
    ↓
애플리케이션 준비 완료
```

SpringApplication 객체를 직접 생성하면 애플리케이션의 실행 유형도 지정할 수 있다.

```java
SpringApplication application =
        new SpringApplication(Application.class);

application.setWebApplicationType(WebApplicationType.SERVLET);
application.run(args);
```

| 실행 유형 | 설명 |
|---|---|
| `SERVLET` | Spring MVC 기반 웹 애플리케이션 |
| `REACTIVE` | Spring WebFlux 기반 웹 애플리케이션 |
| `NONE` | 웹 서버를 실행하지 않는 애플리케이션 |

### 6. JAR 파일

JAR(Java Archive)은 쉽게 말하면 Java 프로그램의 클래스 파일과 관련 리소스를 하나의 파일로 묶어 놓은 것이다.

Spring Boot의 실행 가능한 JAR에는 애플리케이션 실행에 필요한 의존성도 포함할 수 있다.

```text
Java 클래스 + 설정 파일 + 라이브러리
                ↓
          Maven package
                ↓
          실행 가능한 JAR
                ↓
             java -jar
```

#### JAR 파일 생성

```powershell
.\mvnw.cmd package
```

빌드가 정상적으로 완료되면 `target` 폴더에 JAR 파일이 생성된다.

#### JAR 파일 실행

```powershell
java -jar .\target\MySpringBootProject4-0.0.1-SNAPSHOT.jar
```

JAR 파일을 이용하면 IDE에서 직접 실행하지 않아도 Java 실행 환경이 갖춰진 곳에서 애플리케이션을 실행할 수 있다. 파일명은 실제 빌드 결과에 맞춰 사용한다.

### 7. ApplicationRunner

ApplicationRunner는 쉽게 말하면 **Spring Boot가 시작되는 과정에서 특정 코드를 자동으로 실행할 수 있도록 제공하는 인터페이스**이다.

초기 데이터 설정, 환경 설정값 확인, 프로그램 실행 인자 확인 등에 사용할 수 있다.

```java
@Component
public class MyRunner implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) throws Exception {
        System.out.println("ApplicationRunner 실행");
    }
}
```

| 코드 | 의미 |
|---|---|
| `@Component` | Spring Bean으로 등록 |
| `implements ApplicationRunner` | ApplicationRunner 인터페이스 구현 |
| `@Override` | 메서드 재정의 |
| `run()` | 시작 과정에서 자동으로 호출되는 메서드 |
| `ApplicationArguments` | 프로그램 실행 인자를 관리하는 객체 |

일반적인 Java 프로그램에서는 개발자가 메서드를 직접 호출하지만, ApplicationRunner는 Spring Boot가 `run()` 메서드를 호출해 준다. 이전에 학습했던 IoC(제어의 역전)가 적용되는 사례이다.

### 8. System Property와 Program Argument

Java 애플리케이션을 실행할 때 외부에서 값을 전달할 수 있으며, 전달 대상에 따라 System Property와 Program Argument로 구분할 수 있다.

#### System Property

System Property는 쉽게 말하면 JVM에 전달하는 시스템 속성이다.

```powershell
-Dserver.port=8082
```

Java에서는 다음과 같은 메서드를 통해 조회할 수 있다.

```java
System.getProperty("server.port");
```

#### Program Argument

Program Argument는 쉽게 말하면 프로그램을 실행할 때 프로그램 자체에 전달하는 인자이다.

Spring Boot에서는 다음과 같이 옵션 인자를 전달할 수 있다.

```powershell
--myboot.name=My스프링
```

ApplicationRunner를 통해 전달 여부를 확인할 수 있다.

```java
args.containsOption("myboot.name");
```

| 구분 | System Property | Program Argument |
|---|---|---|
| 전달 대상 | JVM | 애플리케이션 |
| 작성 형태 | `-Dkey=value` | `--key=value` (Spring Boot 옵션) |
| 작성 위치 | `-jar` 앞 | JAR 파일명 뒤 |
| 조회 방법 | `System.getProperty()` | `ApplicationArguments` |

```powershell
java "-Dserver.port=8082" -jar app.jar --myboot.name=My스프링
```

`-Dserver.port=8082`는 JVM으로 전달되고, `--myboot.name=My스프링`은 애플리케이션으로 전달된다.

### 9. 외부 설정(Externalized Configuration)

외부 설정은 쉽게 말하면 프로그램에서 사용하는 설정값을 Java 소스 코드 내부에 직접 작성하지 않고 외부에서 관리하는 방식이다.

Spring Boot에서는 `application.properties`, YAML 파일, OS 환경변수, System Property, Program Argument 등을 통해 외부 설정을 관리할 수 있다.

#### application.properties

```properties
server.port=8080
myboot.name=Spring
myboot.age=${random.int(1,100)}
myboot.fullName=${myboot.name} Boot
```

| 설정값 | 의미 |
|---|---|
| `server.port` | 웹 서버의 포트 번호 |
| `myboot.name` | 사용자 정의 이름 설정 |
| `random.int(1,100)` | 1 이상 100 미만의 임의 정수 |
| `myboot.fullName` | 기존 설정값을 참조하여 새로운 값 구성 |

외부 설정을 사용하면 Java 소스 코드를 수정하지 않고 설정값을 변경할 수 있으며, 개발 환경과 운영 환경의 설정을 분리하기 쉬워진다.

### 10. @Value

`@Value`는 쉽게 말하면 Spring이 관리하는 설정값을 Java 변수에 주입할 수 있도록 도와주는 어노테이션이다.

```properties
myboot.name=Spring
```

```java
@Value("${myboot.name}")
private String name;
```

```java
System.out.println(name);
```

예상 실행 결과:

```text
Spring
```

`@Value`가 `myboot.name`이라는 설정값을 찾아 `name` 변수에 넣어주는 것이다.

### 11. Environment

Environment는 쉽게 말하면 Spring이 관리하는 환경 설정값을 조회할 수 있도록 제공하는 인터페이스이다.

```java
@Autowired
private Environment environment;
```

```java
System.out.println(environment.getProperty("myboot.name"));
```

| 구분 | 역할 |
|---|---|
| `@Value` | 설정값을 변수에 주입 |
| `Environment.getProperty()` | Spring 환경 설정값 조회 |
| `System.getProperty()` | JVM 시스템 속성 조회 |
| `args.containsOption()` | 프로그램 옵션 인자 존재 여부 확인 |

### 12. 외부 설정의 우선순위

동일한 설정이 여러 위치에 존재하는 경우 Spring Boot는 우선순위에 따라 적용할 설정값을 결정한다.

| 우선순위 (높은 순) | 설정 방식 | 예시 |
|---|---|---|
| 1 | Program Argument | `--server.port=8083` |
| 2 | System Property | `-Dserver.port=8082` |
| 3 | OS 환경변수 | `SERVER_PORT=8081` |
| 4 | application.properties | `server.port=8080` |
| 5 | 기본 설정값 | Default Properties |

예를 들어 `application.properties`에 `server.port=8080`으로 작성되어 있어도 실행할 때 다음과 같이 작성하면,

```powershell
java -jar app.jar --server.port=8082
```

Program Argument의 우선순위가 더 높기 때문에 서버는 8082번 포트에서 실행된다.

참고: 교재 21~25페이지. 위 순서는 전체 우선순위 중 주요 설정 방식만 정리한 것이다.

## 오늘 직접 작성한 코드

> 실제 저장소 소스와 대조하지 못했으므로 아래는 복습용으로 재구성한 코드이다.

### 1. Spring Boot 애플리케이션 실행

**Application.java**

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 2. 외부 설정값 작성

**application.properties**

```properties
server.port=8080
myboot.name=Spring
myboot.age=${random.int(1,100)}
myboot.fullName=${myboot.name} Boot
```

### 3. ApplicationRunner를 이용한 설정값 확인

**MyRunner.java**

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class MyRunner implements ApplicationRunner {

    @Value("${myboot.name}")
    private String name;

    @Value("${myboot.age}")
    private int age;

    @Value("${myboot.fullName}")
    private String fullName;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        System.out.println("name = " + name);
        System.out.println("age = " + age);
        System.out.println("fullName = " + fullName);

        System.out.println("server.port = "
                + args.containsOption("server.port"));
        System.out.println("myboot.name = "
                + args.containsOption("myboot.name"));
    }
}
```

#### 코드 실행 과정

1. `@Component`를 통해 MyRunner를 Spring Bean으로 등록한다.
2. `@Value`를 통해 외부 설정값을 각각의 변수에 주입한다.
3. Spring Boot가 `run()` 메서드를 호출한다.
4. 변수에 저장된 설정값을 콘솔에 출력한다.
5. `containsOption()`을 통해 Program Argument의 존재 여부를 확인한다.

### 4. Maven을 이용한 JAR 파일 생성

```powershell
.\mvnw.cmd package
```

### 5. System Property와 Program Argument를 전달하여 실행

```powershell
java "-Dserver.port=8082" -jar .\target\MySpringBootProject4-0.0.1-SNAPSHOT.jar --myboot.name=My스프링
```

#### 복습 코드의 예상 실행 결과

| 항목 | 결과 |
|---|---|
| Port | 8082 (웹 서버 실행 시) |
| myboot.name | My스프링 |
| myboot.age | 임의 정수 (예: 28) |
| myboot.fullName | My스프링 Boot |
| server.port 옵션 인자 존재 여부 | false |
| myboot.name 옵션 인자 존재 여부 | true |

서버 접속 주소: `http://localhost:8082` (웹 서버가 실행된 경우)

`server.port`는 System Property로 전달했기 때문에 `args.containsOption("server.port")`의 결과가 `false`로 나타난다. 반면 `myboot.name`은 Program Argument로 전달했기 때문에 `true`로 나타난다.

또한 `myboot.fullName`은 `myboot.name`을 참조하기 때문에 변경된 설정값인 `My스프링 Boot`가 출력된다. `myboot.age`는 임의로 생성되는 값이므로 다시 실행하면 다른 값이 출력될 수 있다.

## 어려웠던 점 & 해결 과정

> 앞서 정리한 내용을 복습 관점에서 기록하였다. 실제 문제 발생 및 최종 해결 여부는 직접 확인하지 못했다.

### 1. System Property와 Program Argument의 차이

- **문제:** 두 방식 모두 외부에서 값을 전달하는데 서로 어떤 차이가 있는지 이해하기 어려울 수 있다.
- **시도:** `-Dserver.port=8082`와 `--myboot.name=My스프링`을 함께 전달하여 JAR 파일을 실행하는 방식 비교.
- **해결:** System Property는 JVM에 전달하는 속성이고, Program Argument는 애플리케이션에 전달하는 실행 인자이다.
- **교훈:** 실행 인자를 작성할 때 전달하는 값뿐만 아니라 전달 대상과 명령어에서의 위치도 중요하다.

### 2. 외부 설정값과 실행 인자의 관계

- **문제:** 서버 포트가 8082로 변경되어도 `args.containsOption("server.port")`는 `false`를 반환할 수 있다.
- **시도:** `server.port`와 `myboot.name`의 전달 방식 및 예상 출력 결과 비교.
- **해결:** `containsOption()`은 Spring의 전체 환경 설정이 아닌 Program Argument에 해당 옵션이 존재하는지를 확인하는 메서드이다.
- **교훈:** 설정값이 적용되는 것과 Program Argument에 값이 존재하는 것은 서로 다른 개념이다.

### 3. Git Pull 및 개인 GitHub 저장소 관리 (복습용)

- **문제:** 로컬 변경 사항이 원격 저장소 변경 사항과 겹치면 Pull이 중단될 수 있다.
- **시도:** `git status`와 `git remote -v`를 이용하여 로컬 변경 사항 및 원격 저장소 연결 상태 확인.
- **해결 방법:** 필요한 경우 변경 사항을 임시 저장한 후 Pull하고, 개인 원격 저장소를 확인한 후 Push한다.
- **교훈:** Pull을 진행하기 전에 로컬 변경 사항, 현재 브랜치 및 원격 저장소를 확인하는 습관이 필요하다.

```bash
git status
git remote -v
```

로컬 변경 사항을 임시 저장하고 강의 코드를 가져오는 예시:

```bash
git stash push -u
git pull --ff-only
```

필요한 경우 `git stash pop`으로 임시 저장한 내용을 복원한다. 충돌이 발생할 수 있으므로 변경 내용을 확인한다.

개인 원격 저장소가 `mine`이고 브랜치가 `main`인 경우 Push 명령어:

```bash
git push mine main
```

실제 원격 저장소 이름과 최종 Push 성공 여부는 별도 확인이 필요하다.

## 내일 계획 & 아직 모르는 것

### 내일 이어서 할 내용

- [ ] Spring Boot의 프로젝트 구조 및 실행 과정 복습
- [ ] `@SpringBootApplication`의 세 가지 구성 요소 복습
- [ ] ApplicationRunner 코드를 직접 다시 작성하기
- [ ] Maven을 이용한 JAR 파일 생성 및 실행
- [ ] System Property와 Program Argument를 각각 전달하여 실행하기
- [ ] `@Value`와 Environment를 이용한 설정값 조회
- [ ] `@ConfigurationProperties` 학습
- [ ] Spring Profile을 이용한 환경 설정 분리 학습

### 아직 흐릿한 것

- Spring Boot의 Auto Configuration이 내부적으로 동작하는 원리
- Spring 컨테이너에서 Bean이 생성되고 관리되는 구체적인 과정
- `@Value`와 `@ConfigurationProperties`의 차이
- 외부 설정값의 전체 우선순위
- Spring Profile을 이용하여 개발 환경과 운영 환경을 분리하는 방법

### 핵심 개념 복습

| 개념 | 핵심 내용 |
|---|---|
| Spring Boot | Spring 개발 및 실행을 간소화하는 프로젝트 |
| Maven | 프로젝트 의존성 및 빌드 관리 |
| Bean | Spring 컨테이너가 관리하는 객체 |
| Component Scan | 컴포넌트 탐색 및 Bean 등록 |
| Auto Configuration | 조건에 따른 자동 환경 설정 |
| SpringApplication | Spring Boot 애플리케이션 실행 및 초기화 |
| JAR | Java 클래스와 리소스를 묶어 놓은 파일 |
| ApplicationRunner | 시작 과정에서 추가 코드를 실행하는 인터페이스 |
| System Property | JVM에 전달하는 시스템 속성 |
| Program Argument | 애플리케이션에 전달하는 실행 인자 |
| `@Value` | 환경 설정값을 변수에 주입하는 어노테이션 |
| Environment | Spring 환경 설정값 조회 |
| Externalized Configuration | 소스 코드와 환경 설정값을 분리하는 방식 |

**오늘의 핵심:** Spring Boot가 자동으로 처리해 주는 부분과 개발자가 직접 설정해야 하는 부분을 구분하고, 외부에서 전달한 설정값이 어떤 과정을 통해 애플리케이션에 적용되는지 이해하는 것이 중요하다.
