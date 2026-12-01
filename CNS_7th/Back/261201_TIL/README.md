# [Backend Day 11] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.01 (화) | 과목: Spring Boot 4 (백엔드)

## 오늘 학습한 주제-
Spring Boot / 학생 관리 REST API(CRUD), DTO 및 공통 예외 처리

- 학습 저장소: [SpringBoot4_Project - student_2-1](https://github.com/ROX0124/SpringBoot4_Project/tree/student_2-1)
- 개발 환경: Java 17, Spring Boot 4.0.10, Spring Data JPA, MariaDB/H2, Lombok, Jakarta Validation (pom.xml 기준)
- 학습 범위: `StudentController`, `StudentService`, `StudentRepository`, `Student`, `StudentDTO`, 예외 처리 클래스 및 초기 데이터 등록 코드

## 오늘 배운 것 — 나만의 언어로 설명

### 1. REST API와 CRUD

REST API는 쉽게 말하면 클라이언트가 서버에 데이터를 요청하거나 변경할 수 있도록 HTTP 주소와 메서드를 이용해 제공하는 통신 창구이다.

CRUD는 데이터를 생성(Create), 조회(Read), 수정(Update), 삭제(Delete)하는 기본 기능이다. 이번 프로젝트에서는 학생 데이터를 관리한다.

| 기능 | HTTP 메서드 | 요청 주소 | 성공 상태 코드 |
| --- | --- | --- | --- |
| 학생 등록 | POST | `/api/students` | 201 Created |
| 학생 전체 조회 | GET | `/api/students` | 200 OK |
| ID로 학생 조회 | GET | `/api/students/{id}` | 200 OK |
| 학번으로 학생 조회 | GET | `/api/students/number/{studentNumber}` | 200 OK |
| 학생 수정 | PUT | `/api/students/{id}` | 200 OK |
| 학생 삭제 | DELETE | `/api/students/{id}` | 204 No Content |

`id`는 DB에서 자동 생성되는 기본키이고, `studentNumber`는 학생에게 부여되는 학번이다. 둘 다 학생을 식별할 수 있지만 같은 값은 아니다.

### 2. 계층형 아키텍처 (Layered Architecture)

계층형 아키텍처는 쉽게 말하면 하나의 기능을 여러 역할로 나누어 구현하는 구조이다. 모든 코드를 Controller에 작성하면 HTTP 처리, 업무 규칙, DB 접근이 섞이므로 수정과 테스트가 어려워진다.

| 구성 요소 | 역할 |
| --- | --- |
| `StudentController` | HTTP 요청을 받고 Service 호출 후 응답을 반환 |
| `StudentService` | 학번 중복 확인, 학생 등록·수정·삭제 등 업무 로직 |
| `StudentRepository` | JPA를 이용한 DB 접근 |
| `Student` | DB의 `students` 테이블과 매핑되는 Entity |
| `StudentDTO.Request` | 클라이언트가 보내는 입력 데이터 |
| `StudentDTO.Response` | 클라이언트에게 반환하는 데이터 |
| `DefaultExceptionAdvice` | 발생한 예외를 HTTP 오류 응답으로 변환 |
| `DataInitRunner` | 애플리케이션 실행 시 학생 예제 데이터 등록 |

학생 등록 흐름:

```text
클라이언트 (POST /api/students, JSON)
    ↓
StudentController (@RequestBody, @Valid)
    ↓
StudentService (중복 학번 확인, Request DTO → Entity)
    ↓
StudentRepository.save(student)
    ↓
JPA / Hibernate → Database
    ↓
Student Entity → Response DTO
    ↓
StudentController → HTTP 201 + JSON
```

### 3. Entity와 Repository

Entity는 쉽게 말하면 데이터베이스의 한 행과 연결되는 Java 객체이다. 이번 실습에서 `Student`는 `students` 테이블과 매핑된다.

| 어노테이션 | 의미 |
| --- | --- |
| `@Entity` | JPA가 관리하는 엔티티로 지정 |
| `@Table(name = "students")` | 연결할 테이블의 이름 지정 |
| `@Id` | 기본키 지정 |
| `@GeneratedValue(strategy = GenerationType.IDENTITY)` | DB의 ID 자동 생성 기능 사용 |
| `@Column(nullable = false)` | NULL을 허용하지 않도록 매핑 |
| `@Column(unique = true)` | 중복값을 허용하지 않는 제약조건 지정 |

Repository는 쉽게 말하면 DB의 데이터를 저장하고 찾는 담당자이다. `JpaRepository<Student, Long>`을 상속하면 `save()`, `findAll()`, `findById()`, `deleteById()` 등을 사용할 수 있다. `Student`는 관리 대상 Entity, `Long`은 기본키의 타입이다.

`findByStudentNumber()`처럼 정해진 규칙으로 메서드 이름을 작성하면 Spring Data JPA가 그 이름을 분석해 조회 기능을 구현한다. `existsByStudentNumber()`는 해당 학번이 존재하는지를 boolean으로 반환한다. `findByName()`도 선언되어 있지만 현재 학생 Controller에는 이름 검색 API가 연결되어 있지 않다.

### 4. DTO와 Entity의 차이

DTO(Data Transfer Object)는 쉽게 말하면 데이터를 다른 계층이나 클라이언트에 전달하기 위해 사용하는 상자이다.

- Request DTO: 사용자가 입력한 `name`, `studentNumber`를 전달한다. ID는 서버에서 생성하므로 입력받지 않는다.
- Entity: DB 저장과 JPA의 영속성 관리에 사용한다.
- Response DTO: 조회·저장된 학생의 `id`, `name`, `studentNumber`를 응답으로 전달한다.

현재 `StudentDTO`는 static 내부 클래스로 Request와 Response를 분리하고, `Response.fromEntity()` 메서드로 Entity를 DTO로 변환한다.

DTO를 사용하면 DB 구조와 외부 API의 데이터 구조를 분리할 수 있다. Entity에 필드가 추가되더라도 DTO를 수정하지 않으면 해당 필드가 자동으로 응답에 노출되지 않는다.

### 5. Validation (입력값 검증)

Validation은 쉽게 말하면 클라이언트가 보낸 데이터가 서버에서 정한 규칙을 만족하는지 검사하는 기능이다.

| 검증 | 의미 |
| --- | --- |
| `@NotBlank` | null, 빈 문자열, 공백만 있는 문자열을 허용하지 않음 |
| `@Size(max = 30)` | 이름을 최대 30자까지 허용 |
| `@Size(max = 20)` | 학번을 최대 20자까지 허용 |
| `@Valid` | Controller에서 Request DTO의 검증 실행 |

`@RequestBody`는 JSON 본문을 Java 객체로 변환하고, `@Valid`는 변환된 객체의 검증 규칙을 확인한다. 등록과 수정 요청에 모두 적용되어 있다.

형식이 올바르더라도 이미 존재하는 학번일 수 있다. 따라서 입력 형식 검증과 Service의 중복 검사(업무 규칙 검증)는 별도로 필요하다.

### 6. Optional과 Stream

`Optional`은 쉽게 말하면 조회 결과가 있을 수도, 없을 수도 있다는 것을 표현하는 객체이다.

`findById(id)`나 `findByStudentNumber(studentNumber)`의 결과가 비어 있다면 `orElseThrow()`를 통해 원하는 예외를 발생시킬 수 있다. 존재하지 않는 학생을 정상 조회한 것처럼 처리하지 않고 404 응답으로 연결할 수 있다.

`Stream`은 쉽게 말하면 여러 데이터를 순서대로 변환하거나 처리하는 기능이다. 학생 목록을 조회할 때는 다음 순서로 동작한다.

```text
List<Student> → Stream<Student>
    → map(Response::fromEntity)
    → Stream<StudentDTO.Response>
    → toList()
    → List<StudentDTO.Response>
```

`StudentDTO.Response::fromEntity`는 메서드 참조(Method Reference)이다. 이 경우 `entity -> StudentDTO.Response.fromEntity(entity)`와 같은 역할을 한다. `getAllStudentsVer1()`은 이를 단계별로 풀어 쓴 버전이고 `getAllStudents()`는 메서드 체이닝을 이용한 버전이다.

### 7. Transaction과 Dirty Checking

트랜잭션은 쉽게 말하면 하나의 업무를 구성하는 DB 작업을 하나의 단위로 관리하는 것이다. 정상적으로 완료되면 커밋하고, 롤백 대상 예외가 발생하면 변경 사항을 취소한다.

현재 `StudentService`에는 클래스 수준에서 `@Transactional(readOnly = true)`가 적용되어 있고, 등록·수정·삭제 메서드에는 별도로 `@Transactional`이 적용되어 있다. 조회와 데이터 변경의 성격을 구분한 것이다.

Dirty Checking(변경 감지)은 쉽게 말하면 JPA가 관리 중인 Entity의 값이 바뀌었는지 확인하고 필요한 UPDATE SQL을 실행하는 기능이다.

수정 메서드에서 `findById()`로 조회한 학생은 트랜잭션 안에서 관리되는 Entity이다. `setName()`과 `setStudentNumber()`로 값을 변경하면 일반적으로 트랜잭션의 flush/커밋 과정에서 변경 사항이 DB에 반영된다. 따라서 이 코드에서는 수정할 때 `save()`를 다시 호출하지 않는다.

단, 단순히 모든 Java 객체의 setter를 호출한다고 DB가 수정되는 것은 아니다. 영속 상태의 Entity와 적절한 트랜잭션이 필요하다.

### 8. 공통 예외 처리와 HTTP 상태 코드

예외 처리는 쉽게 말하면 정상적으로 처리할 수 없는 상황이 발생했을 때 원인을 정리해서 클라이언트에 알려주는 기능이다.

| 상태 코드 | 프로젝트에서의 발생 상황 |
| --- | --- |
| 400 Bad Request | 입력값 검증 실패 또는 읽을 수 없는 JSON 요청 |
| 404 Not Found | 요청한 학생이 존재하지 않음 |
| 409 Conflict | 이미 존재하는 학번으로 등록하거나 수정하려고 함 |
| 500 Internal Server Error | 일반 RuntimeException 처리 |

`ErrorCode`는 enum을 이용해 오류 메시지의 형식과 HTTP 상태 코드를 함께 관리한다. `BusinessException`은 이를 받아 업무 규칙 위반을 나타낸다. `@RestControllerAdvice`와 `@ExceptionHandler`를 사용한 `DefaultExceptionAdvice`는 예외를 잡아 JSON 오류 응답으로 바꿔 준다.

예를 들어 학번 `CS001`이 이미 존재하면 `STUDENT_NUMBER_DUPLICATE`에 해당하는 409 응답을 반환하도록 구현되어 있다.

`@Valid` 검증 실패 시에는 `MethodArgumentNotValidException`을 처리하여 `errors`라는 Map에 필드 이름과 오류 메시지를 저장한다. 이 응답의 구조는 `BusinessException`의 `ErrorObject`와 다르다.

### 9. 초기 데이터와 실행 환경

`DataInitRunner`는 `CommandLineRunner`를 구현하여 애플리케이션 시작 시 학생 8명의 데이터를 `saveAll()`로 등록한다. 예를 들어 `Alice Johnson`의 학번은 `CS001`이고 `Bob Smith`의 학번은 `CS002`이다.

`application.properties`에서는 기본 활성 프로파일이 `prod`로 설정되어 있다.

| 프로파일 | 데이터베이스 | 특징 |
| --- | --- | --- |
| `prod` | MariaDB | 환경변수로 연결 설정을 지정할 수 있으며 `ddl-auto=create` 사용 |
| `test` | H2 | `jdbc:h2:mem:testdb` 인메모리 DB 사용 |

현재 `prod`의 `ddl-auto=create`는 시작 시 스키마를 새로 생성하므로 기존 데이터가 사라질 수 있다. 실제 운영 DB가 아닌 연습용 DB에서만 사용해야 한다. 초기 데이터 등록 또한 중복 여부를 확인하지 않으므로 기존 데이터를 유지하는 설정으로 바꿀 때는 별도 처리가 필요하다.

## 오늘 직접 작성한 코드

아래는 브랜치에 있는 핵심 코드를 학습용으로 발췌한 것이다. import, package 선언 또는 일부 메서드는 생략되어 있다.

### 1. Student.java — Entity 정의

```java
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
}
```

`@Builder`는 원하는 필드를 지정하여 객체를 생성할 수 있도록 Lombok이 빌더 코드를 만들어 주는 어노테이션이다. `@Getter`, `@Setter` 등도 반복되는 Java 코드를 줄여 준다.

### 2. StudentRepository.java — DB 접근

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    Optional<Student> findByStudentNumber(String studentNumber);

    boolean existsByStudentNumber(String studentNumber);

    List<Student> findByName(String studentName);
}
```

인터페이스의 구현체를 직접 작성하지 않아도 Spring Data JPA가 Repository 구현 객체를 생성하여 Bean으로 등록한다.

### 3. StudentDTO.java — 요청과 응답 분리

```java
public class StudentDTO {
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class Request {
        @NotBlank(message = "Student name is required")
        @Size(max = 30, message = "Student name cannot exceed 30 characters")
        private String name;

        @NotBlank(message = "Student number is required")
        @Size(max = 20, message = "Student number cannot exceed 20 characters")
        private String studentNumber;
    }

    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class Response {
        private Long id;
        private String name;
        private String studentNumber;

        public static Response fromEntity(Student student) {
            return Response.builder()
                    .id(student.getId())
                    .name(student.getName())
                    .studentNumber(student.getStudentNumber())
                    .build();
        }
    }
}
```

`fromEntity()`는 Entity에서 필요한 필드만 꺼내 Response DTO를 생성하는 정적 메서드이다.

### 4. StudentService.java — 업무 로직

```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
public class StudentService {
    private final StudentRepository studentRepository;

    @Transactional
    public StudentDTO.Response createStudent(StudentDTO.Request request) {
        if (studentRepository.existsByStudentNumber(request.getStudentNumber())) {
            throw new BusinessException(
                    ErrorCode.STUDENT_NUMBER_DUPLICATE,
                    request.getStudentNumber());
        }

        Student student = Student.builder()
                .name(request.getName())
                .studentNumber(request.getStudentNumber())
                .build();

        Student savedStudent = studentRepository.save(student);
        return StudentDTO.Response.fromEntity(savedStudent);
    }

    public StudentDTO.Response getStudentById(Long id) {
        Student student = studentRepository.findById(id)
                .orElseThrow(() -> new BusinessException(
                        ErrorCode.RESOURCE_NOT_FOUND, "Student", "id", id));
        return StudentDTO.Response.fromEntity(student);
    }

    public StudentDTO.Response getStudentByStudentNumber(String studentNumber) {
        Student student = studentRepository.findByStudentNumber(studentNumber)
                .orElseThrow(() -> new BusinessException(
                        ErrorCode.RESOURCE_NOT_FOUND,
                        "Student", "Student Number", studentNumber));
        return StudentDTO.Response.fromEntity(student);
    }

    public List<StudentDTO.Response> getAllStudents() {
        return studentRepository.findAll()
                .stream()
                .map(StudentDTO.Response::fromEntity)
                .toList();
    }

    @Transactional
    public StudentDTO.Response updateStudent(Long id, StudentDTO.Request request) {
        Student student = studentRepository.findById(id)
                .orElseThrow(() -> new BusinessException(
                        ErrorCode.RESOURCE_NOT_FOUND, "Student", "id", id));

        if (!student.getStudentNumber().equals(request.getStudentNumber()) &&
                studentRepository.existsByStudentNumber(request.getStudentNumber())) {
            throw new BusinessException(
                    ErrorCode.STUDENT_NUMBER_DUPLICATE,
                    request.getStudentNumber());
        }

        student.setName(request.getName());
        student.setStudentNumber(request.getStudentNumber());

        return StudentDTO.Response.fromEntity(student);
    }

    @Transactional
    public void deleteStudent(Long id) {
        if (!studentRepository.existsById(id)) {
            throw new BusinessException(
                    ErrorCode.RESOURCE_NOT_FOUND, "Student", "id", id);
        }

        studentRepository.deleteById(id);
    }
}
```

수정 로직에서 두 조건을 `&&`로 연결한 이유는 기존 학번을 그대로 유지하는 경우에는 자기 자신의 학번을 중복으로 판단하면 안 되기 때문이다. 학번을 실제로 변경하고, 변경하려는 학번이 이미 존재하는 경우에만 예외를 발생시킨다.

`@RequiredArgsConstructor`는 초기화되지 않은 final 필드를 받는 생성자를 생성하므로 Spring이 `StudentRepository`를 생성자 주입할 수 있다.

### 5. StudentController.java — HTTP 요청과 응답

```java
@RestController
@RequestMapping("/api/students")
@RequiredArgsConstructor
public class StudentController {
    private final StudentService studentService;

    @PostMapping
    public ResponseEntity<StudentDTO.Response> createStudent(
            @Valid @RequestBody StudentDTO.Request request) {
        StudentDTO.Response createdStudent = studentService.createStudent(request);
        return new ResponseEntity<>(createdStudent, HttpStatus.CREATED);
    }

    @GetMapping("/{id}")
    public ResponseEntity<StudentDTO.Response> getStudentById(@PathVariable Long id) {
        StudentDTO.Response student = studentService.getStudentById(id);
        return ResponseEntity.ok(student);
    }

    @GetMapping("/number/{studentNumber}")
    public ResponseEntity<StudentDTO.Response> getStudentByStudentNumber(
            @PathVariable String studentNumber) {
        StudentDTO.Response student =
                studentService.getStudentByStudentNumber(studentNumber);
        return ResponseEntity.ok(student);
    }

    @GetMapping
    public ResponseEntity<List<StudentDTO.Response>> getAllStudents() {
        List<StudentDTO.Response> students = studentService.getAllStudents();
        return ResponseEntity.ok(students);
    }

    @PutMapping("/{id}")
    public ResponseEntity<StudentDTO.Response> updateStudent(
            @PathVariable Long id,
            @Valid @RequestBody StudentDTO.Request request) {
        StudentDTO.Response updatedStudent = studentService.updateStudent(id, request);
        return ResponseEntity.ok(updatedStudent);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteStudent(@PathVariable Long id) {
        studentService.deleteStudent(id);
        return ResponseEntity.noContent().build();
    }
}
```

- `@RestController`: 메서드 반환값을 HTTP 응답 본문으로 전달하도록 하는 어노테이션이다. DTO는 일반적으로 JSON으로 직렬화된다.
- `@RequestMapping`: 공통 요청 주소를 지정한다.
- `@PathVariable`: URL 경로에 포함된 값을 메서드 인자로 전달받는다.
- `ResponseEntity`: HTTP 상태 코드, 헤더, 응답 본문을 제어할 수 있다.
- `ResponseEntity<Void>`: 삭제 요청처럼 응답 본문이 필요 없는 경우에 사용한다.

### 6. ErrorCode.java / BusinessException.java — 업무 예외

`ErrorCode.java`의 일부:

```java
@Getter
@RequiredArgsConstructor
public enum ErrorCode {
    RESOURCE_NOT_FOUND("%s not found with %s: %s", HttpStatus.NOT_FOUND),
    STUDENT_NUMBER_DUPLICATE(
            "Student already exists with student number: %s", HttpStatus.CONFLICT);

    private final String messageTemplate;
    private final HttpStatus httpStatus;

    public String formatMessage(Object... args) {
        return String.format(messageTemplate, args);
    }
}
```

`BusinessException.java`의 ErrorCode를 사용하는 생성자 부분:

```java
public BusinessException(ErrorCode errorCode, Object... args) {
    this.message = errorCode.formatMessage(args);
    this.httpStatus = errorCode.getHttpStatus();
}
```

`Object... args`는 개수가 정해지지 않은 인자를 받을 수 있는 가변 인자이다. `String.format()`은 전달받은 인자를 메시지 템플릿의 `%s` 자리에 넣는다.

### 7. DefaultExceptionAdvice.java — 예외 응답 처리

업무 예외 처리 메서드:

```java
@ExceptionHandler(BusinessException.class)
public ResponseEntity<ErrorObject> handleResourceNotFoundException(BusinessException ex) {
    ErrorObject errorObject = new ErrorObject();
    errorObject.setStatusCode(ex.getHttpStatus().value());
    errorObject.setMessage(ex.getMessage());

    log.error(ex.getMessage(), ex);

    return new ResponseEntity<ErrorObject>(
            errorObject, HttpStatusCode.valueOf(ex.getHttpStatus().value()));
}
```

검증 실패 시 필드별 오류를 수집하는 핵심 코드:

```java
Map<String, String> errors = new HashMap<>();
ex.getBindingResult()
        .getAllErrors()
        .forEach((error) -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            errors.put(fieldName, errorMessage);
        });

ValidationErrorResponse response =
        new ValidationErrorResponse(
                400,
                "입력항목 검증 오류",
                LocalDateTime.now(),
                errors
        );

return ResponseEntity.badRequest().body(response);
```

이 코드는 각각의 입력 오류가 어떤 필드에서 발생했는지 알려준다. 현재 DTO의 검증 규칙은 필드 단위이다.

### 8. 실행 및 API 확인 방법 (복습용)

실제 DB 데이터를 보호하기 위해 프로젝트 루트에서 test 프로파일을 지정해 실행하는 예시이다. Java와 Maven 의존성 준비가 필요하다.

Git Bash:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=test
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=test"
```

기본 포트 8080을 사용한다는 가정하에 브라우저에서 `http://localhost:8080/api/students`로 접근한다. POST, PUT, DELETE 요청은 Postman 등 HTTP 클라이언트로 확인한다.

등록 요청 예시:

```http
POST http://localhost:8080/api/students
Content-Type: application/json

{
  "name": "Kim Student",
  "studentNumber": "TEST001"
}
```

예상 응답 (HTTP 201, ID는 DB에서 생성하므로 예시 값):

```json
{
  "id": 9,
  "name": "Kim Student",
  "studentNumber": "TEST001"
}
```

| 확인할 요청 | 예상 결과 |
| --- | --- |
| `GET /api/students` (초기화 직후) | 초기 학생 8명, HTTP 200 |
| `GET /api/students/number/CS001` | Alice Johnson, HTTP 200 |
| 위 POST 요청 최초 실행 | 학생 등록, HTTP 201 |
| 동일 POST 요청 재실행 | 학번 중복, HTTP 409 |
| POST에서 name을 공백으로 입력 | 검증 실패, HTTP 400 |
| 존재하지 않는 학번으로 GET | HTTP 404 |
| 등록 결과의 ID로 PUT (name과 studentNumber 모두 입력) | 수정된 DTO, HTTP 200 |
| 등록 결과의 ID로 DELETE | 응답 본문 없음, HTTP 204 |

학번 중복 시 예상 오류 본문의 주요 필드 (실제 응답에는 timestamp도 포함):

```json
{
  "statusCode": 409,
  "message": "Student already exists with student number: TEST001"
}
```

## 어려웠던 점 & 해결 과정

> 실제 수업 중 발생한 오류 기록은 제공되지 않았으므로, 아래 내용은 소스에서 확인한 문제 상황과 해결 방식에 대한 복습 정리이다.

### 1. 학번이 중복되는 문제
- 문제: 같은 학번으로 학생을 여러 번 등록하거나, 다른 학생의 학번으로 수정할 수 있다.
- 시도: `existsByStudentNumber()`를 통해 등록 전과 학번 변경 시 기존 학번을 확인한다.
- 해결: 중복이면 `BusinessException`을 발생시키고 `ErrorCode.STUDENT_NUMBER_DUPLICATE`에 따라 409를 반환한다. DB에도 unique 제약조건을 선언한다.
- 교훈: 입력 형식이 맞아도 업무 규칙을 만족하지 않을 수 있다. 동시에 들어오는 중복 요청까지 고려하려면 DB 제약조건과 해당 예외 처리도 중요하다.

### 2. 조회 결과가 존재하지 않는 문제
- 문제: 존재하지 않는 학생을 조회하거나 수정하려는 요청이 들어올 수 있다.
- 시도: `Optional`을 반환하는 조회 메서드를 사용한다.
- 해결: `orElseThrow()`로 예외를 발생시키고 공통 예외 처리 클래스에서 404 응답을 반환한다.
- 교훈: 정상 처리뿐 아니라 데이터가 없는 경우까지 설계해야 한다.

### 3. 수정 코드에 save()가 없는 이유
- 문제: 등록 코드에는 save()가 있지만 수정 코드에는 없어서 동작 원리를 이해하기 어렵다.
- 시도: `@Transactional`, Entity의 상태, setter 호출 위치를 확인한다.
- 해결: 트랜잭션 안에서 조회한 영속 Entity의 변경을 JPA가 감지하여 UPDATE SQL을 실행하는 구조임을 정리한다.
- 교훈: 일반 Java 객체의 변경과 JPA가 관리하는 Entity의 변경은 다르다.

### 4. 입력 오류가 발생하는 위치
- 문제: Controller의 입력 검증과 Service의 중복 검사에서 발생하는 오류를 혼동할 수 있다.
- 시도: `@Valid`와 `BusinessException`의 위치 및 예외 처리 메서드를 비교한다.
- 해결: 입력 형식 검증 실패는 400, 학생 없음은 404, 학번 중복은 409로 구분한다.
- 교훈: HTTP 상태 코드만 봐도 문제 원인을 어느 정도 파악할 수 있도록 응답을 설계해야 한다.

## 내일 계획 & 아직 모르는 것

- [ ] Entity → Repository → DTO → Service → Controller 순서로 학생 API 코드를 직접 다시 작성해 보기
- [ ] Postman으로 등록·조회·수정·삭제와 400·404·409 응답을 확인하기
- [ ] 수정 시 Hibernate의 UPDATE SQL이 언제 발생하는지 확인하기
- [ ] `Optional.orElseThrow()`와 람다식, 메서드 참조를 각각 직접 작성하기
- [ ] `@Transactional(readOnly = true)`와 일반 `@Transactional`의 차이 복습하기
- [ ] `ErrorCode`, `BusinessException`, `DefaultExceptionAdvice`가 연결되는 과정을 다시 설명해 보기
- [ ] `findByName()`을 이용한 이름 검색 API를 추가해 보기 (추가 실습)
- [ ] 학생 API 전용 테스트 코드 작성하기 (현재 ZIP에는 학생 전용 테스트 클래스가 없음)

아직 흐릿한 것: 영속성 컨텍스트의 생명주기, flush와 commit의 차이, 동시 요청 시 중복 학번 처리, 예외별 JSON 구조를 일관되게 만드는 방법.

**오늘의 핵심 요약:** Controller는 HTTP 요청을 처리하고, Service는 업무 규칙을 담당하며, Repository는 DB에 접근한다. Entity와 DTO를 분리하고 Validation과 공통 예외 처리를 적용하면 각 역할이 명확한 REST API를 구현할 수 있다.
