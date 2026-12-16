# [Day 2 - 미니 프로젝트] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.16 (수) | 과목: 미니 프로젝트 2 — WorkHelper (AI 백엔드)

## 오늘 학습한 주제-
Spring AI / Tool Calling 및 JWT 기반 Chat REST API 연동

## 오늘 배운 것 — 나만의 언어로 설명

- **Tool Calling**은 쉽게 말하면 AI가 직접 알 수 없는 정보를 필요한 기능을 호출하여 가져오는 방식이다. 사내 규정은 RAG로 답변하고, 개인의 잔여 연차나 휴가·비품 신청 현황은 업무 조회 Tool을 통해 확인하도록 구성했다.
- **ToolContext**는 쉽게 말하면 서버에서 확인한 정보를 Tool에 함께 전달하는 공간이다. 직원 ID를 모델이 생성하는 인자가 아닌 서버 측에서 전달하는 값으로 관리하여 로그인한 직원의 데이터만 조회하도록 했다. 휴가 및 비품 신청 내역은 최근 5건으로 제한했다.
- **Spring Bean과 의존성 주입(DI)**은 쉽게 말하면 필요한 객체를 직접 생성하는 대신 Spring이 관리하는 객체를 전달받는 방식이다. ChatService에 `@Service`를 적용하고, `@Qualifier("workHelperChatClient")`를 사용하여 주입받을 ChatClient를 지정했다.
- **BusinessException과 ErrorCode**는 쉽게 말하면 오류를 프로젝트에서 정한 공통 기준으로 처리하기 위한 구조이다. 잘못된 질문은 `INVALID_CHAT_INPUT(400)`, 유효하지 않은 직원 ID는 `UNAUTHORIZED(401)`, AI 응답 실패는 `AI_ERROR(502)`로 구분했다.
- **JWT 인증 연동**은 쉽게 말하면 로그인한 사용자 정보를 서버에서 확인하고 이를 API에서 활용하는 것이다. ChatController에서 `@AuthenticationPrincipal`과 `CurrentEmployeeId`를 사용하여 인증된 직원 ID를 가져오도록 구현했다.
- **ApiResponse**는 쉽게 말하면 API의 성공 여부, 데이터, 메시지 및 오류를 공통된 형식으로 전달하기 위한 응답 구조이다. 프론트엔드와 백엔드가 동일한 응답 규격을 사용하도록 적용했다.
- **테스트 격리**는 쉽게 말하면 검증하려는 기능에 필요한 객체만 준비하여 다른 기능의 변경에 영향을 덜 받도록 하는 것이다. 단위 테스트의 성공과 실제 DB·OpenAI·JWT 연동 성공은 서로 다른 검증 결과라는 점을 배웠다.

### 오늘의 프로젝트 진행 결과

- 본인 잔여 연차, 최근 휴가 신청 내역, 최근 비품 신청 내역 조회 Tool 3종 및 ChatService 연동 구현
- 프론트엔드 요청 필드를 `question`으로 통일하고 비품 신청 사유(`reason`)를 Tool 반환 데이터에서 제거
- CodeRabbit 리뷰 대응, 최신 develop 반영 및 PR #17 병합 완료
- 신규 브랜치 `feature/ai-chat-api-integration`에서 Spring Bean 등록 및 공통 예외 처리 구현·커밋
- `POST /api/chat` REST API, 인증 직원 ID 추출 및 공통 응답 형식 적용
- STEP 121-7-8까지 진행. Controller 테스트 작성(STEP 121-8)은 내일 진행 예정

## 오늘 직접 작성한 코드

### 1. ChatService — Bean 등록 및 Tool Calling, 공통 예외 처리 (핵심 부분)

```java
@Service
public class ChatService {

    private final ChatClient chatClient;
    private final MyWorkTools myWorkTools;

    public ChatService(
            @Qualifier("workHelperChatClient") ChatClient chatClient,
            MyWorkTools myWorkTools
    ) {
        this.chatClient = chatClient;
        this.myWorkTools = myWorkTools;
    }

    public String ask(Long employeeId, String question) {

        validate(question);

        if (employeeId == null || employeeId <= 0) {
            throw new BusinessException(ErrorCode.UNAUTHORIZED);
        }

        String answer;

        try {
            answer = chatClient.prompt()
                    .user(question)
                    .tools(myWorkTools)
                    .toolContext(Map.of("employeeId", employeeId))
                    .call()
                    .content();
        } catch (RuntimeException exception) {
            throw new BusinessException(ErrorCode.AI_ERROR);
        }

        if (answer == null || answer.isBlank()) {
            throw new BusinessException(ErrorCode.AI_ERROR);
        }

        return answer;
    }
}
```

※ 핵심 코드만 발췌했으며, 실제 클래스에는 import 및 질문 검증 메서드(`validate`)가 포함되어 있다. null·공백·500자 초과 질문을 검증한 후 AI를 호출한다.

### 2. ChatController — JWT 인증 정보 및 REST API 연동

```java
@RestController
@RequestMapping("/api/chat")
public class ChatController {

    private final ChatService chatService;

    public ChatController(ChatService chatService) {
        this.chatService = chatService;
    }

    @PostMapping
    public ApiResponse<ChatResponse> chat(
            @AuthenticationPrincipal(expression = "id") Long employeeId,
            @RequestBody ChatRequest request
    ) {
        Long currentEmployeeId = CurrentEmployeeId.from(employeeId);

        String answer = chatService.ask(
                currentEmployeeId,
                request.question()
        );

        return ApiResponse.success(new ChatResponse(answer));
    }
}
```

요청 본문에는 `question`만 받고 직원 ID는 인증 정보에서 가져온다. 사용자 입력으로 다른 직원 ID를 지정하여 조회하는 구조를 만들지 않았다.

### 3. ChatServiceBeanTest — 테스트 범위 제한

```java
assertTrue(ChatService.class.isAnnotationPresent(Service.class));

// 필요한 Mock Bean을 등록한 후 테스트 대상만 등록
context.register(ChatService.class);
context.refresh();
```

패키지 전체를 스캔하지 않고 ChatService만 직접 등록하도록 수정했다. `@Service` 존재 여부도 별도로 검증하도록 했다.

## 어려웠던 점 & 해결 과정

### 1. 프론트엔드와 백엔드의 요청 규격 불일치

- 문제: 프론트엔드는 `message`, 백엔드는 `question` 필드를 사용하고 있어 요청이 정상적으로 처리되지 않을 가능성이 있었다.
- 시도: CodeRabbit 리뷰와 최신 API 명세서를 확인하고 프론트엔드 담당자와 협의했다.
- 해결: 프론트엔드 PR #19에서 `{ question: message }`로 수정했고, 최신 develop 반영 및 소스 확인 후 리뷰 스레드를 해결 처리했다.
- 교훈: 각자 기능을 구현하더라도 요청·응답 규격을 팀원과 지속적으로 맞춰야 한다.

### 2. AI 모델에 전달되는 개인정보와 불필요한 Tool 호출 문제

- 문제: 비품 신청 사유가 모델에 불필요하게 전달될 수 있었고, 일반 규정 질문에서도 모델이 개인 업무 조회 Tool을 선택할 가능성이 있다는 리뷰를 받았다.
- 시도: 반환 DTO와 Tool 등록 구조를 검토하고, 조건부 Tool 등록 및 별도 질문 분류 방식의 장단점을 AI 담당자와 논의했다.
- 해결: 비품 신청 사유를 반환 DTO와 매핑에서 제거하고 접근하지 않는지 테스트를 추가했다. 복합 질문 대응을 고려하여 기존 모델 기반 Tool 선택 방식은 유지하고, AI 담당자가 일반 규정·복리후생 질문에서 Tool을 호출하지 않도록 프롬프트를 보완하는 방향으로 협의했다.
- 교훈: 프롬프트는 모델의 행동을 안내할 뿐 서버의 강제 접근 제어를 대체하지 못한다. 실제 Tool 호출 여부와 데이터 전달 범위는 추가 검증이 필요하다.

### 3. 최신 develop 병합 이후 Spring Bean 테스트 오류

- 문제: 컴파일에는 성공했지만 `ChatServiceBeanTest`에서 `UnsatisfiedDependencyException`이 발생했다. `DocumentIngestService`가 필요로 하는 `VectorStore` Bean이 테스트 컨테이너에 없었다.
- 시도: Maven 로그에서 실패한 테스트를 분리하고 `context.scan("com.workhelper.ai.service")`의 동작을 확인했다.
- 해결: `context.register(ChatService.class)`로 등록 범위를 제한하고 `@Service` 적용 여부를 별도 검증하도록 수정했다. 팀원의 RAG 코드나 공통 설정은 수정하지 않았다.
- 교훈: 패키지 전체를 스캔하는 테스트는 다른 팀원이 추가한 Bean의 의존성에도 영향을 받는다. 테스트 목적에 맞게 컨테이너 구성 범위를 최소화해야 한다.

## AI와 함께한 부분 (선택)

- 물어본 것: ToolContext 활용법, CodeRabbit 리뷰 대응 방법, Spring Bean 등록 및 의존성 주입, BusinessException 적용, JWT 인증 정보 추출, Mock 테스트 구성과 오류 원인 분석
- AI답 중 검증한 것: Git diff로 담당 파일만 수정됐는지 확인하고, Maven 컴파일과 테스트 로그로 실행 결과를 확인했다. PR #17의 CI 검사 및 리뷰 스레드 상태를 확인한 뒤 develop 병합을 완료했다. 팀원의 실제 인증 코드와 공통 응답 DTO를 확인하여 ChatController 구현에 활용했다.
- AI가 틀렸던 것: 처음 제안받은 Bean 테스트의 패키지 전체 스캔 방식은 이후 추가된 DocumentIngestService까지 등록하면서 오류가 발생했다. 테스트 대상만 직접 등록하는 방식으로 수정했다.
- 검증 결과: PR #17 작업 범위의 단위 테스트 18개는 통과했다. API 연동 단계에서는 ChatServiceTest 11개와 MyWorkToolsTest 11개가 통과했으나 Bean 테스트 1개에서 오류가 발생했다. 수정 및 재실행을 진행했으며 최종 23개 통과 여부는 로그를 다시 확인해야 한다.

## 내일 계획 & 아직 모르는 것

- 내일 이어서 할 내용: STEP 121-8부터 ChatControllerTest를 신규 작성하여 정상 응답, 인증 정보 사용, 잘못된 요청 및 AI 오류 응답을 검증한다. 기존 테스트를 포함한 총 31개 테스트를 목표로 재검증하고 변경 사항을 커밋한다. 이후 테스트 데이터로 실제 MariaDB·OpenAI 연동, 프론트엔드 챗봇 API 연결, RAG와 Tool 복합 질문 및 보안 평가를 진행할 예정이다.
- 아직 흐릿한 것: 실제 JWT 필터가 인증 직원 정보를 전달하는 과정, Spring AI가 Tool을 선택하고 호출하는 과정, RAG와 Tool의 복합 질문 처리 방식, 실제 AI 호출 오류가 발생했을 때의 처리 흐름.
- 추가 확인 사항: 수정된 시스템 프롬프트의 최종 반영 내용, 실제 Tool 호출 적절성 및 개인정보 전달 범위, 전체 애플리케이션 환경에서의 Bean 주입과 DB 연동 여부. 실제 개인정보를 사용하기 전에는 테스트 데이터로 검증하고 잔여 위험에 대한 팀의 승인을 받아야 한다.
