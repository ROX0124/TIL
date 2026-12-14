# [Backend Day 20] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.14 (월) | 과목: Spring AI (백엔드)

## 오늘 학습한 주제-
Spring AI / RAG 품질 평가, Tool Calling·MCP 및 멀티모달

- Section 6. RAG 품질 개선 – 튜닝과 평가
- Section 8. Tool Calling과 MCP
- Section 9. 멀티모달 – 이미지·음성 다루기

## 오늘 배운 것 — 나만의 언어로 설명

### 1. RAG 품질 개선 – 튜닝과 평가 (Section 6)

RAG(Retrieval-Augmented Generation)는 쉽게 말하면 AI가 질문에 답하기 전에 관련 문서를 먼저 찾아보고, 그 내용을 근거로 답변하도록 만드는 방식이다.

RAG를 적용했다고 해서 항상 정확한 답변이 나오는 것은 아니다. 필요한 근거를 제대로 찾았는지, 찾은 근거를 바탕으로 답변했는지를 나누어 확인해야 한다.

#### 1-1. 청킹(Chunking)과 검색 파라미터

청킹은 쉽게 말하면 긴 문서를 검색하기 좋은 작은 단위로 나누는 작업이다.

| 설정 | 장점 | 주의점 |
|---|---|---|
| 청크 200토큰 | 필요한 부분을 세밀하게 검색할 수 있음 | 조건이나 예외 조항이 잘려 문맥을 놓칠 수 있음 |
| 청크 500토큰 | 검색 정밀도와 문맥 유지 사이의 균형 | 문서 구조에 따라 적합성이 달라짐 |
| 청크 1000토큰 | 넓은 문맥을 유지할 수 있음 | 관련 없는 내용도 함께 전달될 수 있음 |
| 오버랩 약 20% (강의 예시) | 청크 경계의 문맥 손실을 줄임 | 중복 저장량 증가 |

검색 결과는 청크 크기 외에도 다음 설정에 영향을 받는다.

- `topK`: 유사도가 높은 문서를 최대 몇 개 가져올지 결정한다. 너무 크면 불필요한 근거와 토큰 사용량이 늘어날 수 있다.
- `similarityThreshold`: 검색 결과로 인정할 최소 유사도이다. 너무 높으면 정답 근거까지 제외될 수 있다.
- `filterExpression`: 문서의 종류, 청크 크기 등의 메타데이터를 이용해 검색 대상을 제한한다.

실습에서는 `collection=tuning`으로 다른 챕터와 데이터를 구분하고, `chunkSize`와 `category`를 이용하여 인사규정과 계약서의 검색 결과를 비교한다. 평가 단계에서는 인사규정만 사용한다.

#### 1-2. 하이브리드 검색과 Re-ranking

- 벡터 검색: 질문과 문서의 의미가 비슷한지를 기준으로 검색한다.
- 키워드 검색(BM25): 제품 코드, 오류 코드 등 정확한 문자열을 찾는 데 유리하다.
- 하이브리드 검색: 두 검색 결과를 결합해 각각의 약점을 보완한다. 강의에서는 RRF(Reciprocal Rank Fusion)를 순위 결합 방법으로 소개했다.
- Re-ranking: 1차 검색으로 넓게 수집한 후보들을 질문과의 관련성 기준으로 다시 정렬한다. 최종적으로 관련성이 높은 근거만 전달해 노이즈를 줄이는 방식이다.

하이브리드 검색과 Re-ranking은 강의에서 다룬 보완 기법이며, 이번 `chap06_rag_evaluation`의 핵심 구현은 벡터 검색 파라미터 조정과 평가이다.

#### 1-3. Evaluator와 Before/After 평가

Evaluator는 쉽게 말하면 AI가 생성한 답변이 적절한지 판단하는 평가 도구이다.

| 평가 도구 | 역할 |
|---|---|
| `RelevancyEvaluator` | 질문과 답변의 관련성을 판단 |
| `FactCheckingEvaluator` | 답변이 제공된 근거에 부합하는지 판단 |

LLM-as-a-Judge는 LLM에게 평가 역할을 맡겨 답변을 판정하는 방식이다. 평가하는 LLM도 틀릴 수 있으므로 실패 문항은 직접 확인할 필요가 있다.

실습 코드에서는 `RelevancyEvaluator`를 사용하고, 함정 문항은 정해진 응답 문구를 기준으로 별도 판정한다. `FactCheckingEvaluator`는 강의에서 소개된 개념이며 이 평가 서비스에는 적용되지 않았다.

평가 세트는 총 15문항으로 구성된다.

| 유형 | 문항 수 | 평가 목적 |
|---|---:|---|
| general(일반) | 9 | 문서에 명시된 내용을 찾는가 |
| boundary(경계) | 3 | 복합 조건이나 일상적인 표현을 이해하는가 |
| trap(함정) | 3 | 문서에 없는 내용을 지어내지 않는가 |

평가 흐름:

```text
질문 → VectorStore 검색 → 근거 유무 확인
  ├─ 근거 없음 → 정해진 응답 반환 (답변 생성 LLM 호출 생략)
  └─ 근거 있음 → ChatClient로 답변 생성
                         ↓
          EvaluationService로 평가 및 리포트 생성
```

#### 1-4. 청크 크기 500 vs 200 평가 결과

아래 수치는 ZIP에 포함된 `docs/chap06_eval_실험1.json`, `docs/chap06_eval_실험2.json`, `docs/chap06_eval_실험결과.md`에서 확인한 저장 결과이다. `topK=4`, `threshold=0.0`을 고정하고 청크 크기만 변경한 실험이다.

| 평가 지표 | Before (500) | After (200) |
|---|---:|---:|
| 전체 통과율 | 13/15 (87%) | 13/15 (87%) |
| 일반 질문 | 8/9 (89%) | 9/9 (100%) |
| 경계 질문 | 2/3 (67%) | 1/3 (33%) |
| 함정 질문 | 3/3 (100%) | 3/3 (100%) |
| 근거 적중률 | 12/12 (100%) | 11/12 (92%) |
| 평균 근거 토큰(근사치) | 1,032 | 380 |
| 실패 문항 | G08, B03 | B02, B03 |

- 전체 통과율은 같지만 평균 근거 토큰은 약 63% 줄었다. 이 수치는 근거 텍스트의 글자 수를 이용한 근사값이며 실제 전체 API 토큰이나 청구 비용은 아니다.
- B02(입사 한 달 후 재택근무 가능 여부)는 이전에는 통과했지만 청크 크기를 줄인 후 실패했다. 실험 리포트는 관련 조건이 분리된 것을 원인으로 추정한다.
- B03(병가 기간의 급여)은 두 실험 모두 실패했지만, 500에서는 생성 실패, 200에서는 검색 실패로 기록되었다.
- G08(장비 교체 주기)은 Before에서도 4년이라고 답했지만 평가기가 실패로 판정했다. 평가 LLM도 오판할 수 있다는 사례이다.

청크 500에서는 인사규정 청크가 4개이고 topK도 4여서 전체 문서가 근거로 들어갔다는 점도 중요하다. 근거 적중률 100%가 곧 검색 정밀도 100%를 의미하지는 않는다.

결국 RAG 튜닝은 단순히 전체 점수를 높이는 것이 아니라, 검색 품질과 근거 토큰 사용량, 새롭게 실패한 문항(회귀)을 함께 비교하는 작업이다.

### 2. Tool Calling과 MCP (Section 8)

#### 2-1. Tool Calling(Function Calling)

Tool Calling은 쉽게 말하면 AI가 자체 지식만으로 답하지 않고, 필요한 경우 애플리케이션에 등록된 기능을 사용하도록 요청하는 방식이다.

```text
사용자 질문
 → 도구 명세와 질문을 LLM에 전달
 → LLM이 사용할 도구와 인자를 판단
 → Spring AI가 도구 실행
 → 실행 결과를 LLM에 전달
 → 최종 답변 생성
```

LLM이 Java 메서드를 직접 실행하는 것이 아니다. 실행 권한은 애플리케이션에 있고, 도구를 한 번 호출하는 기본 흐름에서는 LLM 요청이 판단과 최종 답변 생성으로 두 번 발생한다.

- `@Tool`: Java 메서드를 LLM이 사용할 수 있는 도구로 노출한다.
- `@ToolParam`: 도구가 받는 인자의 의미를 설명한다.
- `description`: LLM이 언제 해당 도구를 선택할지 판단하는 명세이다.
- `defaultTools()`: ChatClient에서 사용할 도구를 등록한다.

실습 소스의 `WeatherTools`는 실제 날씨 API가 아니라 서울·부산·제주의 고정 데이터를 사용한다. `OrderTools`도 실제 DB가 아닌 데모용 Map을 사용한다. 따라서 외부 API/DB를 실제로 연동한 것과는 구분해야 한다.

#### 2-2. Tool Calling의 보안

`OrderTools`에서는 사용자 ID를 LLM이 임의로 전달하지 못하게 하고, 서버의 `demo.current-user` 설정을 기준으로 본인의 주문만 검색한다. 실제 서비스에서는 인증된 사용자 정보를 기준으로 권한을 검증해야 한다.

- 권한: Tool 내부에서 검증한다.
- 부수효과: 주문 취소처럼 데이터를 변경하는 작업은 사람의 확인(HITL)을 거친다.
- 입력 검증: 잘못된 인자나 프롬프트 인젝션으로 인한 오용을 방지한다.
- 비용·루프: 최대 호출 횟수와 타임아웃을 고려한다.
- 관측성: 어떤 도구가 호출되었는지 로그를 남긴다.

#### 2-3. MCP(Model Context Protocol)

MCP는 쉽게 말하면 여러 AI 애플리케이션이 외부 도구를 공통된 방식으로 연결할 수 있게 하는 표준 규격이다. 강의의 USB 비유처럼, 도구마다 새로운 연동 방식을 만드는 부담을 줄인다.

| 구성 | 역할 |
|---|---|
| MCP Host | AI 애플리케이션 본체 (Spring Boot 앱) |
| MCP Client | Host 내부에서 MCP Server와 통신 |
| MCP Server | 파일시스템, DB, API 등의 도구 제공 |

```text
MCP Server 연결 → tools/list로 도구 발견
 → LLM에 도구 명세 제공 → tools/call로 호출
 → 결과를 답변에 반영
```

강의에서는 stdio와 HTTP/SSE 연결 방식을 소개했다. 실습은 Node.js의 `npx`로 filesystem MCP 서버를 실행하는 stdio 방식이며 `mcp-docs/`가 접근 대상 폴더이다.

| 구분 | @Tool 직접 구현 | MCP 서버 연결 |
|---|---|---|
| 도구 제공 | Java 메서드 작성 | 서버가 제공하는 도구 사용 |
| 도구 발견 | 앱 코드에서 등록 | 런타임에 서버로부터 발견 |
| 적합한 경우 | 한 애플리케이션에서 사용하는 기능 | 여러 앱이나 팀이 공유하는 기능 |
| 운영 | 별도 도구 서버 불필요 | 서버 배포·인증·모니터링 고려 |

MCP를 사용해도 도구 실행 과정의 권한 관리가 사라지는 것은 아니다. 파일 읽기 전용 사용 의도는 프롬프트뿐 아니라 실제 노출 도구 및 파일 권한 설정에서도 보장해야 한다.

#### 2-4. RAG와 Tool Calling의 차이

RAG는 규정이나 매뉴얼처럼 문서에 있는 지식을 찾아오고, Tool Calling은 주문 상태나 날씨처럼 외부 기능을 실행해 데이터를 가져올 수 있다. MCP는 이런 도구를 여러 애플리케이션과 표준 방식으로 연결하기 위한 규격이다. 정적인 문서 근거와 동적인 조회 결과를 함께 활용할 수 있다는 것이 강의의 조합 패턴이다.

### 3. 멀티모달 – 이미지·음성 다루기 (Section 9)

멀티모달은 쉽게 말하면 텍스트뿐 아니라 이미지, 음성처럼 서로 다른 형태의 데이터를 AI로 처리하는 방식이다.

| 기능 | 입력 → 출력 | Spring AI 구성 |
|---|---|---|
| 이미지 생성 | 텍스트 → 이미지 | `ImageModel` |
| Vision | 이미지와 텍스트 → 설명 또는 객체 | `ChatClient` + `media()` |
| STT(Speech-to-Text) | 음성 → 텍스트 | `OpenAiAudioTranscriptionModel` |
| TTS(Text-to-Speech) | 텍스트 → 음성 | `OpenAiAudioSpeechModel` |

#### 3-1. 이미지 생성과 Vision

- 이미지 생성은 프롬프트와 옵션을 `ImagePrompt`로 묶어 `ImageModel.call()`을 호출한다. 실습 코드는 URL 응답을 반환하거나 Base64 응답을 PNG로 디코딩하여 `uploads/`에 저장한다.
- `UploadResourceConfig`는 `/images/**` 요청을 저장 폴더와 연결한다. 원격 이미지 URL은 만료될 수 있어 실무에서는 저장 방식을 고려해야 한다.
- Vision은 `media()`를 이용해 텍스트와 이미지를 함께 전달하여 이미지 내용을 분석하는 기능이다.
- `.entity(Receipt.class)`를 사용하면 영수증에서 상호명, 날짜, 총액, 품목 목록을 추출하여 Java 객체로 받을 수 있다. 읽을 수 없는 항목은 지어내지 않고 null로 두도록 지시한다.

#### 3-2. STT와 TTS

STT는 음성 파일을 텍스트로 바꾸는 기능이고, TTS는 반대로 텍스트를 음성으로 바꾸는 기능이다.

실습에서는 STT의 인식 언어를 `ko`로 지정하고, TTS의 음성 데이터를 MP3 파일로 내려준다. `MultimodalController`에서 입력 파일의 형식과 빈 값 등을 확인하고 잘못된 입력은 모델 호출 없이 HTTP 400으로 반환한다.

#### 3-3. 실무 적용: 콜센터 녹취 분석

강의 자료 10~11페이지에서는 다음과 같은 조합 파이프라인을 제시했다.

```text
녹취 수집 → STT → 전처리(화자 구분·용어 사전·개인정보 마스킹)
 → RAG 검색(매뉴얼·규정) → 구조화 판정(평가 점수·근거)
 → 리포트(상담사별 집계·감사 로그)
```

STT의 오인식이 이후 검색과 판정에 영향을 줄 수 있으므로 전처리 품질이 중요하다. 이미지 생성 비용, 이미지 해상도, 민감한 정보의 마스킹과 보관 정책도 고려해야 한다.

위 콜센터 파이프라인은 강의의 설계 사례이며, 현재 실습 소스는 각 멀티모달 API를 개별 구현한 형태이다.

## 오늘 직접 작성한 코드

> 아래는 금일 학습 범위에 해당하는 ZIP의 실제 코드에서 핵심 부분을 발췌한 복습용 코드이다. 해당 커밋에서 직접 작성한 줄과 이전 코드의 구분 및 개인 실행 여부는 확인하지 못했다. 코드는 독립 실행 파일이 아닌 기존 클래스 내부의 일부이다.

### 1. RAG 검색 및 평가

**`chap06_rag_evaluation/tuning/TuningService.java` – 검색 설정 적용**

```java
List<Document> found = vectorStore.similaritySearch(SearchRequest.builder()
        .query(question)
        .topK(topK)
        .similarityThreshold(threshold)
        .filterExpression(filter.build())
        .build());
```

`SearchRequest`에서 검색 질문과 반환 개수, 최소 유사도, 필터를 설정한다. `similaritySearch()`는 조건에 맞는 근거 문서 목록을 반환한다.

**`chap06_rag_evaluation/eval/RagAnswerService.java` – 근거가 없는 경우 처리**

```java
if (docs.isEmpty()) {
    return new RagAnswer(question, NOT_FOUND_ANSWER, List.of(), 0);
}
```

근거가 없으면 답변 생성 모델을 호출하지 않고 정해진 문구를 반환한다. 질문 임베딩과 검색 비용까지 없어지는 것은 아니다.

**`chap06_rag_evaluation/eval/EvaluationService.java` – 답변 관련성 평가**

```java
EvaluationRequest req = new EvaluationRequest(evalQuestion.question(), ragAnswer.evidences(), ragAnswer.answer());
EvaluationResponse res = relevancyEvaluator.evaluate(req);
pass = res.isPass();
```

질문, 검색된 근거, 생성된 답변을 평가기에 전달하고 통과 여부를 확인한다.

### 2. Tool Calling과 MCP

**`chap08_tool_mcp/controller/ToolController.java` – 도구 등록**

```java
this.toolChatClient = builder.clone()
        .defaultSystem(SYSTEM_PROMPT)
        .defaultTools(weatherTools, orderTools)
        .build();

this.plainChatClient = builder.clone().build();
```

도구가 등록된 ChatClient와 등록되지 않은 ChatClient를 분리하여 같은 질문의 답변을 비교할 수 있다.

**`chap08_tool_mcp/tools/OrderTools.java` – 본인 주문만 조회**

```java
return ORDER_DB.getOrDefault(currentUser, List.of()).stream()
        .filter(o -> o.id().equalsIgnoreCase(orderId.trim()))
        .findFirst()
        .map(o -> "%s (%s): %s".formatted(o.id(), o.product(), o.status()))
        .orElse(MSG_NOT_MINE.formatted(orderId));
```

전체 주문이 아닌 현재 사용자에게 속한 주문 목록을 대상으로 검색한다. 다른 사용자의 주문번호를 알아도 조회할 수 없도록 제한한다.

**`chap08_tool_mcp/controller/McpController.java` – MCP 도구 등록**

```java
ChatClient chatClient = builder.clone()
        .defaultSystem(SYSTEM_PROMPT)
        .defaultTools(mcpTools)
        .build();
String answer = chatClient.prompt().user(q).call().content();
```

`ToolCallbackProvider`로 전달받은 MCP 도구를 ChatClient에 등록한다. PDF 12페이지는 `defaultToolCallbacks()` 예시를 사용하지만, ZIP의 실습 코드는 `defaultTools()`를 사용하므로 실제 코드 기준으로 복습한다.

### 3. 멀티모달

**`chap09_multimodal/service/ImageGenService.java` – 이미지 생성**

```java
ImageResponse res = imageModel.call(new ImagePrompt(prompt,
        OpenAiImageOptions.builder()
                .model(modelName)
                .quality(quality)
                .size(IMAGE_SIZE)
                .build()));
```

이미지 모델, 품질, 크기를 지정하고 생성 요청을 전달한다.

**`chap09_multimodal/service/VisionService.java` – 영수증 정보 추출**

```java
return chatClient.prompt()
        .system(RECEIPT_SYSTEM_PROMPT)
        .user(u -> u.text(RECEIPT_USER_PROMPT).media(mimeType, image))
        .call()
        .entity(Receipt.class);
```

`media()`로 이미지를 전달하고 `.entity()`로 응답을 구조화된 객체에 매핑한다.

```java
public record Receipt(
        String storeName,
        String date,
        Integer totalAmount,
        List<String> items
) {}
```

`Integer`를 사용하면 금액을 읽을 수 없는 경우 null을 표현할 수 있다.

**`chap09_multimodal/service/AudioService.java` – STT / TTS**

```java
var options = OpenAiAudioTranscriptionOptions.builder()
        .model(transcriptionModelName)
        .language(LANGUAGE_KO)
        .responseFormat(AudioResponseFormat.TEXT)
        .build();

return transcriptionModel
        .call(new AudioTranscriptionPrompt(audio, options))
        .getResult()
        .getOutput();
```

```java
public byte[] speak(String text) {
    log.info("[TTS] speak - {}자", text.length());
    return speechModel.call(text);
}
```

STT는 음성 리소스를 텍스트로 변환하고, TTS는 텍스트를 MP3 바이트 배열로 변환한다.

### 4. 복습용 실행 및 확인 방법

프로젝트 루트에서 Docker Desktop을 실행하고 `OPENAI_API_KEY`를 환경 변수로 설정한 뒤 아래 명령을 사용한다. MCP 실습에는 Node.js와 `npx`가 추가로 필요하다.

```powershell
.\mvnw.cmd spring-boot:run
```

MCP를 활성화하여 실행할 때 (기존 앱 종료 후):

```powershell
$env:MCP_ENABLED = "true"
.\mvnw.cmd spring-boot:run
```

아래는 컨트롤러와 실습 문서를 기반으로 정리한 **재실행 시 확인할 항목**이며, 새로 API를 실행해 얻은 결과는 아니다.

| Method | API | 확인할 내용 |
|---|---|---|
| POST | `/api/tuning/ingest-all` | 200/500/1000 청크 적재 |
| GET | `/api/tuning/compare?q=...` | 청크 크기별 검색 결과 |
| GET | `/api/tuning/search?q=...&topK=4&threshold=0.25&chunkSize=500` | 검색된 근거 개수와 점수 |
| POST | `/api/eval/run` | 통과율, 근거 적중률, 토큰 근사치, 실패 문항 |
| GET | `/api/tool/ask?q=서울 날씨 어때?` | 고정 날씨 데이터 활용 |
| GET | `/api/tool/ask-notool?q=서울 날씨 어때?` | 도구 없는 답변과 비교 |
| GET | `/api/tool/ask?q=ORD-7701 주문 상태 알려줘` | 다른 사용자의 주문 조회 제한 |
| GET | `/api/mcp/ask?q=회의록에서 다음 배포일을 알려줘` | MCP 도구를 통한 회의록 조회 |
| GET | `/api/image?prompt=...` | 이미지 URL 또는 로컬 저장 경로 |
| POST | `/api/vision/describe` | 이미지 설명 |
| POST | `/api/vision/receipt` | 영수증 정보 객체 |
| POST | `/api/stt` | 음성에서 추출된 텍스트 |
| GET | `/api/tts?text=...` | MP3 파일 다운로드 |

기본 주소는 `http://localhost:8080`이다. POST 파일 업로드 예시는 PowerShell에서 다음과 같이 실행할 수 있다.

```powershell
curl.exe -F "file=@samples/emart.png" http://localhost:8080/api/vision/receipt
curl.exe -F "file=@samples/speech.mp3" http://localhost:8080/api/stt
```

이미지 생성 및 15문항 전체 평가에는 API 호출 비용이 발생할 수 있으므로 반복 실행에 주의한다.

## 어려웠던 점 & 해결 과정

> 개인적으로 발생한 오류 기록은 제공되지 않아, 실습 자료에서 확인한 문제와 해결 원리를 중심으로 정리했다.

### 1. 청크 크기를 줄였는데 전체 통과율이 달라지지 않는 이유

- 문제: 청크 500과 200의 전체 통과율이 모두 87%라서 개선 여부를 단일 점수로 판단하기 어렵다.
- 시도: 저장된 두 평가 리포트의 유형별 통과율, 근거 적중률, 평균 근거 토큰, `failedIds`를 비교한다.
- 해결: 200에서는 토큰 사용량이 감소했지만 경계 질문의 통과율이 하락하고 B02에서 회귀가 발생했음을 확인한다.
- 교훈: 전체 평균뿐 아니라 개별 문항과 실패 원인을 함께 봐야 한다.

### 2. LLM이 직접 도구를 실행한다고 혼동하기 쉬운 문제

- 문제: 도구 선택과 도구 실행의 주체를 구분하기 어렵다.
- 시도: `ToolController`의 `defaultTools()`와 `OrderTools`의 실제 조회 로직을 비교한다.
- 해결: LLM은 도구 호출을 요청하고 Spring AI 및 애플리케이션이 실제 메서드를 실행한다는 흐름으로 정리한다.
- 교훈: 권한 검증과 입력 검증을 LLM에게 맡기지 않는다.

### 3. 멀티모달 모델별 사용 방법의 차이

- 문제: 이미지와 음성은 일반 ChatClient와 전혀 다른 방식으로 처리해야 하는 것처럼 보인다.
- 시도: `ImageGenService`, `VisionService`, `AudioService`의 입력과 반환 타입을 비교한다.
- 해결: 모델 주입과 호출이라는 공통 패턴을 기준으로 각 모달의 차이를 정리한다.
- 교훈: 모델 호출 자체뿐 아니라 파일 형식 검증과 결과 데이터 처리 방식도 중요하다.

## 내일 계획 & 아직 모르는 것

- RAG: `topK=6` 또는 `threshold=0.25`를 한 번에 하나씩 적용해 경계 문항과 함정 문항의 변화를 비교하기.
- Tool Calling: `@Tool`, `@ToolParam`, `defaultTools()` 코드와 주문 권한 검증 흐름을 직접 타이핑하여 복습하기.
- MCP: 활성화 설정과 `ToolCallbackProvider`의 역할, 런타임 도구 발견 과정을 다시 확인하기.
- 멀티모달: 영수증을 `Receipt` 객체로 변환하는 과정과 TTS → STT 왕복을 실행해 비교하기.
- 아직 흐릿한 것: 적절한 청크 크기와 유사도 임계값을 선택하는 기준, 하이브리드 검색과 Re-ranking의 실제 구현 방법, MCP 서버의 접근 권한 관리.

---

### 참고 자료

- `S06_RAG품질개선_튜닝과평가.pdf` (5~14페이지: 청킹, 검색 파라미터, 하이브리드 검색, Re-ranking, Evaluator, Before/After)
- `S08_ToolCalling과MCP.pdf` (5~13페이지: Tool Calling 실행 흐름, 보안, MCP 구조 및 연결)
- `S09_멀티모달_이미지음성.pdf` (4~11페이지: 이미지 생성, Vision, STT, TTS, 콜센터 분석 파이프라인)
- `Spring_AI-main (2).zip`: `src/main/java/dev/first/myspringaiproject/chap06_rag_evaluation/`, `chap08_tool_mcp/`, `chap09_multimodal/` 및 관련 `docs/`의 실습 가이드와 저장된 평가 리포트.
