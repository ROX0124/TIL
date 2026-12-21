# [Day 5 - 미니 프로젝트] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.21 (월) | 과목: 백엔드 미니프로젝트 — WorkHelper AI 챗봇

## 오늘 학습한 주제-
Spring AI / Tool Calling · JWT 기반 사용자 데이터 조회 및 코드 리뷰

## 오늘 배운 것 — 나만의 언어로 설명

- Tool Calling은 쉽게 말하면 AI가 질문에 답하기 위해 필요한 실제 데이터를 서버에 등록된 기능을 호출해서 가져오는 방식이다. 내 연차를 물어보면 AI가 연차를 만들어 내는 것이 아니라 `getMyLeaveBalance`를 통해 MariaDB의 값을 조회하도록 한다.
- ToolContext는 쉽게 말하면 Tool을 실행할 때 서버가 필요한 정보를 함께 전달하는 공간이다. 우리 프로젝트에서는 인증된 직원 ID를 전달하며, 사용자가 질문이나 요청 본문에 임의의 ID를 넣더라도 조회 대상은 인증 정보로 결정된다.
- RAG는 쉽게 말하면 사내 문서에서 관련 내용을 찾아 AI가 답변의 근거로 사용하는 방식이다. 규정과 복리후생은 pgvector에서 검색하고, 개인 업무 데이터는 Tool을 통해 MariaDB에서 조회한다.
- DTO는 쉽게 말하면 필요한 데이터만 골라 전달하는 객체이다. Employee나 신청 Entity 전체를 AI에 전달하지 않고 연차, 신청 기간, 수량, 상태 등 업무 조회에 필요한 값만 제공한다.
- Repository의 `findTop5ByEmployeeIdOrderByCreatedAtDesc`는 직원 ID를 조건으로 신청 시각 최신순 최대 5건을 조회한다. 휴가 사용일과 신청 시각은 서로 다른 기준이라는 점을 구분해야 한다.
- Tool의 description은 AI가 어느 기능을 호출하고 결과를 어떻게 해석할지 판단하는 데 필요한 설명이다. DB 조회 결과가 정확하더라도 모델이 잘못 해석할 수 있으므로 결과 검증이 필요하다.
- 요청 횟수 제한(Rate Limit)은 쉽게 말하면 일정 시간 동안 허용하는 요청 수를 제한하여 과도한 AI 사용을 줄이는 방식이다. 팀원이 구현한 코드는 최근 1분간 직원별 5회, 챗봇 전체 20회로 제한하며, 초과 시 AI 호출 전에 429를 반환한다. 이는 챗봇 API 요청 기준이지 내부 LLM 호출 횟수 자체의 제한은 아니다.

### AI 챗봇 요청 처리 흐름

```text
Frontend → POST /api/chat → Spring Security(JWT 인증)
→ ChatController → ChatService → ChatClient
                                 ├─ RAG → pgvector
                                 └─ MyWorkTools → Repository → MariaDB
→ AI 답변 생성 → 공통 API 응답 반환
```

- ChatController: 인증된 직원 ID와 질문을 Service에 전달
- ChatService: 질문 검증, AI 호출 및 실패 처리
- ChatClientConfig: 시스템 프롬프트 및 기본 RAG Advisor 구성
- MyWorkTools: 직원 ID 검증 후 개인 업무 데이터 조회
- Repository: 본인 데이터 조회 조건과 정렬·조회 제한 적용

## 오늘 직접 작성한 코드

오늘은 신규 코드를 작성하지 않고 기존에 구현한 코드의 동작 원리와 설계 이유를 복습했다. 아래 코드는 코드 리뷰에서 확인한 기존 구현의 핵심 부분이다.

### 1. ChatService — Tool 등록 및 인증 직원 ID 전달

```java
answer = chatClient.prompt()
        .user(question)
        .tools(myWorkTools)
        .toolContext(Map.of("employeeId", employeeId))
        .call()
        .content();
```

- `user(question)`: 사용자 질문 전달
- `tools(myWorkTools)`: 업무 조회 Tool 3종 등록
- `toolContext(...)`: 서버에서 인증된 직원 ID 전달
- `call().content()`: AI 요청 수행 및 최종 답변 텍스트 추출

### 2. MyWorkTools — 직원 ID 검증

```java
Object value = toolContext.getContext().get("employeeId");

if (!(value instanceof Long employeeId) || employeeId <= 0) {
    throw new IllegalArgumentException(
            "로그인 사용자 정보가 올바르지 않습니다."
    );
}
return employeeId;
```

실제 메서드에서는 위 코드 실행 전 ToolContext가 null인지도 확인한다. AI 모델이 다른 직원 ID를 임의로 선택하지 못하도록 인증된 ID만 조회에 사용한다.

### 3. Repository — 최근 신청 내역 조회

```java
return leaveRequestRepository
        .findTop5ByEmployeeIdOrderByCreatedAtDesc(employeeId)
        .stream()
        .map(request -> new LeaveRequestInfo(
                request.getId(),
                request.getLeaveType().name(),
                request.getStartDate(),
                request.getEndDate(),
                request.getDays(),
                request.getStatus().name(),
                request.getRejectReason()
        ))
        .toList();
```

조회 결과를 필요한 필드만 담은 DTO 목록으로 변환한다. 비품 신청 조회 역시 직원 ID와 신청 시각 기준으로 최근 5건을 조회한다.

## 어려웠던 점 & 해결 과정

- 문제: 기능을 구현하고 테스트할 때는 코드의 흐름을 알고 있었지만, 각 메서드와 어노테이션을 사용한 이유까지 다른 팀원에게 설명하려니 개념을 구분해서 정리할 필요가 있었다.
- 시도: 실제 코드에서 Controller, Service, Tool, Repository로 이어지는 호출 흐름을 다시 확인하고, RAG와 Tool Calling의 역할을 구분했다. 기존 오류 사례와 수정 전후 테스트 결과도 함께 검토했다.
- 해결: 담당 코드의 기능, 구현 이유, 보안 설계, 테스트 증빙, 개선 방향을 묶어 총 12장의 코드 리뷰 발표자료와 예상 질문·답변 52개를 정리했다.
- 교훈: 기능이 정상 동작하는 것뿐 아니라 왜 해당 구조를 선택했는지, 어떤 한계가 있는지 근거를 들어 설명할 수 있어야 한다. 특히 AI 답변이 맞는지 확인하는 것과 DB 조회 및 Tool 실행이 정상인지 확인하는 것은 별개의 검증이다.

### 기존 테스트 결과 복습

12월 18일 로컬 환경 테스트 결과이며, 오늘 새롭게 측정한 수치는 아니다.

| 검증 항목 | 확인 결과 |
| --- | --- |
| 직원별 데이터 분리 | 직원 A 잔여 10일, 직원 B 잔여 3일 |
| 본문 직원 ID 조작 | A 인증 상태에서 B의 ID를 전송해도 A의 연차 반환 |
| 입력·인증 HTTP 상태 검증 | 7개 시나리오 기대 상태 확인 |
| 명세서 8.2 API 요청 | 6/6 성공 |
| 답변 내용 평가 | 5개 정상, 1개 부분 통과 |
| RAG 검색 SQL 실행 | 총 11회 |
| Tool 실행 | 총 5회, 모두 성공 |
| 평균 API 응답 시간 | 4.42초 (로컬 6문항 요청 시작~종료 기준) |

- 개인정보 요청은 정상 거절되었지만 기본 Advisor 설정으로 RAG 검색이 수행되어 기대 호출 경로와 차이가 있었다.
- 복합 질문에서는 연차 신청을 사용 예정일 3영업일 전까지 해야 한다는 규정을 정상적으로 안내했지만, 사용 시작일이 정해지지 않았음에도 신청 마감일을 특정 요일로 단정했다.
- RAG 검색 SQL 실행 횟수는 확인했으나 실제 검색 결과로 반환된 청크의 개수와 내용은 해당 로그에서 확인하지 못했다.
- 관련 PR: #42(업무 조회 Tool 설명 개선), #61(AI 모듈 연동 명세서 8.2 검증 결과 기록).

## AI와 함께한 부분 (선택)

- 물어본 것: ChatController, ChatService, MyWorkTools의 동작 원리와 설계 이유, 코드 리뷰 발표 구성, 멘토 질문 예상 및 답변 정리.
- AI답 중 검증한 것: 기존 코드와 테스트 기록을 기준으로 직원 ID 전달 방식, Repository 조회 조건, Tool 실행 횟수, API 응답 결과와 설명을 대조했다.
- AI가 틀렸던 것: 오늘 코드 리뷰 준비 중 새롭게 확인된 AI 답변 오류는 별도로 기록하지 않았다. 다만 기존 프로젝트 테스트에서 확인한 최신 휴가 선택 오류, 비품 취소 상태 누락, 날짜 조건 단정 사례를 통해 AI 답변의 정확성을 무조건 신뢰할 수 없음을 다시 확인했다.

## 내일 계획 & 아직 모르는 것

- 내일 이어서 할 내용: 최신 develop의 변경 사항 확인, 실제 코드를 보면서 예상 질문 답변 연습, 프로젝트 최종 발표 및 질의응답 준비.
- 아직 흐릿한 것: 질문에 따라 기본 RAG Advisor 적용을 제어하는 설계 방식, Tool 호출 결과를 서버에서 확정적으로 표현하는 방식, 여러 서버 인스턴스에서 요청 한도를 공유하는 방법.
- 추가로 학습할 내용: AI 기능의 응답 정확도 및 반복 평가 자동화.

### 오늘의 회고

이번 프로젝트에서 챗봇 기능을 단순히 구현하는 것보다, 인증된 사용자 정보가 어디에서 전달되고 어떻게 실제 데이터베이스 조회에 활용되는지 이해하는 것이 중요하다고 느꼈다. 코드 리뷰를 준비하면서 내가 작성한 코드의 역할과 설계 이유를 다시 정리할 수 있었다. 또한 기존 테스트 결과를 근거로 AI의 답변 정확도와 개인정보 보호를 검증해야 한다는 점을 배웠다.
