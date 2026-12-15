# [Day 1 - 미니 프로젝트] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.15 (화) | 과목: Backend / Spring AI 미니 프로젝트

## 오늘 학습한 주제

Spring AI 미니 프로젝트(WorkHelper) / Chat API, Tool Calling

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Controller, Service, DTO

- DTO는 쉽게 말하면 계층 사이에서 필요한 데이터를 전달하는 객체이다. `record`를 사용하면 생성자와 필드 접근 메서드를 간결하게 정의할 수 있다.
- Controller는 사용자의 요청을 받아 Service에 전달하고 처리 결과를 반환하는 역할을 한다.
- Service는 전달받은 데이터를 검증하고 실제 처리 로직을 수행하는 역할을 한다.
- 생성자 기반 의존성 주입은 필요한 객체를 클래스 내부에서 직접 생성하지 않고 외부에서 전달받는 방식이다. 개인 프로젝트에서는 직접 객체를 전달했고, 팀 프로젝트에서는 추후 Spring Bean으로 등록하여 주입받을 예정이다.

### 2. Spring AI ChatClient와 Tool Calling

- ChatClient는 쉽게 말하면 Java 코드에서 LLM에 질문을 전달하고 응답을 받아오기 위한 인터페이스이다.
- Tool Calling은 LLM이 자체적으로 알 수 없는 업무 정보를 개발자가 제공한 메서드를 통해 조회하는 방식이다.
- WorkHelper에서는 잔여 연차, 휴가 신청 내역, 비품 신청 내역을 조회하는 세 가지 Tool을 사용할 예정이다.
- 개인 Java 프로젝트에서는 `contains()`와 조건문으로 Tool을 선택하고 테스트용 데이터를 반환하도록 모의 구현했다. 여러 신청 내역은 `List`로 반환하고 `StringBuilder`로 답변을 조합했다. 반차 계산에는 `BigDecimal`, 신청 날짜에는 `LocalDate`를 사용했다.
- ToolContext는 쉽게 말하면 Tool에 서버 측 정보를 전달하는 공간이다. 로그인한 직원의 ID를 서버에서 확인한 뒤 전달하고, 실제 조회에서도 해당 직원의 ID를 조건으로 사용해야 다른 직원의 정보에 접근하는 것을 막을 수 있다.
- RAG는 사내 규정이나 복리후생 문서를 검색하여 답변의 근거로 사용하는 방식이고, Tool은 로그인한 직원의 실제 업무 데이터를 조회하는 데 사용한다.

### 3. 입력값 검증 및 단위 테스트

- Validation은 잘못된 데이터가 실제 처리 로직으로 넘어가기 전에 차단하는 과정이다. null, 빈 문자열, 공백만 있는 질문 및 500자를 초과하는 질문을 차단하도록 구현했다.
- JUnit은 쉽게 말하면 코드가 예상한 결과대로 동작하는지 자동으로 검증하는 도구이다.
- Mockito는 실제 객체 대신 테스트용 가상 객체(Mock)를 만들어 외부 시스템에 의존하지 않고 기능을 검증할 수 있도록 하는 도구이다.
- `verifyNoInteractions()`를 사용하면 잘못된 입력이 들어왔을 때 ChatClient가 호출되지 않았는지 확인할 수 있다.
- 단위 테스트 7개가 모두 통과했지만 실제 OpenAI API, DB, JWT 인증까지 동작한다는 의미는 아니다.

### 4. Git을 활용한 협업

- `git clone`은 원격 저장소를 내 컴퓨터에 복제하는 명령어이다.
- `git fetch`는 원격 저장소의 최신 정보를 가져오지만 현재 작업 브랜치의 코드에는 바로 반영하지 않는다.
- 브랜치는 다른 팀원의 작업과 내 작업을 분리하기 위한 개발 공간이다. 이번 프로젝트에서는 `develop`을 기준으로 `feature/ai-chat-tool` 브랜치를 생성했다.
- `git add`는 커밋할 파일을 선택하는 과정이고, `git commit`은 선택한 변경 사항을 로컬 Git에 기록하는 과정이다. `git push`를 해야 원격 저장소에 변경 사항이 전달된다.
- 팀 협업에서는 작업 경로, 현재 브랜치, 변경 파일을 확인하고 담당 파일만 선택해서 커밋해야 한다.

## 오늘 직접 작성한 코드

### 1. ChatRequest.java — 질문 DTO 및 입력값 검증

경로: `backend/src/main/java/com/workhelper/ai/dto/ChatRequest.java`

```java
package com.workhelper.ai.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record ChatRequest(
        @NotBlank(message = "질문을 입력해 주세요.")
        @Size(max = 500, message = "질문은 최대 500자까지 입력할 수 있습니다.")
        String message
) {
}
```

`@NotBlank`는 null, 빈 문자열, 공백 입력을 제한하고, `@Size`는 질문 길이를 제한한다. 실제 HTTP 요청에서 검증을 수행하려면 Controller에 `@Valid`를 적용해야 한다.

### 2. ChatService.java — ChatClient 호출 및 ToolContext 전달

경로: `backend/src/main/java/com/workhelper/ai/service/ChatService.java`

```java
package com.workhelper.ai.service;

import org.springframework.ai.chat.client.ChatClient;
import java.util.Map;

public class ChatService {
    private static final int MAX_MESSAGE_LENGTH = 500;
    private final ChatClient chatClient;

    public ChatService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String ask(Long employeeId, String message) {
        validate(message);

        if (employeeId == null || employeeId <= 0) {
            throw new IllegalArgumentException(
                    "로그인 사용자 정보가 올바르지 않습니다.");
        }

        String answer = chatClient.prompt()
                .user(message)
                .toolContext(Map.of("employeeId", employeeId))
                .call()
                .content();

        if (answer == null || answer.isBlank()) {
            throw new IllegalStateException("AI 답변을 생성하지 못했습니다.");
        }
        return answer;
    }

    private void validate(String message) {
        if (message == null || message.isBlank()) {
            throw new IllegalArgumentException("질문을 입력해 주세요.");
        }
        if (message.length() > MAX_MESSAGE_LENGTH) {
            throw new IllegalArgumentException(
                    "질문은 최대 500자까지 입력할 수 있습니다.");
        }
    }
}
```

현재는 ChatClient 호출 구조를 작성한 상태이며, AI 담당 팀원의 ChatClient Bean 및 백엔드 공통 예외 처리 코드와 연동한 뒤 Spring Bean으로 등록할 예정이다.

### 3. ChatServiceTest.java — 입력값 검증 테스트 (일부)

경로: `backend/src/test/java/com/workhelper/ai/service/ChatServiceTest.java`

```java
private final ChatClient chatClient = mock(ChatClient.class);
private final ChatService chatService = new ChatService(chatClient);

@Test
void rejectLongMessage() {
    String message = "가".repeat(501);

    assertThrows(
            IllegalArgumentException.class,
            () -> chatService.ask(1L, message)
    );

    verifyNoInteractions(chatClient);
}
```

실제 AI를 호출하지 않고 501자 질문이 차단되는지, 차단된 이후 ChatClient 호출이 발생하지 않는지 확인했다. null·빈 문자열·공백·501자 질문, null·0인 직원 ID, 정상 500자 입력 등 총 7개 테스트를 통과했다.

### 4. 실행 및 Git 작업 확인

```powershell
# 현재 작업 브랜치 확인
git branch --show-current

# Maven Wrapper를 이용한 컴파일 및 단위 테스트
.\mvnw.cmd clean compile
.\mvnw.cmd "-Dtest=ChatServiceTest" test

# 커밋 대상 검토
git status --short --untracked-files=all
git diff --cached --name-only
git diff --cached --check

# 담당 파일 8개를 개별적으로 git add한 후 로컬 커밋
git commit -m "feat(ai): 챗봇 API 기본 구조 및 입력값 검증 테스트 구현"
git status
```

- 개인 Java 프로젝트: 잔여 연차 9.5일, 휴가 신청 3건, 비품 신청 3건 등 테스트용 데이터 조회와 Tool 통합 모의 테스트 정상 실행.
- 팀 프로젝트: Maven 컴파일 `BUILD SUCCESS`, JUnit·Mockito 단위 테스트 7개 통과.
- 팀 프로젝트 신규 파일 8개(DTO 5종, Controller, Service, 테스트 클래스) 로컬 Commit 완료. Push 및 PR은 진행하지 않았다.

## 어려웠던 점 & 해결 과정

### 1. jakarta.validation import 오류 및 Maven 실행 문제

- 문제: 개인 Java 프로젝트에서 `jakarta.validation`을 import할 수 없었고, `mvn` 명령어도 인식되지 않았다.
- 시도: 프로젝트 경로와 `pom.xml`, Maven Wrapper 존재 여부를 확인했다.
- 해결: 개인 프로젝트에는 Maven 구성이 없다는 것을 확인하여 일반 Java 조건문으로 먼저 실습했다. 이후 팀 프로젝트를 Clone하고 Maven Wrapper(`mvnw.cmd`)로 컴파일하여 실제 Validation 의존성을 사용할 수 있었다.
- 교훈: 라이브러리 오류가 발생하면 코드 문법뿐 아니라 프로젝트 종류와 의존성 구성부터 확인해야 한다.

### 2. IntelliJ에서 동일한 패키지가 두 개 표시되는 문제

- 문제: `com.workhelper.ai`가 두 곳에 표시되어 패키지를 중복 생성했다고 생각했다.
- 시도: PowerShell로 Java 파일의 실제 경로와 Git 상태를 확인하고, 두 패키지의 Absolute Path를 비교했다.
- 해결: 두 경로가 완전히 동일한 것을 확인하여 실제 중복 생성이 아닌 IDE 표시 문제임을 확인했다. 기존 파일은 삭제하거나 이동하지 않았다.
- 교훈: IDE 화면만 보고 파일을 삭제하지 말고 실제 경로와 Git 상태를 먼저 확인해야 한다. 테스트 파일은 `src/test/java`, 실제 기능 코드는 `src/main/java`에 작성해야 한다.

### 3. 팀원 코드와의 연동 대기

- 문제: 현재 작업 브랜치에는 JWT 인증, 공통 예외 처리, 업무 관련 Entity·Repository·Service가 아직 반영되지 않았다.
- 시도: 로컬 및 원격 브랜치의 파일 구조와 `pom.xml` 의존성을 확인했다.
- 해결: 다른 팀원의 담당 영역은 수정하지 않고 DTO, ChatService, ChatController 기본 구조와 단위 테스트를 먼저 작성했다. 실제 연동은 `develop` 병합 이후 진행하기로 했다.
- 교훈: 협업에서는 임시 구현으로 다른 팀원의 영역을 침범하기보다 연동 규격을 확인하고 독립적으로 검증할 수 있는 부분을 먼저 개발하는 것이 중요하다.

## AI와 함께한 부분 (선택)

- 물어본 것: Chat API 및 Tool 구조 설계, Java 코드 작성 순서, Jakarta Validation 오류, Git 협업 절차, JUnit과 Mockito 사용 방법, 팀원에게 공유할 업무 진행 상황.
- AI답 중 검증한 것: 개인 프로젝트의 개별 및 통합 모의 테스트 결과, Maven 컴파일, 단위 테스트 7개 통과, 실제 파일 경로, 커밋 대상 8개 및 로컬 Commit 결과를 직접 확인했다.
- AI가 틀렸던 것: 동일한 AI 패키지가 두 개 보이는 원인을 처음에는 `main`과 `test`의 패키지 차이로 설명했으나 실제로는 동일한 `main` 디렉터리였다. 또한 `backend` 폴더에서 원격 `develop`의 파일 목록을 조회할 때 경로가 중복되는 명령어가 안내되어 `git -C .. ls-tree ...` 방식으로 수정했다.

## 내일 계획 & 아직 모르는 것

- 내일 이어서 할 내용: Backend의 `develop` 병합 완료 여부를 확인한 뒤 개인 브랜치에 변경 사항을 안전하게 반영하고 컴파일 및 단위 테스트를 재실행한다.
- JWT 기반 로그인 직원 식별, 공통 예외 처리, `POST /api/chat` REST API 구현 및 ChatClient Bean 연동을 진행한다.
- 실제 OpenAI API 스모크 테스트와 Postman을 활용한 Chat API 테스트를 진행할 예정이다. 업무 조회 코드가 준비되면 `@Tool` 및 실제 DB 조회 연동을 준비한다.
- 아직 흐릿한 것: JWT 인증 객체에서 직원 ID를 추출하는 방식, ChatClient Bean 등록과 Tool 호출 과정, 실제 Entity·Repository·Service 연동 방식, 브랜치 병합 및 충돌 해결 과정.
- 현재 블로커: Backend 공통 코드 병합과 AI 담당 팀원의 ChatClient 설정 연동이 필요하다. 실제 REST API, OpenAI API 호출, JWT, MariaDB 및 RAG 통합 동작은 아직 검증하지 않았다.
