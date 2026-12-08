# [Backend Day 16] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.08 (화) | 과목: 백엔드 — Spring Boot / Spring Data JPA, ECMAScript

## 오늘 학습한 주제- 
Spring Data JPA / 1:N 연관관계 페이징 및 Batch Fetching  
ECMAScript / ES6 변수 선언과 함수·객체 문법

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Student와 Department의 1:N 연관관계

연관관계는 쉽게 말하면 서로 다른 엔티티가 어떻게 연결되는지를 표현하는 것이다. 하나의 학과(Department)에 여러 학생(Student)이 소속될 수 있고, 이 프로젝트에서 학생은 하나의 학과를 참조한다(학과 필드 자체는 필수로 지정되어 있지 않다).

```text
Department (1) ─────── (N) Student (1) ─────── (0..1) StudentDetail
student_departments         students                student_details
department_id (PK)          student_id (PK)         student_detail_id (PK)
                            department_id (FK)      student_id (FK, UNIQUE)
```

| 어노테이션 | 의미 |
|---|---|
| `@OneToMany` | 학과에서 여러 학생을 참조 |
| `@ManyToOne` | 여러 학생이 같은 학과를 참조 |
| `@JoinColumn` | FK에 대응하는 DB 컬럼 지정 |
| `mappedBy` | 연관관계를 관리하는 상대 엔티티의 필드 이름 |
| `FetchType.LAZY` | 연관 데이터가 필요할 때 조회하도록 요청 |

실제 FK를 가진 `Student.department`가 학과-학생 연관관계의 주인이다. `Department.students`는 `mappedBy = "department"`를 통해 반대 방향으로 학생 목록을 참조한다.

페이징을 할 때는 **학과 2개를 가져오는 것과 학생 2명을 가져오는 것이 완전히 다른 요청**이라는 점이 중요하다.

### 2. Spring Data Core와 Spring Data JPA는 왜 나누어져 있을까?

Spring Data Core는 쉽게 말하면 여러 데이터 저장 기술에서 공통으로 사용할 기능과 인터페이스를 제공하는 기반이다. 수업에서 부르는 Spring Data Core는 일반적으로 `spring-data-commons`(Spring Data Commons) 모듈을 뜻한다. API 문서에는 Spring Data Core라는 명칭이 표시되기도 한다.

Spring Data JPA는 쉽게 말하면 공통 기능을 JPA 기반 데이터 접근에 적용할 수 있도록 도와주는 모듈이다.

| 구분 | Spring Data Commons (Core) | Spring Data JPA |
|---|---|---|
| 역할 | 데이터 접근의 공통 규약·추상화 제공 | JPA 기반 Repository 구현 및 연동 |
| 대표 기능 | `Repository`, `Pageable`, `PageRequest`, `Page`, `Sort` | `JpaRepository`, JPA용 `@Query`, JPQL 연동 |
| 저장 기술 | 특정 저장 기술에 종속되지 않는 공통 API | JPA에 특화 |
| 활용 예 | JPA, MongoDB 등 여러 모듈의 공통 기반 | 관계형 DB의 JPA 엔티티 조회 |

```text
                  Spring Data Commons
             (Repository, Pageable, Page, Sort)
                      ↑              ↑
               Spring Data JPA   Spring Data MongoDB
                      ↓
                     JPA (표준)
                      ↓
                  Hibernate (구현체)
                      ↓
                   MariaDB
```

두 모듈을 나누는 이유는 동일한 페이징·정렬 규약을 저장 기술마다 다시 만들 필요가 없도록 하고, 각 저장 기술에 특화된 구현을 별도로 관리하기 위해서다. 단, 모든 저장 기술이 모든 공통 기능을 동일하게 지원하는 것은 아니다.

- Spring Data Commons: 어떤 페이지를 요청하고 어떤 형태로 결과를 받는지 정의한다.
- Spring Data JPA: 해당 요청을 JPA 조회에 연결한다.
- Hibernate: JPA 조회를 DB에 맞는 SQL로 변환·실행하는 ORM 구현체다.

### 3. Pageable, PageRequest, Page<T>, Sort

페이징(Pagination)은 쉽게 말하면 전체 데이터를 한 번에 가져오지 않고 필요한 범위만 나누어 조회하는 방법이다. 전체 데이터가 많을 때 응답 크기와 애플리케이션 메모리 사용량을 줄일 수 있다.

| 타입 | 종류 | 역할 |
|---|---|---|
| `Pageable` | 인터페이스 | 페이지 번호, 크기, 정렬 조건을 표현 |
| `PageRequest` | 클래스 | `Pageable`을 구현한 대표적인 페이지 요청 객체 |
| `Page<T>` | 인터페이스 | 조회된 데이터와 전체 개수, 전체 페이지 수 등 반환 |
| `Sort` | 클래스 | 정렬 기준 필드와 방향 지정 |

```java
Pageable pageable = PageRequest.of(0, 2, Sort.by("id"));
```

- `0`: 첫 페이지 (Spring Data는 기본적으로 0부터 시작)
- `2`: 한 페이지에 조회할 최대 엔티티 수
- `Sort.by("id")`: 엔티티의 `id` 필드 기준 오름차순
- `PageRequest.of(...)`: 위 조건을 담은 `PageRequest` 생성

```java
Sort sort = Sort.by(Sort.Direction.DESC, "name")
        .and(Sort.by("id"));
Pageable pageable = PageRequest.of(0, 10, sort);
```

이 코드는 이름 내림차순으로 정렬하고 이름이 같으면 id 오름차순으로 정렬한다. 정렬 필드는 DB 컬럼명이 아니라 엔티티 속성명(예: `id`)을 사용한다.

#### Page<T>가 가지고 있는 정보

테스트 데이터에 학과가 3개(CS, EE, ME) 있고 크기가 2라면 첫 페이지의 기대값은 다음과 같다.

| 메서드 | 의미 | 기대값 |
|---|---|---|
| `getContent()` | 현재 페이지 데이터 | CS, EE |
| `getNumber()` | 현재 페이지 번호 | 0 |
| `getSize()` | 요청한 페이지 크기 | 2 |
| `getNumberOfElements()` | 현재 페이지에 들어 있는 실제 개수 | 2 |
| `getTotalElements()` | 전체 학과 개수 | 3 |
| `getTotalPages()` | 전체 페이지 수 | 2 |
| `hasNext()` | 다음 페이지 존재 여부 | true |
| `isFirst()` / `isLast()` | 첫 페이지 / 마지막 페이지 여부 | true / false |

`Page<T>`의 `T`는 어떤 타입의 데이터가 들어 있는지를 의미한다. `Page<Department>`는 학과 엔티티 페이지, `Page<DepartmentDTO.SimpleResponse>`는 학과 응답 DTO 페이지다.

`Page.map(...)`은 현재 페이지의 데이터 타입을 변환하면서 페이지 번호, 전체 개수 등의 메타데이터를 유지한다. 전체 개수를 계산하는 COUNT 쿼리는 보통 별도로 실행되지만, Spring Data가 결과 크기 등으로 전체 개수를 알아낼 수 있는 경우 생략될 수도 있다.

### 4. DB 페이징에서 OFFSET과 LIMIT

- `OFFSET`: 앞에서 건너뛸 행의 수
- `LIMIT`: 건너뛴 이후 반환할 최대 행의 수

```text
offset = pageNumber × pageSize
limit  = pageSize
```

| 화면에서 보는 페이지 | Spring Data page | size | OFFSET | LIMIT |
|---|---:|---:|---:|---:|
| 1페이지 | 0 | 10 | 0 | 10 |
| 2페이지 | 1 | 10 | 10 | 10 |
| 3페이지 | 2 | 10 | 20 | 10 |

MariaDB SQL 예시 (첨부 엔티티의 실제 테이블명 사용):

```sql
SELECT department_id, name, code
FROM student_departments
ORDER BY department_id
LIMIT 10, 10;
-- 앞의 10개를 건너뛰고 다음 최대 10개를 조회
-- LIMIT 10 OFFSET 10 과 동일
```

`PageRequest.of(1, 10, Sort.by("id"))`에 대응하는 범위다. `ORDER BY` 없이 조회하면 어떤 행이 어느 페이지에 들어갈지 보장할 수 없다. 또한 OFFSET이 매우 커지면 DB가 앞의 많은 행을 건너뛰는 비용이 커질 수 있다.

### 5. @OneToMany + FETCH JOIN + 페이징 문제

#### 5-1. FETCH JOIN이란?

FETCH JOIN은 쉽게 말하면 엔티티를 조회할 때 연결된 연관 엔티티도 함께 로딩하도록 하는 JPQL 기능이다. 지연로딩에 의한 추가 조회(N+1 문제)를 줄이는 데 도움이 되지만, 1:N 컬렉션과 페이징을 함께 사용하면 문제가 생길 수 있다.

첨부 프로젝트의 테스트 데이터:

| 학과 | 학생 수 |
|---|---:|
| CS | 3 |
| EE | 2 |
| ME | 0 |

학과만 조회하면 DB 결과는 3행이지만, 학생 컬렉션을 LEFT JOIN하면 다음과 같이 6행이 된다.

| 학과 코드 | 학생 (설명용) |
|---|---|
| CS | CS 학생 1 |
| CS | CS 학생 2 |
| CS | CS 학생 3 |
| EE | EE 학생 1 |
| EE | EE 학생 2 |
| ME | NULL |

학과 엔티티 3개와 SQL 결과 6행은 다른 개념이다. 학과 2개를 조회하고 싶은데 SQL이 처음 2행만 가져오면 CS 학생 2명에 해당하는 행만 조회되므로 학과는 CS 하나뿐이고 컬렉션까지 잘릴 수 있다.

#### 5-2. (A) 컬렉션 FETCH JOIN + 페이징

```java
@Query(value = "SELECT d FROM Department d LEFT JOIN FETCH d.students",
        countQuery = "SELECT COUNT(d) FROM Department d")
Page<Department> findAllWithStudentsPaged(Pageable pageable);
```

수업에서 확인 대상으로 제시된 Hibernate 경고:

```text
WARN HHH90003004: firstResult/maxResults specified with collection fetch;
applying in memory
```

`firstResult`는 조회 시작 위치(offset), `maxResults`는 최대 조회 개수(limit)를 의미한다.

수업의 경고 발생 상황에서는 Hibernate가 컬렉션을 중간에 잘라 불완전하게 로딩하는 것을 피하기 위해 조회 SQL에 limit/offset을 적용하지 않고 전체 일치 결과를 읽은 뒤 메모리에서 학과 단위로 페이징한다.

- 기대 결과: CS, EE 두 학과와 각각의 학생 목록
- 문제: 요청하지 않은 학과와 학생 데이터까지 DB에서 읽을 수 있다.
- 영향: DB와 서버 간 데이터 전송량, 서버 메모리 사용량, 처리 시간이 늘어날 수 있다.
- 경고는 예외가 아니어서 응답이 정상처럼 보일 수 있다.

이는 수업의 해당 SQL/경고 상황에 대한 설명이며 Hibernate 버전과 DB 지원에 따라 최적화 방식은 달라질 수 있다.

#### 5-3. (B) FETCH만 제거한 일반 JOIN + 페이징

```java
@Query(value = "SELECT d FROM Department d LEFT JOIN d.students",
        countQuery = "SELECT COUNT(d) FROM Department d")
Page<Department> findAllJoinPaged(Pageable pageable);
```

SQL의 limit은 적용되지만 학과가 아니라 JOIN으로 증가한 행을 기준으로 잘라 버린다.

```text
JOIN 결과: CS, CS, CS, EE, EE, ME
LIMIT 2 : CS, CS
서로 다른 학과: CS (1개)
```

첨부 테스트의 기대값은 서로 다른 학과가 1개라는 것이다. countQuery 자체는 전체 학과를 세도록 작성되어 있지만, COUNT 생략 최적화가 개입하면 실제 Page 메타데이터 역시 예상과 달라질 수 있으므로 테스트 결과를 확인해야 한다. 단순히 `FETCH` 키워드를 지우는 것만으로는 해결되지 않는다.

#### 5-4. (C) 학과만 페이징 + students Batch Fetching

Batch Fetching은 쉽게 말하면 아직 조회되지 않은 여러 연관 데이터의 조회를 묶어서 처리하는 방법이다.

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=100
```

이 설정은 Hibernate가 연관 엔티티/컬렉션의 조회 키를 최대 100개 단위로 묶어 조회하도록 한다. 학생 100명만 가져온다는 뜻이 아니라, 예를 들어 최대 100개 학과 ID에 대응하는 학생 컬렉션을 한 배치로 가져올 수 있다는 의미다.

동작 과정:

1. 학과만 먼저 DB에서 페이징한다.
2. `Page<Department>` 안에는 이번 페이지의 학과만 들어 있다.
3. 이 시점에 `students` 컬렉션은 아직 초기화되지 않았다.
4. DTO 변환 과정에서 첫 학과의 `students.size()`를 호출하면 Hibernate가 같은 영속성 컨텍스트의 조회 대상 컬렉션 키들을 묶어 `IN` 쿼리를 실행한다.
5. 페이지의 다른 학과 학생들도 함께 로딩될 수 있으므로 학과마다 SELECT가 반복되는 문제를 줄인다.

#### 예상 SQL 실행 흐름 (수업 메모 기반)

수업 메모의 `departments`는 첨부 프로젝트의 실제 `@Table` 이름인 `student_departments`로 표기했다. 아래는 SQL 구조를 이해하기 위한 축약 예시이며 실제 로그의 컬럼·별칭·바인딩 개수는 다를 수 있다.

```sql
-- ① DB에서 학과만 페이징 (MariaDB)
SELECT ...
FROM student_departments d1_0
ORDER BY d1_0.department_id
LIMIT ?, ?;

-- ② 전체 학과 수 (필요할 때)
SELECT COUNT(d1_0.department_id)
FROM student_departments d1_0;

-- ③ 이번 페이지 학과 두 개의 학생을 묶어서 조회
SELECT ...
FROM students s1_0
WHERE s1_0.department_id IN (?, ?);

-- ④ 수업 메모의 남은 상세정보 조회 (학생마다 반복 가능)
SELECT ...
FROM student_details sd1_0
WHERE sd1_0.student_id = ?;
```

학과 2개, 학생 총 5명이고 COUNT가 실제 수행된다고 가정하면, 수업의 조회 패턴은 학과 1회 + COUNT 1회 + 학생 Batch 1회 + 상세정보 최대 5회로 설명할 수 있다. 항상 이 횟수로 실행된다는 뜻은 아니다.

#### 5-5. StudentDetail의 추가 조회는 왜 남아 있을까?

실제 `Student.studentDetail`은 아래와 같이 FK를 갖지 않는 역방향 `@OneToOne(mappedBy = "student")`이다.

Hibernate는 Student 쪽의 FK만 보고 상세정보가 있는지 또는 그 식별자가 무엇인지 알 수 없기 때문에, 실습 매핑에서는 LAZY를 지정했음에도 학생별 상세정보 확인 쿼리가 발생할 수 있다. 수업에서 확인한 이 패턴은 컬렉션 batch 설정만으로 해결되지 않는다.

이는 모든 역방향 `@OneToOne`에서 LAZY 또는 Batch Fetching이 절대로 불가능하다는 의미는 아니다. 매핑 방식, 바이트코드 향상(bytecode enhancement), Hibernate 설정에 따라 동작이 달라질 수 있다.

첨부 코드에서 학과 단건 상세 조회인 `findByIdWithStudents()`는 학생과 상세정보까지 LEFT JOIN FETCH하여 추가 조회를 줄이는 방식이다. 학과 목록 페이징과 달리 단건 조회에는 컬렉션을 페이징할 필요가 없다.

#### 5-6. 실제 학과 목록 API는 어떤 방식을 사용했을까?

`student_jwt_2-5` 프로젝트의 실제 목록 `/api/departments/paged`는 Batch Fetching이 아니라 **프로젝션 + 집계 쿼리**를 사용한다.

프로젝션(Projection)은 쉽게 말하면 엔티티 전체가 아니라 필요한 데이터만 골라 조회하는 방식이다. 학과 목록에서 학생 이름이나 상세정보가 필요하지 않고 학생 수만 필요하다면 `COUNT(s)`로 숫자만 조회하는 것이 효율적이다.

`LEFT JOIN` + `GROUP BY d.id, d.name, d.code`로 결과가 학과별 한 행이 되므로 DB 페이징이 가능하다. `LEFT JOIN`과 `COUNT(s)`를 사용하면 학생이 없는 학과도 학생 수 0으로 조회된다.

| 방식 | SQL 페이징 | 학과 페이지 정확성 | 사용 목적 |
|---|---|---|---|
| A. 컬렉션 FETCH JOIN | 수업 경고 상황에서 미적용 | 정상 결과, 메모리 페이징 | 문제 비교 |
| B. 일반 JOIN | 적용 | 학과 개수 불일치 가능 | 문제 비교 |
| C. 학과만 조회 + Batch | 적용 | 학과 기준 정확 | 학생 목록까지 필요할 때 |
| 프로젝션 + GROUP BY | 적용 | 학과 기준 정확 | 학생 수만 필요한 실제 목록 API |

학생 자체가 페이지 기준일 때는 별도로 접근할 수 있다. `StudentRepository.findByDepartmentId(..., Pageable)`은 학생을 기준으로 `studentDetail`, `department`와 같은 to-one 관계를 FETCH JOIN한다. 이러한 조인은 정상적인 매핑에서 학생별 행을 늘리지 않으므로 컬렉션 FETCH JOIN 페이징과 다른 경우다.

### 6. ECMAScript (ES6)

ECMAScript는 쉽게 말하면 JavaScript가 따라야 할 언어 표준이다. ES6(ECMAScript 2015)는 `let`, `const`, 화살표 함수, 구조분해할당, 배열 spread 등 새로운 문법을 도입했다. 객체 spread는 이후 ES2018에 표준화되었다.

※ 두 ZIP에는 별도의 JavaScript 실습 파일이 없고 `static/index.html`도 단순 HTML이다. 이 절의 코드는 수업 키워드를 바탕으로 만든 복습용 예제다.

#### 6-1. var와 let의 차이

변수의 스코프(Scope)는 쉽게 말하면 선언한 변수에 접근할 수 있는 범위다.

| 비교 | var | let |
|---|---|---|
| 스코프 | 함수 스코프 | 블록 스코프 |
| 같은 스코프에서 재선언 | 일반적인 var끼리 가능 | 불가능 |
| 값 재할당 | 가능 | 가능 |
| 선언문 실행 전 접근 | 일반적인 var 선언은 `undefined` | TDZ로 `ReferenceError` |

```javascript
function scopeExample() {
    if (true) {
        var department = "CS";
        let student = "Alice";
    }

    console.log(department); // CS
    // console.log(student); // ReferenceError
}

scopeExample();
```

`var`는 함수 내부의 if 블록 밖에서도 접근할 수 있지만, `let`은 해당 블록 밖에서 접근할 수 없다.

```javascript
console.log(a); // undefined
var a = 10;

// 별도 예제로 실행
// console.log(b); // ReferenceError
let b = 20;
```

`let`도 호이스팅의 대상이지만 선언이 초기화되기 전에는 TDZ(Temporal Dead Zone) 때문에 접근할 수 없다. 값을 변경하지 않는 변수는 `const`, 재할당이 필요한 변수는 `let`을 우선 사용한다. `const`는 객체 내부 속성의 변경까지 막는 것은 아니다.

#### 6-2. Arrow Function과 this

화살표 함수는 쉽게 말하면 함수를 간단히 작성하는 문법이며, 일반 함수와 달리 자기 자신의 `this` 바인딩이 없다. 바깥 렉시컬 스코프의 `this`를 사용한다.

```javascript
const add = (a, b) => a + b;
console.log(add(2, 3)); // 5
```

일반 함수의 `this`는 일반적으로 호출 방식에 따라 결정된다. 객체의 메서드 안에서 콜백을 사용할 때 화살표 함수가 어떻게 다른지 확인할 수 있다.

```javascript
const department = {
    name: "CS",

    showStudents() {
        const students = ["Alice", "Bob"];

        students.forEach((student) => {
            console.log(this.name + ": " + student);
        });
    }
};

department.showStudents();
```

예상 출력:

```text
CS: Alice
CS: Bob
```

`showStudents()`는 `department`의 메서드로 호출되어 `this`가 department이고, 내부의 화살표 콜백도 그 `this`를 사용한다. 화살표 함수를 객체 메서드 자체에 사용한다고 해서 `this`가 자동으로 해당 객체를 가리키는 것은 아니다.

#### 6-3. 구조분해할당 (Destructuring Assignment)

구조분해할당은 쉽게 말하면 객체 또는 배열 안의 필요한 값을 변수로 꺼내는 문법이다.

```javascript
const department = { id: 1, name: "Computer Science", code: "CS" };

// 기존 방식: const name = department.name;
const { name, code } = department;
console.log(name, code); // Computer Science CS

const students = ["Alice", "Bob"];
const [first, second] = students;
console.log(first, second); // Alice Bob
```

객체는 속성 이름으로, 배열은 순서로 값을 꺼낸다. API에서 받은 페이징 응답에도 활용할 수 있다.

```javascript
const page = {
    content: [{ id: 1, code: "CS" }, { id: 2, code: "EE" }],
    number: 0,
    totalPages: 2
};

const { content, number: currentPage, totalPages } = page;
console.log(currentPage, totalPages); // 0 2
```

위 객체는 구조분해 연습용 응답 예시이며 실제 Page JSON 직렬화 구조는 프로젝트 설정에 따라 달라질 수 있다.

#### 6-4. 펼침 연산자 (Spread Operator)

펼침 연산자 `...`는 쉽게 말하면 배열의 요소 또는 객체의 속성을 펼쳐서 다른 배열·객체 등에 넣는 문법이다.

```javascript
const students = ["Alice", "Bob"];
const newStudents = [...students, "Charlie"];

console.log(students);    // ["Alice", "Bob"]
console.log(newStudents); // ["Alice", "Bob", "Charlie"]

const department = { id: 1, name: "CS" };
const updated = { ...department, name: "Computer Science" };

console.log(updated); // { id: 1, name: "Computer Science" }
```

원본 배열이나 객체 자체를 수정하지 않고 새 배열이나 객체를 만들 수 있어 React 상태를 갱신할 때도 유용하다. 단, spread는 얕은 복사(shallow copy)이므로 중첩된 객체는 기존 참조를 공유할 수 있다.

`...`가 구조분해의 왼쪽에 나타나 나머지 값을 모으면 Rest 문법이다.

```javascript
const [first, ...rest] = ["Alice", "Bob", "Charlie"];
console.log(rest); // ["Bob", "Charlie"]
```

### 핵심 요약

- Spring Data Commons는 공통 페이징 규약, Spring Data JPA는 JPA 기반 데이터 접근을 담당한다.
- `Pageable`은 요청, `PageRequest`는 요청 객체의 구현, `Page<T>`는 결과, `Sort`는 정렬이다.
- OFFSET은 건너뛸 행의 수, LIMIT은 최대 반환 행의 수다.
- 컬렉션 FETCH JOIN의 페이징 문제는 부모 엔티티 수와 JOIN 결과 행 수가 다르기 때문에 발생한다.
- 부모인 학과만 먼저 페이징하고 학생을 Batch Fetching하면 학과 단위 페이지를 유지하면서 컬렉션 N+1을 완화할 수 있다.
- 학생 수만 필요한 학과 목록은 프로젝션 + GROUP BY가 더 적합하다.
- `let`은 블록 스코프, 화살표 함수는 외부 this 사용, 구조분해는 값 추출, spread는 값 펼치기다.

## 오늘 직접 작성한 코드

※ 이 절은 첨부 강의 코드에서 확인한 복습 대상이다. 본인이 직접 타이핑했는지 확인되지 않아 실제 작성 완료로 기록하지 않는다. 패키지 및 import 일부는 생략했다. 기준 경로: `student_jwt_2-5/src/main/java/com/inspirecamp7/myspringbootproject4/` (ZIP 루트 전체 이름: `SpringBoot4_Project-student_jwt_2-5`).

### 1. Entity — Department.java / Student.java

```java
// Department.java (필드 발췌)
@OneToMany(
        mappedBy = "department",
        fetch = FetchType.LAZY
)
@Builder.Default
private List<Student> students = new ArrayList<>();

// Student.java (필드 발췌)
@OneToOne(fetch = FetchType.LAZY,
        mappedBy = "student",
        cascade = CascadeType.ALL)
private StudentDetail studentDetail;

@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name="department_id")
private Department department;
```

### 2. Repository — DepartmentRepository.java

```java
// 학과만 페이징하는 Batch 비교용 쿼리
@Query(value = "SELECT d FROM Department d",
        countQuery = "SELECT COUNT(d) FROM Department d")
Page<Department> findAllPaged(Pageable pageable);

// 실제 화면의 학과 목록에 사용되는 프로젝션
@Query(value = "SELECT d.id AS id, d.name AS name, d.code AS code, COUNT(s) AS studentCount "
        + "FROM Department d LEFT JOIN d.students s "
        + "GROUP BY d.id, d.name, d.code",
        countQuery = "SELECT COUNT(d) FROM Department d")
Page<DepartmentSummary> findAllSummaries(Pageable pageable);
```

### 3. Service — DepartmentService.java

```java
// 클래스에 @Transactional(readOnly = true) 적용

public Page<DepartmentDTO.Response> getAllDepartmentsBatchPaged(Pageable pageable) {
    return departmentRepository.findAllPaged(pageable)
            .map(DepartmentDTO.Response::fromEntity);
}

public Page<DepartmentDTO.SimpleResponse> getAllDepartments(Pageable pageable) {
    return departmentRepository.findAllSummaries(pageable)
            .map(DepartmentDTO.SimpleResponse::fromSummary);
}
```

Repository에서 조회한 결과를 `Page.map()`으로 DTO로 변환한다. Batch 방식은 트랜잭션 안에서 컬렉션을 초기화할 수 있고, 프로젝션 방식은 학생 엔티티를 로딩하지 않는다.

### 4. DTO — DepartmentDTO.java

```java
public static Response fromEntity(Department department) {
    return Response.builder()
            .id(department.getId())
            .name(department.getName())
            .code(department.getCode())
            .studentCount((long) department.getStudents().size())
            .students(department.getStudents().stream()
                    .map(StudentDTO.SimpleResponse::fromEntity)
                    .toList())
            .build();
}
```

핵심은 `department.getStudents().size()`이다. 미초기화 상태의 컬렉션에 접근하면 지연로딩이 발생하고, Batch Fetching 설정이 유효하면 다른 조회 대상 학과의 컬렉션도 함께 로딩될 수 있다.

### 5. Controller — DepartmentController.java

```java
// 클래스에 @RequestMapping("/api/departments") 적용

@GetMapping("/demo/batch-paged")
public ResponseEntity<Page<DepartmentDTO.Response>> getDepartmentsBatchPaged(
        @PageableDefault(size = 2, sort = "id", direction = Sort.Direction.ASC)
        Pageable pageable) {
    return ResponseEntity.ok(departmentService.getAllDepartmentsBatchPaged(pageable));
}

@GetMapping("/paged")
public ResponseEntity<Page<DepartmentDTO.SimpleResponse>> getAllDepartmentsPaged(
        @PageableDefault(size = 10, sort = "id", direction = Sort.Direction.ASC)
        Pageable pageable) {
    Page<DepartmentDTO.SimpleResponse> departments =
            departmentService.getAllDepartments(pageable);
    return ResponseEntity.ok(departments);
}
```

`@PageableDefault`는 HTTP 요청에 페이지 조건이 없을 때 사용할 기본값을 지정한다. `page=0&size=2&sort=id,asc`를 보내면 Spring Data Web이 해당 파라미터를 Pageable로 변환한다.

### 6. Batch Fetching 설정 — application-prod.properties

```properties
# 지연로딩 시 연관 데이터 조회를 최대 100개 키 단위로 묶음
spring.jpa.properties.hibernate.default_batch_fetch_size=100
```

**첨부 파일 점검 사항:** 실제 `src/main/resources/application-prod.properties`에는 해당 설정 앞에 세미콜론(`;`)이 붙어 있다. Java properties의 표준 주석 문자는 `#` 또는 `!`이며 `;`는 주석 문자가 아니다. 따라서 올바른 설정 키로 인식되도록 세미콜론을 제거해야 한다. `src/test/resources/application-test.properties`에는 이미 정상 형태로 설정되어 있다.

### 7. Repository 테스트 — DepartmentRepositoryTest.java

실제 테스트의 핵심 부분 발췌:

```java
Page<Department> page =
        departmentRepository.findAllPaged(PageRequest.of(0, 2, Sort.by("id")));

assertThat(page.getContent())
        .extracting(Department::getCode)
        .containsExactly("CS", "EE");
assertThat(page.getTotalElements()).isEqualTo(3);

Department csResult = page.getContent().get(0);
Department eeResult = page.getContent().get(1);

assertThat(Hibernate.isInitialized(csResult.getStudents())).isFalse();
assertThat(Hibernate.isInitialized(eeResult.getStudents())).isFalse();

assertThat(csResult.getStudents()).hasSize(3);
assertThat(Hibernate.isInitialized(eeResult.getStudents())).isTrue();
assertThat(eeResult.getStudents()).hasSize(2);
```

이 테스트가 의도하는 검증은 CS 학생을 처음 조회할 때 EE 학생까지 함께 초기화되는지 확인하는 것이다. SQL 횟수를 직접 assert하는 테스트는 아니므로 실제 IN 쿼리 횟수는 로그로 별도 확인한다.

### 8. 복습 실행 방법 및 확인 위치

Windows PowerShell에서 `student_jwt_2-5` 프로젝트 루트로 이동해 실행:

```powershell
.\mvnw.cmd "-Dtest=DepartmentRepositoryTest" test
```

Repository 테스트는 H2 및 test 프로파일을 사용한다. 테스트 fixture의 기대값은 CS 3명, EE 2명, ME 0명이다. MariaDB의 SQL 문법은 H2 테스트 로그와 다를 수 있다.

실제 HTTP API를 비교할 경우에는 MariaDB 개발용 DB 연결과 Batch 설정을 먼저 확인한다. 특히 첨부 prod 설정의 `spring.jpa.hibernate.ddl-auto=create`는 실행 시 기존 테이블을 재생성할 수 있으므로 보존해야 하는 DB에는 그대로 실행하지 않는다. 별도 실습 DB를 준비한 후 실행한다.

```powershell
.\mvnw.cmd spring-boot:run
```

기본 포트 8080 기준:

| 확인 API | 콘솔에서 확인할 내용 |
|---|---|
| `GET /api/departments/demo/fetch-join-paged?page=0&size=2` | 경고 및 limit 적용 여부 |
| `GET /api/departments/demo/plain-join-paged?page=0&size=2` | SQL limit과 반환 학과 개수 |
| `GET /api/departments/demo/batch-paged?page=0&size=2` | 학과 limit, 학생 IN 쿼리, 상세정보 추가 조회 |
| `GET /api/departments/paged?page=0&size=2` | GROUP BY와 COUNT, 학생 엔티티 미조회 |
| `GET /api/departments/{id}/students/paged?page=0&size=2` | 특정 학과의 학생 기준 페이징 (실제 id 사용) |

예: 브라우저 주소창에서 `http://localhost:8080/api/departments/demo/batch-paged?page=0&size=2&sort=id,asc`를 호출하고 IDE 콘솔의 Hibernate SQL을 확인한다. 필요 시 `spring.jpa.show-sql=true`를 확인한다.

ECMAScript 코드는 브라우저 개발자 도구(F12 → Console)에서 각 예제를 따로 타이핑하여 출력값을 확인한다.

## 어려웠던 점 & 해결 과정

- 문제: 컬렉션 FETCH JOIN을 사용하면 N+1 문제가 줄어들 것 같지만 페이징 경고가 발생할 수 있다.
  - 시도: FETCH JOIN 쿼리와 일반 JOIN 쿼리, 학과만 조회하는 쿼리를 비교했다(첨부 수업 코드 기준).
  - 해결: 학과 기준으로 DB 페이징을 하고 학생 목록은 Batch Fetching을 사용한다.
  - 교훈: SQL 결과 행과 엔티티의 수가 다를 수 있으므로 페이징 기준을 먼저 정해야 한다.
- 문제: Batch Fetching을 설정해도 StudentDetail 조회가 반복될 수 있다.
  - 해결 방향: 현재 역방향 OneToOne 매핑 특성을 확인하고, 목록에 필요하지 않은 정보는 프로젝션으로 조회하거나 필요한 단건 상세에서 적절한 FETCH JOIN을 사용한다.
  - 교훈: Batch Fetching은 모든 N+1을 무조건 제거하는 기능이 아니다.
- 문제: `var`와 `let`, 일반 함수와 화살표 함수의 차이가 단순 문법 차이처럼 보일 수 있다.
  - 해결 방향: 블록 밖의 접근과 메서드 내부 콜백의 this를 각각 예제로 비교한다.
  - 교훈: 변수의 유효 범위와 함수의 호출 방식까지 이해해야 문법을 정확히 사용할 수 있다.

## 내일 계획 & 아직 모르는 것

- [ ] `PageRequest.of()`의 페이지 번호와 size를 바꿔 offset 계산 확인하기
- [ ] A/B/C 비교용 API의 응답과 SQL 로그를 직접 비교하기
- [ ] prod Batch 설정의 세미콜론을 제거하고 `IN` 쿼리 확인하기
- [ ] 역방향 `@OneToOne`에서 상세정보 쿼리가 발생하는 조건과 추가 개선 방법 복습하기
- [ ] `Page<Department>`를 DTO 페이지로 변환하는 코드를 직접 작성하기
- [ ] var/let, arrow this, 구조분해, spread 예제를 직접 타이핑해 결과 예측하기

아직 흐릿한 것: Hibernate의 영속성 컨텍스트에서 배치 대상이 선정되는 과정, COUNT 쿼리 생략 조건, 역방향 OneToOne의 지연로딩 조건.

---

참고 자료:
- `TIL작성 양식.md` (프로젝트 소스)
- `SpringBoot4_Project-student_paging_2-4.zip` — 이전 관계 및 조회 구조
- `SpringBoot4_Project-student_jwt_2-5.zip` — 실제 페이징·비교용 API 및 테스트 구현
- 보조 참고: [Spring Data Commons – Defining Query Methods](https://docs.spring.io/spring-data/data-commons/reference/4.0/repositories/query-methods-details.html)
- 보조 참고: [Spring Data Core – PageRequest API](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/domain/PageRequest.html)
- 보조 참고: [Hibernate ORM User Guide](https://docs.hibernate.org/stable/orm/userguide/html_single/)
