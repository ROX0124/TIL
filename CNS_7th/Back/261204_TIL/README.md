# [Backend Day 14] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.04 (금) | 과목: Backend - Spring Boot & JPA

## 오늘 학습한 주제
Spring Data JPA / Fetch Join을 통한 조회 최적화와 1:1·1:N 연관관계

**수업 범위**
- 실습 2-2: Step 3. Repository (7페이지) ~ Step 8. API 테스트 (21페이지)
- 실습 2-3: 1~5페이지, Step 1. Entity — 학과와 학생의 연관관계
- 실습 프로젝트: `SpringBoot4_Project-student_department_2-3.zip`

## 오늘 배운 것 — 나만의 언어로 설명

### 1. JPQL (Java Persistence Query Language)

JPQL은 쉽게 말하면 **DB 테이블이 아니라 Java 엔티티와 필드를 기준으로 데이터를 조회하는 언어**이다. Hibernate가 실행 시 실제 SQL로 변환한다.

```sql
-- SQL: 테이블과 컬럼을 대상으로 작성
SELECT s.* FROM students s
LEFT JOIN student_details sd ON s.student_id = sd.student_id
WHERE s.student_id = 1;
```

```java
// JPQL: 엔티티와 필드를 대상으로 작성
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.studentDetail WHERE s.id = :id")
Optional<Student> findByIdWithStudentDetail(@Param("id") Long id);
```

| 구성 | 의미 |
| --- | --- |
| `SELECT s` | Student 엔티티를 조회 |
| `FROM Student s` | Student 엔티티에 별칭 s 부여 |
| `s.studentDetail` | 엔티티에 정의된 연관관계를 이용 |
| `@Query` | 쿼리를 직접 작성 |
| `:id` | 이름 기반 파라미터 |
| `@Param("id")` | 메서드 인자를 JPQL의 :id에 연결 |
| `Optional<Student>` | 조회 결과가 없을 가능성을 표현 |

`findByIdWithStudentDetail(1L)`을 호출하면 ID가 1인 학생과 상세정보를 함께 조회한다. SQL을 직접 작성하려면 `@Query(value = "...", nativeQuery = true)`를 사용한다.

### 2. N+1 문제와 Fetch Join

N+1 문제는 쉽게 말하면 **목록을 한 번 조회한 뒤 각 데이터의 연관 정보를 가져오기 위해 추가 쿼리가 N번 발생하는 현상**이다.

교재의 1:1 매핑에서는 `Student.studentDetail`이 FK를 가지지 않는 쪽이므로 LAZY로 설정해도 상세정보 존재 여부 확인 쿼리가 실행될 수 있다.

```text
학생 8명 목록 조회             1번
학생별 상세정보 조회          8번
합계                         9번
```

Fetch Join은 쉽게 말하면 **이번 조회에 필요한 연관 엔티티를 처음부터 한꺼번에 가져오는 기능**이다. 엔티티의 LAZY 설정을 유지하면서 필요한 쿼리에만 적용할 수 있다.

| 학생 수 | 일반 목록 조회 (교재 상황) | Fetch Join |
| --- | ---: | ---: |
| 4명 | 5번 | 1번 |
| 8명 | 9번 | 1번 |
| 100명 | 101번 | 1번 |

위 숫자는 교재의 1:1 조회 상황에 따른 예시이며 첨부 프로젝트의 실제 측정 결과는 아니다.

#### 일반 JOIN과 JOIN FETCH의 차이

| 구분 | 일반 JOIN | JOIN FETCH |
| --- | --- | --- |
| 목적 | 조인 조건 등을 이용한 조회 | 연관 엔티티까지 함께 로딩 |
| JPQL | `JOIN s.studentDetail` | `JOIN FETCH s.studentDetail` |
| 연관 객체 초기화 | 보장하지 않음 | 해당 연관관계를 초기화 |
| 추가 쿼리 | 발생할 수 있음 | 해당 관계의 추가 조회를 줄임 |

EAGER는 연관 데이터를 즉시 로딩하는 전략이지만 반드시 SQL 한 번으로 조회한다는 뜻은 아니다. 따라서 필요한 조회에서 Fetch Join을 선택하는 것이 핵심이다.

#### JOIN FETCH와 LEFT JOIN FETCH

실제 `DataInitRunner`에는 상세정보가 있는 Alice Johnson(CS001)과 없는 Helen Lee(CS003)가 있다.

| 학생 | 상세정보 | JOIN FETCH (INNER) | LEFT JOIN FETCH |
| --- | --- | --- | --- |
| Alice | 있음 | 조회됨 | 조회됨 |
| Helen | 없음 | 제외됨 | 조회됨 (detail: null) |

상세정보 없이도 학생이 존재할 수 있으므로 `LEFT JOIN FETCH`를 사용한다. INNER JOIN FETCH를 사용하면 존재하는 학생이 조회되지 않아 Service가 404를 반환할 수 있다. 반면 상세정보 기준 조회인 `StudentDetailRepository.findByIdWithStudent()`는 교재에서 JOIN FETCH를 사용한다.

**주의사항:** 1:N 컬렉션 Fetch Join은 SQL 결과 행을 늘릴 수 있다. 교재 2-2에서는 DISTINCT를 설명하지만 루트 엔티티 중복 제거 방식은 Hibernate 버전과 조회 형태에 따라 달라진다. 컬렉션 Fetch Join과 Pageable을 함께 사용하면 메모리에서 페이징할 수 있으므로 주의해야 한다. Fetch Join 대상에 조건을 걸어 일부 컬렉션만 로딩하는 것도 피한다.

### 3. Query Method (쿼리 메서드)

Query Method는 쉽게 말하면 **메서드 이름을 규칙에 맞게 작성하면 Spring Data JPA가 쿼리 구현을 자동으로 만들어 주는 기능**이다.

| 이름 규칙 | 의미 | 예시 |
| --- | --- | --- |
| findBy / getBy / readBy | 조회 | `findByName` |
| existsBy | 존재 여부 확인 | `existsByStudentNumber` |
| countBy | 개수 조회 | `countByName` |
| deleteBy / removeBy | 삭제 | `deleteByName` |
| And / Or | 조건 결합 | `findByNameAndStudentNumber` |
| Between | 범위 조회 | `findByDateOfBirthBetween` |
| LessThan / GreaterThan | 미만 / 초과 | `findByIdGreaterThan` |
| Like / Containing | 문자열 검색 | `findByNameContaining` |
| IsNull / IsNotNull | null 여부 | `findByEmailIsNull` |
| OrderBy | 정렬 | `findByNameOrderByStudentNumberDesc` |

`findByStudentId(Long studentId)`는 StudentDetail의 `student` 필드에서 Student의 `id`로 이동하여 조회 조건을 만든다. 단순 조건은 Query Method, Fetch Join처럼 직접 제어가 필요한 쿼리는 `@Query`를 사용한다. 표에는 복습용 예시도 포함되어 있다.

### 4. DTO의 중첩 구조와 유효성 검증

DTO(Data Transfer Object)는 쉽게 말하면 **클라이언트와 서버 사이에서 데이터를 전달하는 객체**이다. 학생과 상세정보를 한 번에 받기 위해 Request에 중첩 DTO를 추가한다.

```text
StudentDTO.Request          StudentDTO.Response
 ├─ name                     ├─ id
 ├─ studentNumber            ├─ name
 └─ detailRequest            ├─ studentNumber
     ├─ address              └─ detail
     ├─ phoneNumber              ├─ id
     ├─ email                    ├─ address
     └─ dateOfBirth              ├─ phoneNumber
                                 ├─ email
                                 └─ dateOfBirth
```

- `@Valid`: 중첩 객체의 검증 조건까지 검사한다.
- `@NotBlank`: null, 빈 문자열, 공백만 있는 문자열을 허용하지 않는다.
- `@Email`: 이메일 형식을 검증한다. 이것만으로 필수 입력이 되는 것은 아니다.
- `@Size`: 문자열 길이를 제한한다.
- `fromEntity()`: Entity를 응답 DTO로 변환한다. 상세정보가 없으면 detail을 null로 설정한다.

첨부 코드에서 상세정보 자체는 선택 입력이다. 상세정보를 보낼 경우 전화번호는 필수이며 주소와 이메일은 현재 엔티티에서 null을 허용한다. 이메일과 전화번호에는 UNIQUE 제약이 있다.

### 5. Service — 양방향 연관관계 설정과 중복 검사

연관관계의 주인(Owner)은 쉽게 말하면 **외래키를 실제로 관리하는 엔티티**이다. Student–StudentDetail 관계에서 FK는 `student_details.student_id`에 있으므로 StudentDetail이 주인이다.

```java
studentDetail.setStudent(student); // 주인: FK 관리
student.setStudentDetail(studentDetail); // 비주인: Java 객체 참조 유지
```

주인만 설정하면 DB 외래키는 정상 반영될 수 있지만 저장 직후 반대편 객체의 참조가 비어 있을 수 있다. 비주인만 설정하면 FK가 반영되지 않는다.

`CascadeType.ALL`은 저장·삭제 등의 영속성 작업을 연관 엔티티에 전파한다. Student와 StudentDetail을 양방향으로 연결하면 Student 저장 시 StudentDetail도 함께 저장할 수 있다.

중복 검사는 학번, 이메일, 전화번호가 이미 존재하는지 확인하는 과정이다. 등록 시 존재 여부를 검사하고, 수정 시에는 값이 변경되었을 때 검사하여 자기 자신의 정보가 중복으로 판단되는 것을 막는다. 애플리케이션 검사와 DB UNIQUE 제약을 함께 사용하는 것이 중요하다.

### 6. Flush와 Dirty Checking

- **영속성 컨텍스트**: JPA가 엔티티를 관리하는 공간이다.
- **Flush**: 변경 내용을 SQL로 DB에 동기화하는 과정이다. commit과 같은 의미가 아니며 조회 전에 발생할 수도 있다.
- **Dirty Checking(변경 감지)**: 영속 상태 엔티티의 값이 바뀌면 JPA가 이를 감지하여 flush 시 UPDATE SQL을 실행하는 기능이다.

교재의 오류 사례에서는 상세정보가 없는 학생에게 상세정보를 추가할 때 빈 StudentDetail을 먼저 연결하고 중복 검사를 수행했다.

```text
잘못된 순서
빈 StudentDetail 생성·연결
 → existsByEmail() 등 중복 검사 쿼리
 → AUTO flush가 발생할 수 있음
 → 값이 비어 있는 엔티티 INSERT 시도
 → NOT NULL 제약 위반 (500 오류)

개선 순서
이메일·전화번호 중복 검사
 → 상세정보가 없다면 객체 생성·양방향 연결
 → 모든 값 설정
 → 저장 및 응답
```

첨부 StudentService에는 `updateStudent_error_version()`과 개선한 `updateStudent()`가 모두 존재한다. Controller는 개선된 메서드를 호출한다. 교재는 ADDRESS의 NOT NULL 위반을 예로 들지만 현재 첨부 엔티티의 address는 null 허용이고 phoneNumber는 NOT NULL이다. 실제 제약조건을 확인한 뒤 오류를 해석해야 한다.

### 7. Controller와 API 테스트 (2-2 Step 6~8)

Controller는 쉽게 말하면 HTTP 요청을 받아 Service에 전달하고 결과를 응답하는 계층이다. DTO 내부 구조가 변경되더라도 Controller가 사용하는 Request/Response 타입이 유지되면 Controller를 변경하지 않아도 된다.

```text
HTTP 요청 → Controller → Service → Repository → JPA/Hibernate → DB
HTTP 응답 ← 응답 DTO 변환 ← 조회 및 처리 결과
```

| HTTP | 경로 | 정상 응답 | 확인 내용 |
| --- | --- | --- | --- |
| POST | `/api/students` | 201 Created | 학생 등록, 상세정보 선택 입력 |
| GET | `/api/students` | 200 OK | 목록 조회와 SQL 횟수 |
| GET | `/api/students/{id}` | 200 OK | ID로 조회 |
| GET | `/api/students/number/{studentNumber}` | 200 OK | 학번으로 조회 |
| PUT | `/api/students/{id}` | 200 OK | 정보 수정 및 상세정보 추가 |
| DELETE | `/api/students/{id}` | 204 No Content | 학생 및 상세정보 삭제 |

잘못된 입력은 400, 존재하지 않는 학생은 404, 학번·이메일·전화번호 중복은 409가 예상된다. 교재 17~21페이지의 실행 로그에서는 목록 조회가 1+N번에서 1번으로, 학번 조회는 2번에서 1번으로 개선되었다. 삭제 로그에서는 FK 관계 때문에 상세정보가 먼저 삭제되고 학생이 삭제된다.

### 8. 1:N 연관관계 — Department와 Student (2-3, 1~5페이지)

1:N(일대다)은 쉽게 말하면 **하나의 객체에 여러 객체가 연결되는 관계**이다. 하나의 학과에는 여러 학생이 속할 수 있고, 학생은 설계상 하나의 학과에 속한다.

교재 1페이지의 테이블 구조:

```text
departments                  students                     student_details
department_id (PK) ←─────── department_id (FK)
name                         student_id (PK) ←─────────── student_id (FK, UNIQUE)
code                         name                         student_detail_id (PK)
                             student_number               address, phone_number, ...

Department  1 ───── N  Student  1 ───── 0..1 StudentDetail
```

학과 행에 모든 학생 ID를 넣는 대신 학생 테이블 각 행에 소속 학과 ID를 기록한다. 이 실습의 양방향 매핑에서는 N 쪽인 Student가 FK를 관리한다.

| 구분 | Student–StudentDetail | Department–Student |
| --- | --- | --- |
| 관계 | 1:1 (상세정보 선택) | 1:N |
| 주인 | StudentDetail | Student |
| FK 위치 | student_details.student_id | students.department_id |
| 주인 어노테이션 | @OneToOne + @JoinColumn | @ManyToOne + @JoinColumn |
| 비주인 어노테이션 | @OneToOne(mappedBy="student") | @OneToMany(mappedBy="department") |
| 비주인 필드 타입 | StudentDetail | List<Student> |

`mappedBy`에는 DB 컬럼명이 아니라 상대 엔티티의 Java 필드 이름을 넣는다. Department.students에만 학생을 추가하면 FK가 반영되지 않으므로 주인인 Student.department를 설정해야 한다. 교재에서는 현재 프로젝트의 흐름상 학과의 학생 목록을 다시 읽을 필요가 없어 별도의 편의 메서드를 두지 않는다고 설명한다.

`@Builder.Default`는 Builder로 Department를 생성할 때 students의 `new ArrayList<>()` 초기값을 유지한다. 없으면 Builder에서 값을 생략했을 때 null이 될 수 있다. CascadeType.ALL에는 삭제 전파도 포함되므로 학과 삭제 시 주의한다.

현재 첨부 코드의 Student.department는 `nullable = false`가 지정되지 않았고, DataInitRunner와 학생 DTO/Service에서 학과를 설정하지 않는다. 따라서 연관관계를 매핑한 단계이며 모든 학생에게 학과 소속을 강제하는 단계까지 구현한 것은 아니다.

### 9. 연관관계별 LAZY 동작 차이 (2-3, 4~5페이지)

프록시(Proxy)는 쉽게 말하면 실제 엔티티 데이터를 아직 가져오지 않은 상태에서 참조를 대신하는 객체이다.

| 필드 | FK 보유 | 교재에서 설명한 LAZY 동작 |
| --- | --- | --- |
| StudentDetail.student | O | FK로 프록시 생성 가능 |
| Student.studentDetail | X | 상세정보 존재 여부를 확인하기 위해 추가 조회 |
| Student.department | O | FK로 프록시 생성 가능 |
| Department.students | X | 지연 초기화되는 컬렉션으로 처리 가능 |

@OneToOne, @ManyToOne의 기본 로딩 방식은 EAGER, @OneToMany의 기본 방식은 LAZY이다.

Student.studentDetail은 FK가 없어서 학생 행만 읽어서는 상세정보가 없는 것인지 아직 조회하지 않은 것인지 알 수 없다. 교재의 Hibernate 설정에서는 이 때문에 LAZY를 지정해도 추가 쿼리가 실행된다. 모든 Hibernate 환경에서 반드시 같은 동작을 한다는 의미는 아니다.

교재 4~5페이지 예시는 학과 하나와 학생 세 명을 조회한 뒤 학생별 상세정보 쿼리가 세 번 더 발생하는 상황을 보여준다. 해결 방향은 필요한 조회에 `LEFT JOIN FETCH s.studentDetail`을 적용하는 것이다. 2-3의 Repository 구현(6페이지 이후)은 다음 학습 범위로 남겨 둔다.

## 오늘 직접 작성한 코드

> 첨부 ZIP에서 확인한 실습 코드의 핵심 부분을 발췌하였다. 전체 파일을 복사한 것이 아니며 직접 타이핑한 범위 및 실행 여부는 확인되지 않았다.

### 1. StudentRepository.java

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    @Query("SELECT s FROM Student s LEFT JOIN s.studentDetail WHERE s.studentNumber = :studentNumber")
    Optional<Student> findByStudentNumber(@Param("studentNumber") String studentNumber);

    @Query("SELECT s FROM Student s LEFT JOIN FETCH s.studentDetail WHERE s.id = :id")
    Optional<Student> findByIdWithStudentDetail(@Param("id") Long id);

    @Query("SELECT s FROM Student s LEFT JOIN FETCH s.studentDetail")
    List<Student> findAllWithStudentDetail();

    boolean existsByStudentNumber(String studentNumber);
    List<Student> findByName(String studentName);
}
```

**교재와 ZIP의 차이:** 학번 조회 메서드는 첨부 코드에서 일반 LEFT JOIN만 사용하므로 상세정보까지 SQL 한 번에 로딩한다고 단정할 수 없다. 교재 2-2의 최종 개선 형태는 아래와 같다(제안 코드이며 원본은 수정하지 않았다).

```java
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.studentDetail WHERE s.studentNumber = :studentNumber")
Optional<Student> findByStudentNumber(@Param("studentNumber") String studentNumber);
```

### 2. StudentDetailRepository.java

```java
@Repository
public interface StudentDetailRepository extends JpaRepository<StudentDetail, Long> {
    Optional<StudentDetail> findByStudentId(Long studentId);

    @Query("SELECT sd FROM StudentDetail sd JOIN FETCH sd.student WHERE sd.id = :id")
    Optional<StudentDetail> findByIdWithStudent(@Param("id") Long id);

    boolean existsByPhoneNumber(String phoneNumber);
    boolean existsByEmail(String email);
}
```

### 3. StudentDTO.java (발췌)

```java
@Valid
private StudentDetailDTO detailRequest;
```

```java
public static class StudentDetailDTO {
    private String address;

    @NotBlank(message = "Phone number is required")
    @Size(max = 20, message = "Phone number cannot exceed 20 characters")
    private String phoneNumber;

    @Email
    @Size(max = 100, message = "Email cannot exceed 100 characters")
    private String email;

    private LocalDate dateOfBirth;
}
```

Response의 `fromEntity()`에서 StudentDetail이 없는 경우 detail을 null로 분기한다.

### 4. StudentService.java — 조회 및 등록

```java
public List<StudentDTO.Response> getAllStudents() {
    return studentRepository.findAllWithStudentDetail()
            .stream()
            .map(StudentDTO.Response::fromEntity)
            .toList();
}
```

`stream()`으로 목록을 순회하고 `map()`으로 각각의 Student를 응답 DTO로 변환한 뒤 `toList()`로 결과를 리스트에 담는다.

```java
// createStudent() 중 양방향 연결과 저장 부분
if (request.getDetailRequest() != null) {
    StudentDetail studentDetailEntity = StudentDetail.builder()
            .address(request.getDetailRequest().getAddress())
            .phoneNumber(request.getDetailRequest().getPhoneNumber())
            .email(request.getDetailRequest().getEmail())
            .dateOfBirth(request.getDetailRequest().getDateOfBirth())
            .student(studentEntity)
            .build();
    studentEntity.setStudentDetail(studentDetailEntity);
}
Student savedStudent = studentRepository.save(studentEntity);
return StudentDTO.Response.fromEntity(savedStudent);
```

### 5. StudentService.java — 수정 시 Flush 오류 예방

```java
// updateStudent() 중 상세정보 수정 부분
if (request.getDetailRequest() != null) {
    StudentDetail studentDetail = student.getStudentDetail();

    if (isEmailChangingAndExists(studentDetail, request.getDetailRequest())) {
        throw new BusinessException(ErrorCode.EMAIL_DUPLICATE,
                request.getDetailRequest().getEmail());
    }
    if (isPhoneNumberChangingAndExists(studentDetail, request.getDetailRequest())) {
        throw new BusinessException(ErrorCode.PHONE_NUMBER_DUPLICATE,
                request.getDetailRequest().getPhoneNumber());
    }

    if (studentDetail == null) {
        studentDetail = new StudentDetail();
        studentDetail.setStudent(student);
        student.setStudentDetail(studentDetail);
    }
    studentDetail.setAddress(request.getDetailRequest().getAddress());
    studentDetail.setPhoneNumber(request.getDetailRequest().getPhoneNumber());
    studentDetail.setEmail(request.getDetailRequest().getEmail());
    studentDetail.setDateOfBirth(request.getDetailRequest().getDateOfBirth());
}
```

```java
private boolean isEmailChangingAndExists(StudentDetail currentDetail,
                                         StudentDTO.StudentDetailDTO newDetail) {
    String currentEmail = currentDetail == null ? null : currentDetail.getEmail();
    return newDetail.getEmail() != null &&
            !newDetail.getEmail().isEmpty() &&
            (currentEmail == null || !currentEmail.equals(newDetail.getEmail())) &&
            studentDetailRepository.existsByEmail(newDetail.getEmail());
}
```

상세정보가 없는 경우에도 null을 먼저 확인한다. 새 이메일이 존재하고 기존 값과 다르며 DB에 이미 있을 때만 true를 반환한다.

### 6. Department.java — 1:N 매핑

```java
@Entity
@Table(name = "departments")
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Getter
@Setter
public class Department {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "department_id")
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String code;

    @OneToMany(
            mappedBy = "department",
            cascade = CascadeType.ALL,
            fetch = FetchType.LAZY
    )
    @Builder.Default
    private List<Student> students = new ArrayList<>();
}
```

### 7. Student.java — N:1과 1:1 매핑 (발췌)

```java
@OneToOne(fetch = FetchType.LAZY,
        mappedBy = "student",
        cascade = CascadeType.ALL)
private StudentDetail studentDetail;

@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name="department_id")
private Department department;
```

### 8. StudentDetail.java — 1:1 관계의 주인 (발췌)

```java
@OneToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "student_id", unique = true)
private Student student;
```

UNIQUE 제약으로 동일한 학생 ID를 가진 상세정보를 여러 개 저장할 수 없다(FK 값이 존재하는 경우).

### 9. API 복습용 요청 예시

첨부 DTO에 맞춰 재구성한 예시이며 실제 실행 결과가 아니다. 교재 일부 POST 예제에는 `detail`이 쓰였지만 현재 ZIP의 요청 필드는 `detailRequest`, 응답 필드는 `detail`이다.

```http
POST http://localhost:8080/api/students
Content-Type: application/json

{
  "name": "홍길동",
  "studentNumber": "S90001",
  "detailRequest": {
    "address": "서울시",
    "phoneNumber": "010-9000-0001",
    "email": "practice90001@example.com",
    "dateOfBirth": "1999-05-15"
  }
}
```

```http
GET http://localhost:8080/api/students/number/CS003
```

예상 응답(초기 데이터 정상 등록 시):

```json
{
  "id": 8,
  "name": "Helen Lee",
  "studentNumber": "CS003",
  "detail": null
}
```

ID 8은 교재 초기 데이터 예시이며 실제 실행 시 달라질 수 있다. 콘솔 Hibernate SELECT 로그에서 SQL 횟수를 비교한다. 현재 ZIP은 기본 활성 프로필이 prod(MariaDB)이고 SQL 출력이 켜져 있다. **`spring.jpa.hibernate.ddl-auto=create`는 시작 시 기존 테이블을 재생성할 수 있으므로 기존 데이터가 있는 DB에서 그대로 실행하지 않고 별도 실습 DB를 사용한다.**

## 어려웠던 점 & 해결 과정

> 교재 및 첨부 코드에서 확인한 문제 사례를 복습용으로 정리하였다. 직접 겪은 오류인지는 확인되지 않았다.

### 1. 목록 조회 시 SQL이 여러 번 실행되는 문제
- 문제: findAll() 사용 시 학생 상세정보 확인을 위한 추가 쿼리가 발생한다.
- 시도: 일반 JOIN과 Fetch Join의 차이를 비교한다.
- 해결: findAllWithStudentDetail()에 LEFT JOIN FETCH를 적용하고 Service에서 사용한다.
- 교훈: 반환 데이터뿐 아니라 실제 SQL 횟수도 확인해야 한다.

### 2. 상세정보가 없는 학생이 404로 조회되는 문제
- 문제: INNER JOIN FETCH를 사용하면 학생은 존재하지만 상세정보가 없어서 조회 결과에서 빠질 수 있다.
- 시도: Alice와 Helen의 조회 결과를 비교한다.
- 해결: LEFT JOIN FETCH를 사용한다.
- 교훈: 연관 데이터가 선택 사항인지 확인하고 적합한 조인을 선택한다.

### 3. 상세정보를 추가할 때 NOT NULL 제약 위반
- 문제: 영속 상태 학생에 빈 StudentDetail을 연결한 뒤 중복 검사 쿼리를 실행하면 AUTO flush로 미완성 데이터가 INSERT될 수 있다.
- 시도: updateStudent_error_version()과 updateStudent()의 순서를 비교한다.
- 해결: 중복 검사 후 상세정보 생성·연결 및 값 설정을 진행한다.
- 교훈: save() 호출 여부만으로 SQL 실행 시점을 판단할 수 없다.

### 4. 연관관계의 주인을 구분하는 문제
- 문제: 학과가 학생 목록을 가지므로 학과가 주인이라고 생각하기 쉽다.
- 시도: 테이블에서 외래키 위치를 확인한다.
- 해결: Student–StudentDetail 관계는 StudentDetail, Department–Student 관계는 Student가 주인이다.
- 교훈: 연관관계의 주인은 업무상 상위 객체가 아니라 해당 FK를 관리하는 쪽이다.

## 내일 계획 & 아직 모르는 것

- [ ] 2-3 교재 6페이지부터 DepartmentRepository와 학과별 조회 메서드를 학습한다.
- [ ] 일반 LEFT JOIN과 LEFT JOIN FETCH의 SQL 횟수를 직접 비교한다.
- [ ] 상세정보가 없는 학생 조회 및 상세정보 추가를 API로 테스트한다.
- [ ] Student.department와 Department.students를 언제 설정해야 하는지 연습한다.
- [ ] AUTO flush, Dirty Checking, commit의 차이를 다시 설명해 본다.

**오늘의 핵심 요약**

1. JPQL은 엔티티와 Java 필드를 대상으로 조회한다.
2. Fetch Join은 필요한 연관 데이터를 함께 로딩해 N+1 문제를 줄인다.
3. LEFT JOIN FETCH는 연관 데이터가 없는 기준 엔티티도 조회한다.
4. 양방향 관계에서는 FK를 관리하는 주인과 객체 상태를 맞추는 비주인 쪽을 구분한다.
5. 새 연관 엔티티를 연결하기 전에 검증을 끝내면 미완성 엔티티의 조기 flush를 예방할 수 있다.
6. StudentDetail은 Student와의 1:1 관계의 주인이고 Student는 Department와의 N:1 관계의 주인이다.

---

참고 자료: [수업중 2-2]Student-StudentDetail(1).docx (7~21p), [수업중 2-3]Student-StudentDetail-Department.docx (1~5p), SpringBoot4_Project-student_department_2-3.zip, TIL작성 양식.md.

작성 참고: 정확한 Day 번호가 제공되지 않아 양식의 Day N을 유지하였다. 교재와 ZIP의 차이는 별도로 표시하고 실행 결과는 교재 사례 또는 예상 결과로 구분하였다.
