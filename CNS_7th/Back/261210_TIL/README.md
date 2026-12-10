# [Backend Day 17] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.10 (목) | 과목: Spring AI

## 오늘 학습한 주제
Spring AI / ChatClient · ChatModel · 구조화 응답 · 대화 기억 · 스트리밍

## 오늘 배운 것 — 나만의 언어로 설명

### 1. chap01 — ChatClient 첫 호출

#### 1-1. Spring AI와 ChatClient란?

Spring AI는 쉽게 말하면 Java와 Spring으로 만든 애플리케이션에서 AI 모델을 편리하게 호출하고 활용할 수 있도록 도와주는 프레임워크이다.

기존 Spring Boot에서 Controller와 Service를 이용해 데이터를 처리했다면, Spring AI에서는 AI 모델을 호출하는 기능까지 연결할 수 있다.

- `ChatClient`: AI에게 질문하고 답변을 쉽게 받아오는 고수준 API
- `Prompt`: AI에게 전달할 질문과 지시사항
- `LLM(Large Language Model)`: 입력을 바탕으로 답변을 생성하는 대규모 언어 모델
- `Token`: 모델이 문장을 처리하거나 생성할 때 사용하는 텍스트 단위. 한 글자 또는 한 단어와 반드시 일치하지는 않는다.

```text
사용자 → Spring Boot Controller → ChatClient → ChatModel → OpenAI API
사용자 ← Spring Boot Controller ← ChatClient ← ChatModel ← AI 응답
```

#### 1-2. ChatClient 호출 체인

```java
String answer = chatClient.prompt()
        .user("Spring AI를 한 문장으로 요약해 줘")
        .call()
        .content();
```

| 메서드 | 역할 |
|---|---|
| `prompt()` | AI에게 보낼 요청을 준비한다. |
| `user()` | 사용자의 질문을 설정한다. |
| `system()` | 모델에게 응답 방식이나 역할을 지시한다. (선택) |
| `call()` | 동기 방식으로 답변을 요청한다. |
| `stream()` | 답변을 생성되는 조각 단위로 받을 수 있도록 한다. |
| `content()` | 응답에서 텍스트 내용을 가져온다. |

`call()`과 `stream()`은 동시에 사용하는 것이 아니라 원하는 응답 방식에 따라 하나를 선택한다. 메서드를 연속으로 연결하는 방식을 Fluent API라고 한다.

#### 1-3. ChatClient.Builder와 의존성 주입

```java
private final ChatClient chatClient;

public ChatController(ChatClient.Builder builder) {
    this.chatClient = builder.build();
}
```

OpenAI 스타터와 자동 설정을 통해 Spring이 `ChatClient.Builder`를 Bean으로 제공한다. Controller는 생성자를 통해 Builder를 주입받고, `build()`로 사용할 ChatClient를 생성한다.

이전 Spring 수업에서 배운 DI(의존성 주입)가 AI 호출에도 적용되는 것이다. `Builder`가 주입되는 것과 실제 `ChatClient`를 생성하는 것은 구분해야 한다.

#### 1-4. 일반 호출과 스트리밍

| 구분 | 일반 호출 | 스트리밍 |
|---|---|---|
| 메서드 | `call().content()` | `stream().content()` |
| 반환 타입 | `String` | `Flux<String>` |
| 응답 방식 | 전체 답변을 한 번에 반환 | 답변 조각을 순차적으로 반환 |
| 실습 API | `/api/chat?message=...` | `/api/stream?question=...` |
| 적합한 상황 | 요약, 분류, 전체 응답 처리 | 실시간 채팅, 긴 답변 표시 |

`Flux<String>`은 쉽게 말하면 시간이 지나면서 여러 개의 문자열이 순차적으로 전달되는 데이터 흐름을 표현하는 Reactor 타입이다.

SSE(Server-Sent Events)는 서버가 HTTP 연결을 유지하면서 클라이언트에게 데이터를 계속 전달하는 방식이다. 클라이언트에서 서버로 양방향 메시지를 보내는 WebSocket과는 다르다.

```text
일반 호출 : 질문 → [답변 전체 생성 중] → 완성된 답변
스트리밍  : 질문 → 첫 조각 → 다음 조각 → 다음 조각 → 완료
```

실습 코드에서는 `produces = MediaType.TEXT_EVENT_STREAM_VALUE`를 사용하여 SSE 응답 형식인 `text/event-stream`을 지정한다.

#### 1-5. System Prompt

`.system("한국어로 답변하세요")`는 사용자가 입력한 질문과 별개로 모델의 응답 방향을 지정하는 역할이다.

- System Prompt: AI에게 적용할 역할이나 응답 규칙
- User Prompt: 사용자가 실제로 질문하는 내용

첨부 코드에서는 `/api/stream`에만 한국어 응답 지시를 넣었다. `/api/chat`에는 이 지시가 별도로 없다. System Prompt는 모델에 주는 지시이며, 모든 상황에서 반드시 한국어가 반환된다는 보장은 아니다.

#### 1-6. 모델 설정과 API Key 관리

`src/main/resources/application.properties` (첨부 코드 기준)

```properties
spring.application.name=MySpringAIProject
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.model=gpt-4o-mini
spring.ai.openai.chat.temperature=0.3
spring.ai.openai.chat.max-tokens=500
```

| 설정 | 의미 |
|---|---|
| `api-key` | OpenAI API 인증에 사용하는 비밀 키 |
| `model` | 사용할 모델 이름 |
| `temperature` | 응답 생성의 무작위성 정도 |
| `max-tokens` | 생성 응답의 토큰 상한을 설정하는 옵션 |

API Key는 소스에 직접 작성하지 않고 환경 변수로 관리한다. 실제 키가 GitHub에 올라가지 않도록 주의한다.

OpenAI 측 오류 코드 기준으로 401은 인증 오류(잘못되거나 누락된 키 등), 429는 요청 속도 한도 또는 사용 가능 할당량·크레딧 문제를 의미할 수 있다. 429는 원인에 따라 요청 간격을 조절하거나 결제·사용량 설정을 확인해야 한다.

### 2. chap02 — ChatModel 직접 호출

#### 2-1. ChatModel과 ChatClient의 차이

ChatModel은 쉽게 말하면 실제 AI 모델을 호출하는 저수준 인터페이스이다. ChatClient는 그 위에서 요청과 응답 처리 과정을 편리하게 만들어주는 애플리케이션 계층이다.

| 비교 항목 | ChatClient | ChatModel |
|---|---|---|
| 계층 | 애플리케이션 | 모델 |
| 요청 생성 | `prompt().user()` | `Prompt` 직접 생성 |
| 호출 | `.call()` | `chatModel.call(prompt)` |
| 응답 처리 | `.content()`, `.entity()` | `ChatResponse`에서 직접 추출 |
| 사용 목적 | 편리한 호출, 챗봇 기능 구성 | 모델 호출과 응답 정보의 직접 제어 |

`OpenAiChatModel`은 `ChatModel`의 구현체이다. 인터페이스를 통해 호출하기 때문에 애플리케이션 코드가 특정 모델 제공자의 구현에 직접 의존하는 정도를 줄일 수 있다.

#### 2-2. ChatModel 호출 흐름

```java
PromptTemplate promptTemplate = new PromptTemplate(question.question());
Prompt prompt = promptTemplate.create();
ChatResponse response = chatModel.call(prompt);
return new Answer(response.getResult().getOutput().getText());
```

1. `question.question()`으로 DTO의 질문 문자열을 가져온다.
2. `PromptTemplate`으로 프롬프트를 만들 준비를 한다.
3. `create()`로 실제 `Prompt`를 생성한다.
4. `chatModel.call(prompt)`로 AI에 요청을 보낸다.
5. `ChatResponse`에서 결과와 메시지를 가져와 텍스트를 추출한다.
6. 텍스트를 `Answer` DTO로 감싸 반환한다.

`ChatResponse`에는 답변뿐 아니라 제공자가 반환하는 모델 정보, 토큰 사용량 등의 메타데이터도 포함될 수 있다. 예를 들어 `response.getMetadata().getUsage()`로 토큰 사용량 정보에 접근할 수 있다. 첨부 QuestionService는 실제로는 텍스트만 추출한다.

#### 2-3. GET과 POST 요청 방식

첨부 코드에서는 같은 `/api/ask` 주소를 GET과 POST 방식으로 제공한다.

| 구분 | GET | POST |
|---|---|---|
| 질문 전달 | URL 쿼리 파라미터 | JSON 요청 본문 |
| 응답 | 문자열 | Answer 객체(JSON) |
| 장점 | 브라우저 주소창에서 바로 테스트 가능 | 긴 질문이나 구조화된 입력 처리에 적합 |
| 주의점 | URL 길이 제한, 주소 기록·로그에 노출 가능 | 요청 본문도 설정에 따라 로그에 남을 수 있음 |

POST라고 자동으로 보안이 보장되는 것은 아니다. 실제 서비스에서는 HTTPS와 적절한 인증, 로그 정책이 필요하다. AI 질문은 길고 민감한 내용을 포함할 수 있으므로 일반적으로 POST + JSON 방식이 더 적합하다.

### 3. chap02_advanced — 실전 챗봇의 3요소

#### 3-1. 구조화 응답(Structured Output)

구조화 응답은 쉽게 말하면 AI가 반환하는 답변을 자유로운 문자열이 아닌 프로그램이 사용할 수 있는 정해진 데이터 형태로 변환하는 것이다.

예를 들어 영화 정보를 프론트엔드 카드에 표시하려면 제목, 개봉연도, 감독을 각각 구분할 수 있어야 한다.

```java
public record Movie(String title, int year, String director) {
}
```

```java
Movie movie = chatClient.prompt()
        .user("영화 기생충의 제목, 개봉연도, 감독을 알려줘")
        .call()
        .entity(Movie.class);
```

예상 데이터 형태(설명용):

```json
{
  "title": "기생충",
  "year": 2019,
  "director": "봉준호"
}
```

`.entity(Movie.class)`는 대상 타입에 맞는 형식 지시문을 프롬프트에 추가하고 모델의 응답을 Java 객체로 변환한다. `BeanOutputConverter`가 이 과정에서 사용된다.

```text
Movie record → 출력 형식 지시문 생성 → LLM 요청
             → 모델의 JSON 응답 → 파싱 → Movie 객체
```

`record`는 데이터를 담는 객체를 간결하게 선언할 수 있는 Java 문법이다. 예를 들어 `movie.title()`로 제목을 꺼낼 수 있다. 여기서 `entity()`는 AI 응답을 객체로 변환하는 메서드이며 JPA의 `@Entity`와는 관련이 없다.

#### 3-2. 여러 객체를 반환하는 방법

```java
.entity(new ParameterizedTypeReference<List<Movie>>() {});
```

`List<Movie>`처럼 제네릭을 포함한 타입은 Java의 타입 소거(Type Erasure) 때문에 런타임에 원소 타입을 일반적인 `List.class`만으로 전달하기 어렵다.

`ParameterizedTypeReference`를 이용하면 목록의 원소가 `Movie`라는 타입 정보까지 전달하여 `List<Movie>` 형태로 변환할 수 있다.

#### 3-3. JSON 직접 파싱 시 주의점

AI에게 JSON을 요청해도 아래처럼 마크다운 코드펜스가 함께 반환될 수 있다.

````text
```json
{"title":"기생충","year":2019,"director":"봉준호"}
```
````

위 문자열 전체는 순수 JSON이 아니므로 그대로 JSON 파서에 전달하면 오류가 발생할 수 있다.

수업 코드의 대응 방법은 다음 두 가지이다.

- 프롬프트에 `Respond in JSON format without markdown tags.`를 넣어 코드펜스 없는 JSON을 요청한다.
- `.entity(Movie.class)`를 사용해 형식 지시와 객체 변환을 자동화한다.

`new BeanOutputConverter<>(Movie.class).getFormat()`을 통해 실제로 생성되는 출력 형식 지시문을 확인할 수 있다.

단, `.entity()`를 사용해도 모델이 형식에 맞지 않는 답변을 생성할 수 있으며, 형식이 올바르다고 내용까지 정확한 것은 아니다. 첨부 `MovieService`의 보충 예제에서는 요청 개수(1~20) 검증, 최대 2회 시도, 빈 제목·비정상 연도 필터링, 개수 제한을 적용한다.

#### 3-4. 대화 기억(Chat Memory)

LLM API는 기본적으로 Stateless(상태를 유지하지 않는 방식)이다. 별도의 대화 이력 전달 없이 새 요청을 보내면 이전 질문을 알 수 없다.

ChatMemory는 대화 이력을 저장·조회하고, MessageChatMemoryAdvisor는 저장된 이력을 모델 요청에 추가하고 이번 질문과 답변을 저장하는 역할을 한다.

| 구성 요소 | 역할 |
|---|---|
| `ChatMemory` | 대화 이력 관리 인터페이스 |
| `MessageWindowChatMemory` | 최근 메시지를 일정 개수만큼 유지 |
| `MessageChatMemoryAdvisor` | 이전 메시지를 요청에 주입하고 새 대화를 저장 |
| `conversationId` | 서로 다른 대화를 구분하는 식별자 |
| `@Qualifier("memoryChatClient")` | 기억 기능이 설정된 ChatClient Bean을 지정 |

```text
사용자 질문 + conversationId
        ↓
MemoryChatService
        ↓
Advisor → ChatMemory에서 해당 ID의 이력 조회
        ↓
이전 메시지 + 현재 질문 → LLM
        ↓
응답 반환 및 대화 이력 저장
```

같은 `conversationId`를 사용하면 이전 메시지를 바탕으로 대화를 이어갈 수 있고, 다른 ID를 사용하면 다른 대화로 구분된다. 다만 실서비스에서는 ID만으로 인증이나 접근 제어가 보장되지 않으므로 사용자 권한 확인이 필요하다.

실습의 `MAX_MESSAGES`는 10이다. 질문과 답변은 각각 하나의 메시지로 계산하므로 일반적인 1문 1답 기준으로 약 5쌍에 해당한다. 시스템 메시지 등으로 실제 유지 범위는 달라질 수 있다.

| 기억 윈도우 | 장점 | 단점 |
|---|---|---|
| 작게 설정 | 입력 토큰과 비용을 줄일 수 있음 | 오래된 문맥을 잊기 쉬움 |
| 크게 설정 | 더 긴 대화의 문맥을 유지 | 입력 토큰 비용과 지연이 늘 수 있음 |

첨부 코드는 기본 인메모리 저장소를 사용하므로 애플리케이션을 재시작하면 이력이 사라진다. 장기 보관이 필요하다면 영속 저장소를 별도로 고려해야 한다.

#### 3-5. 대화 기억과 스트리밍

대화 기억은 일반 호출에만 적용되는 기능이 아니다. Advisor가 설정된 ChatClient를 사용하면 스트리밍에서도 같은 대화 이력을 활용할 수 있다.

```java
return chatClient.prompt()
        .user(message)
        .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
        .stream()
        .content();
```

TTFT(Time To First Token)는 요청을 보낸 뒤 모델의 첫 토큰을 받기까지 걸리는 시간이다. 스트리밍에서는 전체 답변이 완성되기 전부터 내용을 보여줄 수 있으므로 체감 대기 시간을 줄일 수 있다.

단, 스트리밍이 전체 생성 시간을 반드시 줄여주는 것은 아니다. 실습 HTML에서 측정하는 첫 조각 도착 시간은 네트워크와 서버 처리 시간까지 포함한 화면 기준 측정값이며, 받은 조각 수는 실제 모델 토큰 수와 같지 않을 수 있다.

---

## 오늘 직접 작성한 코드

> 첨부 강의 저장소에서 오늘 학습 범위에 해당하는 핵심 코드를 발췌하여 복습용으로 정리했다. 실제로 직접 타이핑한 범위는 별도로 확인이 필요하다. 아래 메서드는 기존 클래스의 일부이다(필요한 import와 주변 클래스는 원본 참고).

### 1. AiRunner.java — 콘솔에서 첫 AI 호출

```java
@Override
public void run(ApplicationArguments args) throws Exception {
    if (!args.containsOption(RUN_OPTION)) {
        return;
    }

    String answer = chatClient.prompt()
            .user("Spring AI를 한 문장으로 요약해 줘")
            .call()
            .content();
    System.out.println("answer = " + answer);
}
```

`RUN_OPTION`은 `"airunner"`이다. 실행 인자 `--airunner`를 전달했을 때만 콘솔에서 모델을 호출한다.

### 2. ChatController.java — 일반 호출 및 스트리밍

```java
@GetMapping("/chat")
public String generate(@RequestParam(value = "message",
        defaultValue = "Spring AI는 무엇입니까?") String message) {
    return chatClient.prompt().user(message).call().content();
}

@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String question) {
    Flux<String> content = chatClient.prompt()
            .system(KOREAN_SYSTEM_PROMPT)
            .user(question)
            .stream()
            .content();
    return content;
}
```

클래스에는 `@RestController`, `@RequestMapping("/api")`가 선언되어 있으며 `KOREAN_SYSTEM_PROMPT`는 `"한국어로 답변하세요"`이다.

### 3. QuestionService.java — ChatModel 직접 호출

```java
public Answer getAnswer(Question question) {
    System.out.println("I was called");

    PromptTemplate promptTemplate = new PromptTemplate(question.question());
    Prompt prompt = promptTemplate.create();
    ChatResponse response = chatModel.call(prompt);

    return new Answer(response.getResult().getOutput().getText());
}
```

요청 DTO와 응답 DTO는 각각 별도 파일에 선언한다.

```java
// Question.java
public record Question(String question) {
}
```

```java
// Answer.java
public record Answer(String answer) {
}
```

`QuestionController.java`에서는 JSON 요청을 받아 Service에 전달한다.

```java
@PostMapping("/ask")
public Answer askQuestion(@RequestBody Question question) {
    return questionService.getAnswer(question);
}

@GetMapping("/ask")
public String askQuestionText(@RequestParam String question) {
    return questionService.getAnswer(question);
}
```

### 4. MovieService.java — 구조화 응답

```java
public Movie findMovie(String title) {
    return chatClient.prompt()
            .user(u -> u.text("영화 '{title}'의 제목, 개봉연도, 감독을 알려줘")
                    .param("title", title))
            .call()
            .entity(Movie.class);
}

public List<Movie> findMoviesByDirector(String director, int count) {
    List<Movie> movies = chatClient.prompt()
            .user(u -> u.text("{director} 감독의 대표작 {count}편을 알려줘")
                    .param("director", director)
                    .param("count", String.valueOf(count)))
            .call()
            .entity(new ParameterizedTypeReference<List<Movie>>() {});

    movies.forEach(m -> System.out.println(m.title() + " (" + m.year() + ")"));

    return movies;
}
```

`.param()`은 프롬프트의 `{title}`, `{director}`, `{count}` 자리에 전달된 값을 채운다. MovieService는 대화 기억을 사용하지 않는 별도의 ChatClient를 Builder로 생성한다.

### 5. ChatConfig.java — 대화 기억 Bean 설정

```java
@Configuration
public class ChatConfig {
    private static final int MAX_MESSAGES = 10;

    @Bean
    public ChatMemory chatMemory() {
        return MessageWindowChatMemory.builder()
                .maxMessages(MAX_MESSAGES)
                .build();
    }

    @Bean
    public ChatClient memoryChatClient(ChatClient.Builder builder,
                                       ChatMemory chatMemory) {
        return builder
                .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
                .build();
    }
}
```

`@Bean`으로 이력 관리 객체와 Advisor가 붙은 ChatClient를 등록한다.

### 6. MemoryChatService.java — 대화 기억 사용

```java
@Service
public class MemoryChatService {

    private final ChatClient chatClient;

    public MemoryChatService(@Qualifier("memoryChatClient") ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String chat(String conversationId, String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
                .call()
                .content();
    }

    public Flux<String> chatStream(String conversationId, String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
                .stream()
                .content();
    }
}
```

`@Qualifier`로 기억 기능을 가진 Bean을 선택하고, 각 요청에서 대화 ID를 지정한다.

### 7. 복습 실습 — 실행 및 확인 방법

첨부 `pom.xml`에 선언된 환경: Java 17, Spring Boot 4.0.10, Spring AI 2.0.3. ZIP을 압축 해제한 후 `pom.xml`과 `mvnw.cmd`가 있는 폴더에서 PowerShell로 실행한다.

```powershell
$env:OPENAI_API_KEY = "발급받은_API_KEY"
.\mvnw.cmd spring-boot:run
```

콘솔 호출 실습은 일반 실행 대신 다음 명령으로 시작한다.

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--airunner"
```

실제 키 대신 예시 문자열을 그대로 쓰면 인증되지 않는다. API 호출에는 비용이 발생할 수 있다. 환경 변수는 앱을 실행하는 프로세스에 전달되어야 한다.

> 첨부 챕터 문서에는 pgvector와 Docker가 필요하다는 안내가 있지만, 이 ZIP의 실제 `pom.xml`에는 pgvector 의존성이 없다. 따라서 이번 TIL에는 Docker 실행을 필수 단계로 포함하지 않았다.

서버 기본 포트 8080 기준 테스트 경로:

| 요청 | 경로 | 예상 확인 결과 |
|---|---|---|
| GET | `/api/chat?message=Spring AI란?` | 일반 텍스트 응답 |
| GET | `/api/stream?question=Spring AI란?` | SSE 응답 조각 |
| GET | `/chat-stream.html` | 일반·스트리밍 비교 화면 |
| GET | `/api/chatmodelinfo` | 모델 구현 클래스 및 모델명 |
| GET | `/api/ask?question=Spring AI란?` | ChatModel 텍스트 응답 |
| POST | `/api/ask` | Question JSON을 받아 Answer JSON 반환 |
| GET | `/api/movies/one?title=기생충` | Movie 객체 |
| GET | `/api/movies/by-director?director=봉준호&count=3` | Movie 배열 |
| GET | `/api/movies/format` | 구조화 응답 형식 지시문 |
| GET | `/api/movies/raw-json-trap?title=기생충` | 원본 JSON 요청 응답 |
| GET | `/api/movies/raw-json-fixed?title=기생충` | 코드펜스 제외 요청 응답 |
| POST | `/api/chat/kenneth` | 대화 기억을 활용한 답변 |
| GET | `/api/chat/kenneth/stream?message=제 이름이 뭐라고 했죠?` | 기억을 활용한 SSE 응답 |

**실습 A — 일반 호출과 스트리밍 비교**

브라우저에서 `http://localhost:8080/chat-stream.html`을 열고 같은 질문을 입력한다. `스트리밍 질문`과 `일반 호출과 비교` 버튼을 각각 눌러 첫 조각 도착 시간, 전체 완료 시간, 받은 조각 수를 비교한다.

**실습 B — POST + JSON**

PowerShell에서 다음 명령을 실행한다.

```powershell
$body = @{ question = "What is Spring AI?" } | ConvertTo-Json
Invoke-RestMethod -Method Post `
  -Uri "http://localhost:8080/api/ask" `
  -ContentType "application/json" `
  -Body $body
```

예상 응답 구조: `{"answer":"AI가 생성한 답변"}`

**실습 C — 대화 ID 분리**

```powershell
Invoke-RestMethod -Method Post `
  -Uri "http://localhost:8080/api/chat/kenneth" `
  -ContentType "text/plain; charset=utf-8" `
  -Body "My name is Kenneth."

Invoke-RestMethod -Method Post `
  -Uri "http://localhost:8080/api/chat/kenneth" `
  -ContentType "text/plain; charset=utf-8" `
  -Body "What is my name?"

Invoke-RestMethod -Method Post `
  -Uri "http://localhost:8080/api/chat/guest" `
  -ContentType "text/plain; charset=utf-8" `
  -Body "What is my name?"
```

같은 ID에서는 Kenneth라는 이름을 기억할 수 있고, 새로운 ID에서는 앞선 대화가 전달되지 않는 것이 예상되는 동작이다. 이후 같은 `kenneth` ID의 스트리밍 URL에서도 이름을 질문해 비교한다.

※ 위 결과는 소스에 따른 예상 동작이다. 실제 서버 실행, OpenAI API 호출, 응답 시간 측정은 수행하지 않았다.

## 어려웠던 점 & 해결 과정

> 실제로 겪은 오류 기록은 제공되지 않았으므로, 아래는 강의에서 다룬 주의점과 복습 시 점검할 해결 과정이다.

| 문제 | 시도 | 해결 방법 | 교훈 |
|---|---|---|---|
| ChatClient와 ChatModel의 역할 혼동 | 호출 체인과 반환 타입 비교 | ChatClient는 편의 계층, ChatModel은 모델 계층으로 구분 | 같은 AI 호출도 추상화 수준이 다르다. |
| API Key 인증 오류(401) | 환경 변수와 실행 환경 확인 | 유효한 키를 앱 실행 환경에 전달 | 비밀 키를 코드에 직접 넣지 않는다. |
| 호출 한도 오류(429) | 오류 상세 메시지와 사용량 확인 | 속도 제한이면 간격 조절, 할당량 문제면 사용량·결제 확인 | 동일한 HTTP 상태라도 원인이 다를 수 있다. |
| JSON 파싱 실패 가능성 | 원문에서 코드펜스 확인 | 마크다운 제외 지시 또는 `entity()` 활용 | 응답 형식과 실제 데이터 모두 검증해야 한다. |
| 이전 대화를 기억하지 못하는 경우 | Advisor 및 conversationId 확인 | 같은 ID와 기억 기능이 설정된 Client 사용 | 대화 기억은 애플리케이션에서 관리한다. |
| 스트리밍 요청 오류 | URL과 파라미터 비교 | `/api/stream`에는 `question`, `/api/chat`에는 `message` 사용 | Controller의 요청 계약을 확인한다. |

## 내일 계획 & 아직 모르는 것

### 내일 이어서 할 내용
- [ ] ChatClient의 일반 호출과 스트리밍 코드를 직접 작성하고 차이를 확인한다.
- [ ] ChatModel에서 ChatResponse의 텍스트와 토큰 사용량을 추출해 본다.
- [ ] `entity(Movie.class)`와 `ParameterizedTypeReference<List<Movie>>`의 반환 결과를 비교한다.
- [ ] 대화 ID를 두 개로 나누어 기억이 분리되는지 테스트한다.
- [ ] `MAX_MESSAGES`를 10에서 2로 변경하여 이전 문맥이 사라지는 상황을 확인한다.
- [ ] `chat-stream.html`에서 첫 조각 도착 시간과 전체 완료 시간을 기록한다.

### 아직 흐릿한 것
- ChatClient의 Advisor가 요청 전후에 이력을 처리하는 구체적인 순서
- 제네릭 타입 소거와 ParameterizedTypeReference의 작동 원리
- Flux와 SSE가 각각 어떤 계층에서 어떻게 동작하는지
- 구조화 응답의 파싱 실패에 대한 예외 처리 및 재시도 전략

### 오늘의 핵심 요약

1. ChatClient는 AI 호출을 쉽게 만들어주고 ChatModel은 모델을 직접 호출하는 인터페이스이다.
2. `call()`은 완성된 응답을 한 번에, `stream()`은 생성되는 응답 조각을 순차적으로 전달한다.
3. `entity()`는 모델의 응답을 Java 객체로 변환하는 과정을 자동화한다.
4. LLM API의 대화 기억은 ChatMemory와 Advisor를 이용해 애플리케이션에서 구현한다.
5. conversationId는 대화를 구분하며 기억 윈도우가 커지면 비용이 늘어날 수 있다.
6. 스트리밍의 체감 응답 속도를 판단할 때 TTFT가 중요하다.