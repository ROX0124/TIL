# [Backend Day 15] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.07 (월) | 과목: Spring Boot

## 오늘 학습한 주제
Spring Boot / JPA 1:N 연관관계 매핑, Projection 및 계층별 테스트

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Student와 Department의 1:N 연관관계

연관관계 매핑은 쉽게 말하면 DB 테이블 사이의 관계를 Java 객체 사이의 참조 관계로 표현하는 것이다. 하나의 학과에 여러 학생이 속하므로 Department에서 Student를 보면 1:N, Student에서 Department를 보면 N:1이다.

```text
student_departments (1)             students (N)
-----------------------             -------------------------
department_id (PK)     <---------- department_id (FK)
name                                student_id (PK)
code                                name, studentNumber
```

객체에서는 `Department.students`로 학생 목록을 참조하고, `Student.department`로 소속 학과를 참조한다.

| 어노테이션/속성 | 의미 |
|---|---|
| `@OneToMany` | 학과 하나가 여러 학생을 참조 |
| `@ManyToOne` | 여러 학생이 하나의 학과를 참조 |
| `@JoinColumn(name="department_id")` | Student 테이블에 매핑할 외래키 컬럼 지정 |
| `mappedBy = "department"` | 외래키를 관리하는 Student의 Java 필드명 지정 |
| `FetchType.LAZY` | 연관 객체를 필요한 시점에 가져오도록 요청 |
| `@Builder.Default` | Lombok 빌더 사용 시에도 컬렉션 초기값 유지 |

연관관계의 주인은 외래키를 관리하는 쪽이다. 이번 코드에서는 Student가 주인이다. `department.getStudents().add(student)`만 호출하는 것이 아니라 `student.setDepartment(department)` 또는 빌더의 `.department(department)`로 주인 쪽을 설정해야 DB 외래키에 반영된다. 양쪽 객체를 모두 연결하면 메모리상의 관계도 일관되게 유지된다.

실제 `Student`에는 `StudentDetail`과의 1:1 관계도 있으며 `cascade = CascadeType.ALL`이 적용된다. 반면 `Department.students`에는 cascade가 선언되어 있지 않다. 따라서 학과를 저장한다고 학생이 자동 저장되는 것은 아니며, 학생이 존재하는 학과는 서비스에서 삭제를 제한한다. 참고로 현재 `@JoinColumn`에는 `nullable=false`가 명시되어 있지 않지만 학생 등록 DTO와 서비스는 학과 ID를 필수로 검증한다.

### 2. Spring Data JPA Projection

Projection은 쉽게 말하면 조회 결과 중 필요한 정보만 원하는 형태로 가져오는 기능이다. 이번 수업에서는 학과의 `id`, `name`, `code`, `studentCount`를 한 번에 조회하는 `DepartmentSummary` 인터페이스를 사용한다.

기존 `findAll()` 방식에서 `department.getStudents().size()`로 학생 수를 구하면 학생 엔티티를 로딩해야 하고, 연관관계에 따라 추가 SQL이 발생한다. 학생 목록이 아니라 학생 수만 필요한 경우에는 DB에서 `COUNT`로 계산하는 것이 효율적이다.

| JPQL 구문 | 역할 |
|---|---|
| `SELECT d.id AS id, ...` | 필요한 데이터와 결과 별칭 지정 |
| `FROM Department d` | Department 엔티티를 조회 대상으로 지정 |
| `LEFT JOIN d.students s` | 학생이 없는 학과도 조회 |
| `COUNT(s) AS studentCount` | 학과별로 실제 연결된 학생 수 집계 (없으면 0) |
| `GROUP BY d.id, d.name, d.code` | 학과별로 묶어서 집계 |
| `ORDER BY d.id` | 학과 ID 순으로 정렬 |

JPQL은 테이블명 대신 Entity 이름, 컬럼명 대신 Java 필드명을 사용하는 객체 중심 쿼리이다. 별칭 `studentCount`는 `DepartmentSummary.getStudentCount()`와 대응한다. Spring Data JPA가 조회 결과를 담는 프록시를 생성하므로 인터페이스 구현 클래스를 직접 작성하지 않아도 된다.

#### N+1 문제와 조회 목적별 선택

N+1 문제는 처음 한 번 조회한 결과의 각 연관 객체를 가져오기 위해 추가 조회가 반복되는 현상이다. 배치 로딩 등 설정에 따라 실제 SQL 횟수는 달라질 수 있다.

`DepartmentService.java`의 주석에는 학과 4개, 학생 8명 기준 측정 결과가 기록되어 있다.

| 방식 | SQL 횟수(소스 주석) | 로딩 행 수(소스 주석) |
|---|---:|---:|
| `findAll()` 후 학생 수 계산 | 10 | 20 |
| `findAllSummaries()` | 1 | 4 |

위 수치는 소스 주석의 기록이며 이번 TIL 작성 시 다시 측정한 결과는 아니다.

학과 목록에는 Projection을, 학과 상세 조회에는 `LEFT JOIN FETCH`를 사용한다. Fetch Join은 필요한 연관 Entity를 함께 가져오는 방식으로, Projection처럼 일부 값만 집계하여 반환하는 것과 목적이 다르다. 코드에서는 학생 상세정보까지 함께 조회하도록 구성되어 있다.

### 3. Department 관련 계층 구현

교재 60쪽의 Spring Data JPA 아키텍처처럼 Controller, Service, Repository를 분리하여 구현한다.

```text
GET /api/departments
    -> DepartmentController.getAllDepartments()
    -> DepartmentService.getAllDepartments()
    -> DepartmentRepository.findAllSummaries()
    -> DB에서 학과별 학생 수 집계
    -> DepartmentSummary
    -> DepartmentDTO.SimpleResponse.fromSummary()
    -> ResponseEntity.ok(...) -> JSON 응답
```

| 구성 | 실제 클래스 | 역할 |
|---|---|---|
| Entity | Department, Student | DB 데이터와 객체 매핑 |
| Repository | DepartmentRepository | CRUD, JPQL 조회 |
| Projection | DepartmentSummary | 학과 정보 및 학생 수 조회 결과 |
| DTO | DepartmentDTO | API 요청·응답 형태 정의 |
| Service | DepartmentService | 조회, DTO 변환, 중복 검사 및 삭제 제한 |
| Controller | DepartmentController | HTTP 요청과 응답 처리 |

`DepartmentDTO.Request`는 name과 code의 필수 입력 및 최대 길이(100자, 10자)를 검증한다. `SimpleResponse`는 학과 기본 정보와 필요한 경우 학생 수를 포함하고, `Response`는 학생 수와 학생 목록까지 포함한다. 학생 응답에 들어가는 학과 기본 정보는 `fromEntity()`로 변환하며 `studentCount`를 채우지 않는다. `@JsonInclude(NON_NULL)`에 의해 이 경우 JSON에 해당 필드가 생략된다.

`@Transactional(readOnly = true)`는 조회 위주의 서비스에 적용하며, 등록·수정·삭제 메서드에는 별도의 `@Transactional`을 적용한다. 일반 서비스 트랜잭션은 정상 완료 시 기본적으로 커밋된다.

| HTTP 메서드 | 경로 | 정상 상태 코드 |
|---|---|---|
| GET | `/api/departments` | 200 |
| GET | `/api/departments/{id}` | 200 |
| GET | `/api/departments/code/{code}` | 200 |
| GET | `/api/departments/{id}/students` | 200 |
| POST | `/api/departments` | 201 |
| PUT | `/api/departments/{id}` | 200 |
| DELETE | `/api/departments/{id}` | 204 |

존재하지 않는 학과는 404, 중복된 학과 코드·이름이나 학생이 남아 있는 학과 삭제 요청은 409, 유효하지 않은 요청 입력은 400을 반환하도록 구성되어 있다.

### 4. RepositoryTest, ServiceTest, ControllerTest

테스트 코드는 쉽게 말하면 실제 동작 결과가 기대하는 값과 동일한지 자동으로 확인하는 코드이다.

| 비교 | RepositoryTest | ServiceTest | ControllerTest |
|---|---|---|---|
| 어노테이션 | `@DataJpaTest` | `@SpringBootTest`, `@Transactional` | `@WebMvcTest` |
| 로딩 범위 | JPA 관련 슬라이스 | 전체 Spring 컨텍스트 | MVC 웹 슬라이스 |
| DB | H2 테스트 DB | H2 테스트 DB | 실제 DB 불필요 |
| 주요 검증 | 매핑, 쿼리, 집계 | 비즈니스 로직, 예외, Repository 연동 | HTTP 상태, JSON, 입력 검증 |
| Mock | 사용하지 않음 | 사용하지 않음 | `@MockitoBean`으로 두 Service 대체 |

- `@ActiveProfiles("test")`: Repository/Service 테스트에 테스트 환경 설정을 적용한다. 실제 테스트 설정은 H2 인메모리 DB 및 `ddl-auto=create-drop`을 사용한다.
- `@DataJpaTest`: 기본적으로 테스트 트랜잭션을 적용하고 종료 후 롤백한다.
- `@SpringBootTest`: 실제 애플리케이션의 Bean 연결을 이용한다. 테스트 클래스의 `@Transactional`은 기본적으로 각 테스트 종료 시 롤백되도록 한다.
- `@WebMvcTest`: 실제 서버를 띄우지 않고 `MockMvc`로 HTTP 요청과 응답을 검증한다. 실제 소스는 `@MockitoBean`으로 DepartmentService와 StudentService를 대체한다.
- `flush()`: 영속성 컨텍스트의 변경을 DB에 반영한다(커밋과는 다르다).
- `clear()`: 영속성 컨텍스트를 비워 다시 조회할 때 기존 관리 객체 대신 DB 조회가 일어나도록 한다.
- `@BeforeEach`: 각각의 테스트 전 데이터 준비, `@Nested`: 기능별 테스트 분류, `@DisplayName`: 테스트 의도 표시.
- Given(준비) → When(실행) → Then(검증) 순서로 테스트를 작성한다.

## 오늘 직접 작성한 코드

아래 코드는 첨부된 프로젝트의 실제 소스 발췌이다. 이해에 필요한 부분 위주로 정리했으며, 패키지 선언과 일부 import 및 다른 메서드는 생략하였다.

### 1. Department.java / Student.java


```java
@Entity
@Table(name = "student_departments")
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

    //양방향에서 Department에서 Student를 참조할 수 있도록 FK에 해당하는 필드명 mappedBy에 설정한다.
    @OneToMany(
            mappedBy = "department",
            fetch = FetchType.LAZY
    )
    //빌더패턴을 적용했을때 변수에 명시적으로 초기화 한 값이 유지 되도록 해주는 어노테이션
    @Builder.Default
    private List<Student> students = new ArrayList<>();
}
```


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

    @OneToOne(fetch = FetchType.LAZY,
            mappedBy = "student",
            cascade = CascadeType.ALL)
    private StudentDetail studentDetail;

    //N:1 Student와 Department 관계에서 N쪽에 해당하는 Student가 FK를 가진다.(Owner이다)
    //FK에 해당하는 필드 선언
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name="department_id")
    private Department department;
}
```

`Department.students`는 `mappedBy`로 역방향 탐색을 제공한다. `Student.department`가 실제 외래키를 관리한다.

### 2. DepartmentSummary.java / DepartmentRepository.java


```java
public interface DepartmentSummary {

    Long getId();

    String getName();

    String getCode();

    /** 해당 학과에 속한 학생 수 */
    Long getStudentCount();
}
```


```java
@Repository
public interface DepartmentRepository extends JpaRepository<Department, Long> {
    
    Optional<Department> findByCode(String code);

    //학과 목록과 학생 수를 한 번의 쿼리로 함께 조회한다.
    //LEFT JOIN 이므로 학생이 없는 학과도 studentCount = 0 으로 조회된다.
    //AS 별칭이 DepartmentSummary 의 메서드 이름과 짝을 이룬다.
    @Query("SELECT d.id AS id, d.name AS name, d.code AS code, COUNT(s) AS studentCount "
            + "FROM Department d LEFT JOIN d.students s "
            + "GROUP BY d.id, d.name, d.code ORDER BY d.id")
    List<DepartmentSummary> findAllSummaries();
    
    //학생의 studentDetail 까지 함께 가져온다.
    //Student.studentDetail 은 mappedBy 쪽 @OneToOne 이라 LAZY 가 동작하지 않고,
    //학생 수만큼 상세정보 조회 쿼리가 추가로 발생하므로 여기서 함께 조회한다.
    @Query("SELECT d FROM Department d "
            + "LEFT JOIN FETCH d.students s "
            + "LEFT JOIN FETCH s.studentDetail "
            + "WHERE d.id = :id")
//    @Query("SELECT d FROM Department d "
//            + "LEFT JOIN FETCH d.students s "
//            + "WHERE d.id = :id")
    Optional<Department> findByIdWithStudents(@Param("id") Long id);

    //학과코드로 조회할 때에도 소속 학생을 함께 가져온다 ( 지연로딩 추가 조회를 없앤다 )
    @Query("SELECT d FROM Department d "
            + "LEFT JOIN FETCH d.students s "
            + "LEFT JOIN FETCH s.studentDetail "
            + "WHERE d.code = :code")
    Optional<Department> findByCodeWithStudents(@Param("code") String code);
    
    boolean existsByCode(String code);
    
    boolean existsByName(String name);
}
```

`findAllSummaries()`는 집계된 데이터, `findByIdWithStudents()`와 `findByCodeWithStudents()`는 연관 Entity를 포함한 상세 데이터를 반환한다.

### 3. DepartmentDTO.java — SimpleResponse 변환


```java
public static SimpleResponse fromSummary(DepartmentSummary summary) {
    return SimpleResponse.builder()
            .id(summary.getId())
            .name(summary.getName())
            .code(summary.getCode())
            .studentCount(summary.getStudentCount())
            .build();
}
```

조회 결과를 API 응답 DTO로 변환하여 Entity나 Projection 객체를 그대로 노출하지 않는다.

### 4. DepartmentService.java


```java
public List<DepartmentDTO.SimpleResponse> getAllDepartments() {
    return departmentRepository.findAllSummaries()
            .stream()
            .map(DepartmentDTO.SimpleResponse::fromSummary)
            .toList();
}
```


```java
public DepartmentDTO.Response createDepartment(DepartmentDTO.Request request) {
    // Validate department code is not already in use
    if (departmentRepository.existsByCode(request.getCode())) {
        throw new BusinessException(ErrorCode.DEPARTMENT_CODE_DUPLICATE,
                request.getCode());
    }

    // Validate department name is not already in use
    if (departmentRepository.existsByName(request.getName())) {
        throw new BusinessException(ErrorCode.DEPARTMENT_NAME_DUPLICATE,
                request.getName());
    }

    // Create department entity
    Department department = Department.builder()
            .name(request.getName())
            .code(request.getCode())
            .build();

    // Save and return the department
    Department savedDepartment = departmentRepository.save(department);
    return DepartmentDTO.Response.fromEntity(savedDepartment);
}
```


```java
public void deleteDepartment(Long id) {
    if (!departmentRepository.existsById(id)) {
        throw new BusinessException(ErrorCode.RESOURCE_NOT_FOUND,
                "Department", "id", id);
    }

    // Check if department has students
    Long studentCount = studentRepository.countByDepartmentId(id);
    if (studentCount > 0) {
        throw new BusinessException(ErrorCode.DEPARTMENT_HAS_STUDENTS,
                id, studentCount);
    }

    departmentRepository.deleteById(id);
}
```

`createDepartment()`는 이름과 코드 중복을 검사하고 `deleteDepartment()`는 학과 존재 여부와 소속 학생 수를 검사한다. 위 두 메서드에는 원본에서 각각 `@Transactional`이 선언되어 있다. 클래스에는 `@Service`, `@RequiredArgsConstructor`, `@Transactional(readOnly = true)`가 선언되어 있다.

### 5. DepartmentController.java


```java
@RestController
@RequestMapping("/api/departments")
@RequiredArgsConstructor
public class DepartmentController {

    private final DepartmentService departmentService;
    private final StudentService studentService;

    @GetMapping
    public ResponseEntity<List<DepartmentDTO.SimpleResponse>> getAllDepartments() {
        List<DepartmentDTO.SimpleResponse> departments = departmentService.getAllDepartments();
        return ResponseEntity.ok(departments);
    }

    @GetMapping("/{id}")
    public ResponseEntity<DepartmentDTO.Response> getDepartmentById(@PathVariable Long id) {
        DepartmentDTO.Response department = departmentService.getDepartmentById(id);
        return ResponseEntity.ok(department);
    }

    @GetMapping("/code/{code}")
    public ResponseEntity<DepartmentDTO.Response> getDepartmentByCode(@PathVariable String code) {
        DepartmentDTO.Response department = departmentService.getDepartmentByCode(code);
        return ResponseEntity.ok(department);
    }

    @GetMapping("/{id}/students")
    public ResponseEntity<List<StudentDTO.Response>> getStudentsByDepartmentId(@PathVariable Long id) {
        List<StudentDTO.Response> students = studentService.getStudentsByDepartmentId(id);
        return ResponseEntity.ok(students);
    }

    @PostMapping
    public ResponseEntity<DepartmentDTO.Response> createDepartment(@Valid @RequestBody
                                                                   DepartmentDTO.Request request) {
        DepartmentDTO.Response createdDepartment = departmentService.createDepartment(request);
        return new ResponseEntity<>(createdDepartment, HttpStatus.CREATED);
    }

    @PutMapping("/{id}")
    public ResponseEntity<DepartmentDTO.Response> updateDepartment(
            @PathVariable Long id,
            @Valid @RequestBody DepartmentDTO.Request request) {
        DepartmentDTO.Response updatedDepartment = departmentService.updateDepartment(id, request);
        return ResponseEntity.ok(updatedDepartment);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteDepartment(@PathVariable Long id) {
        departmentService.deleteDepartment(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 6. DepartmentRepositoryTest.java

클래스 설정: `@DataJpaTest`, `@ActiveProfiles("test")`. `DepartmentRepository`와 `TestEntityManager`를 주입받는다.

실제 테스트에서는 CS, EE, MATH 학과를 생성하고 학생을 각각 2명, 1명, 0명 배치하여 집계 결과를 검증한다. 아래는 해당 메서드의 조회 및 검증 부분이다.


```java
entityManager.flush();
entityManager.clear();

// when
List<DepartmentSummary> summaries = departmentRepository.findAllSummaries();

// then
assertThat(summaries).hasSize(3);
assertThat(summaries)
        .extracting(DepartmentSummary::getId)
        .containsExactly(cs.getId(), ee.getId(), math.getId());

assertThat(summaries)
        .extracting(DepartmentSummary::getCode, DepartmentSummary::getName, DepartmentSummary::getStudentCount)
        .containsExactly(
                org.assertj.core.groups.Tuple.tuple("CS", "컴퓨터공학과", 2L),
                org.assertj.core.groups.Tuple.tuple("EE", "전자공학과", 1L),
                org.assertj.core.groups.Tuple.tuple("MATH", "수학과", 0L)
        );
```

기대 결과: CS 2명, EE 1명, MATH 0명. `LEFT JOIN`으로 학생 없는 학과도 유지되는지 검증한다. 원본에는 학과 코드 조회, 빈 Optional, 지연 로딩 비교, 상세 Fetch Join 및 존재 여부 테스트도 있다.

### 7. DepartmentServiceTest.java

클래스 설정: `@SpringBootTest`, `@ActiveProfiles("test")`, `@Transactional`. `@BeforeEach`에서 학과 CS와 EE를 만들고 CS에 Alice, Bob 학생을 저장한다. 기존 데이터 삭제는 FK 의존 순서(student_details → students → departments)로 처리한다. 테스트 설정은 H2이며 `DataInitRunner` 자체는 `prod` 프로파일에서만 활성화된다.

목록 조회 테스트:


```java
void getAllDepartments() {
    List<DepartmentDTO.SimpleResponse> result = departmentService.getAllDepartments();

    assertThat(result).hasSize(2);
    assertThat(result)
            .extracting(DepartmentDTO.SimpleResponse::getCode,
                    DepartmentDTO.SimpleResponse::getStudentCount)
            .containsExactly(
                    tuple("CS", 2L),
                    tuple("EE", 0L)); // 학생 없는 학과도 0 으로 조회
}
```

학생이 있는 학과의 삭제를 막는 테스트:


```java
void deleteDepartment_hasStudents() {
    assertThatThrownBy(() -> departmentService.deleteDepartment(cs.getId()))
            .isInstanceOf(BusinessException.class)
            .hasMessage("Cannot delete department with id: " + cs.getId() + ". It has 2 students")
            .extracting("httpStatus").isEqualTo(HttpStatus.CONFLICT);

    assertThat(departmentRepository.existsById(cs.getId())).isTrue();
}
```

기대 결과: CS의 학생 수는 2명, EE는 0명이다. 삭제 제한 테스트는 `BusinessException`과 HTTP 409에 해당하는 상태, 그리고 해당 학과가 DB에 남아 있는지를 확인한다.

### 8. DepartmentControllerTest.java

Spring Boot 4 실제 코드에서 사용하는 import 및 설정:


```java
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;

@WebMvcTest(DepartmentController.class)
class DepartmentControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    DepartmentService departmentService;

    @MockitoBean
    StudentService studentService;

    // 이하 테스트 메서드 생략
}
```


```java
void getAllDepartments() throws Exception {
    // Given
    given(departmentService.getAllDepartments()).willReturn(List.of(
            DepartmentDTO.SimpleResponse.builder().id(1L).name("Computer Science").code("CS").studentCount(2L).build(),
            DepartmentDTO.SimpleResponse.builder().id(2L).name("Electrical Engineering").code("EE").studentCount(0L).build()));

    // When & Then
    mockMvc.perform(get("/api/departments"))
            .andDo(print())                               // 요청/응답 내용을 콘솔에 출력 ( 디버깅용 )
            .andExpect(status().isOk()) //status code 200 check
            .andExpect(content().contentType(MediaType.APPLICATION_JSON)) //content type이 json인지 체크
            .andExpect(jsonPath("$", hasSize(2)))         // $ 는 JSON 최상위 ( 여기서는 배열 )
            .andExpect(jsonPath("$[0].code").value("CS"))
            .andExpect(jsonPath("$[0].name").value("Computer Science"))
            .andExpect(jsonPath("$[0].studentCount").value(2))
            .andExpect(jsonPath("$[1].code").value("EE"))
            .andExpect(jsonPath("$[1].name").value("Electrical Engineering"))
            .andExpect(jsonPath("$[1].studentCount").value(0));
}
```

`given(...).willReturn(...)`은 Mock Service가 반환할 데이터를 설정하고, `perform(get(...))`은 HTTP 요청을 흉내 낸다. `andExpect()`는 상태 코드, Content-Type, JSON 배열 크기와 값을 검증한다. `andDo(print())`는 디버깅을 위해 요청·응답을 콘솔에 출력한다.

원본 테스트에는 빈 목록, ID/코드 조회, 학과별 학생 조회, 등록·수정·삭제, 입력값 오류(400), 미존재(404), 중복 및 삭제 제한(409)도 포함되어 있다.

### 9. 복습 시 실행할 명령

프로젝트 루트에서 Maven Wrapper로 실행한다 (Windows PowerShell).

```powershell
.\mvnw.cmd "-Dtest=DepartmentRepositoryTest,DepartmentServiceTest,DepartmentControllerTest" test
```

전체 테스트: `./mvnw test` (Git Bash). 실제 애플리케이션 실행은 DB 및 프로파일 설정을 확인한 후 진행한다. 테스트 결과는 이번에 실행해 확인하지 않았다.

## 어려웠던 점 & 해결 과정

아래는 소스 주석 및 테스트에서 확인되는 학습 포인트이다. 실제로 내가 경험한 오류로 단정하지 않는다.

- 문제: 학과별 학생 수 조회 시 불필요한 연관 엔티티 로딩 / 시도: `findAll()` 후 `students.size()`와 비교 / 해결: `findAllSummaries()`에서 `LEFT JOIN`, `COUNT`, `GROUP BY`로 집계 / 교훈: 조회 목적에 맞는 Projection을 사용한다.
- 문제: 학생이 없는 학과가 목록에서 빠질 가능성 / 시도: MATH 학과에 학생을 저장하지 않고 조회 / 해결: `LEFT JOIN`으로 조회하고 학생 수 0을 검증 / 교훈: JOIN 종류에 따라 결과가 달라진다.
- 문제: 어떤 쪽이 연관관계를 관리하는지 혼동 / 시도: `Student.department`와 `Department.students` 비교 / 해결: 외래키가 있는 Student에 학과를 설정 / 교훈: `mappedBy`에는 DB 컬럼명이 아닌 Java 필드명을 작성한다.
- 문제: 테스트 범위 혼동 / 시도: 세 테스트 클래스의 어노테이션 및 주입 객체 비교 / 해결: JPA 슬라이스, 전체 컨텍스트, MVC 슬라이스 구분 / 교훈: Controller 테스트에서 실제 DB까지 로딩할 필요는 없다.

## 내일 계획 & 아직 모르는 것

- [ ] Student와 Department 연관관계 코드 직접 타이핑
- [ ] `LEFT JOIN`과 `LEFT JOIN FETCH`의 차이 및 SQL 로그 확인
- [ ] `COUNT`, `GROUP BY`, JPQL 별칭과 Projection Getter 연결 복습
- [ ] `DepartmentSummary` → DTO → JSON 응답 흐름 직접 작성
- [ ] RepositoryTest, ServiceTest, ControllerTest 실행 및 실패 원인 분석
- [ ] `flush()`와 `clear()`, 트랜잭션 롤백, MockMvc와 MockitoBean 복습

아직 흐릿한 것: N+1 문제와 배치 로딩의 관계, 영속성 컨텍스트와 DB의 차이, Projection과 DTO의 구분, 테스트 슬라이스와 통합 테스트의 차이.

**핵심 정리:** Student가 학과 외래키를 관리하고, DepartmentSummary는 학과 정보와 학생 수를 한 번의 집계 쿼리로 가져온다. Service가 결과를 DTO로 변환하고 Controller가 HTTP 응답을 반환하며, 각 계층에 적합한 테스트로 동작을 검증한다.
