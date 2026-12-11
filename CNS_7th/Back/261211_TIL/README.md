# [Backend Day 19] LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.11 (금) | 과목: Spring AI (백엔드)

## 오늘 학습한 주제
- Spring AI / Prompt Engineering, RAG(검색 증강 생성)

학습 범위: Section 3. Prompt Engineering → Section 4. RAG 개념과 Vector Store 기초 → Section 5. Spring AI로 RAG 파이프라인 구축

## 오늘 배운 것 — 나만의 언어로 설명

### 1. Prompt Engineering (프롬프트 엔지니어링)

#### 1-1. Prompt란?

Prompt(프롬프트)는 쉽게 말하면 **AI에게 어떤 일을 어떻게 수행할지 알려 주는 지시문**이다.

같은 AI 모델을 사용하더라도 역할, 결과물의 형식, 지켜야 할 조건을 어떻게 전달하느냐에 따라 답변의 품질이 달라진다. 따라서 프롬프트도 프로그램 코드처럼 관리하고 테스트해야 한다.

| 구분 | Before | After |
| --- | --- | --- |
| 역할 | 지정하지 않음 | 경제 뉴스 에디터 |
| 형식 | 기사 요약 | 정확히 3개의 불릿, 각 40자 이내 |
| 제약 | 없음 | 의견·전망 제외, 기사에 없는 내용 추가 금지 |
| 예상 결과 | 답변 길이와 형식이 달라질 수 있음 | 상대적으로 일관된 답변 |

강의 코드의 `/api/s03/simple/summary`는 같은 기사에 두 프롬프트를 적용한 뒤 줄 수, 불릿 개수, 최대 줄 길이, 의견 관련 표현 포함 여부 등을 비교한다. 형식을 지정한다고 항상 준수하는 것은 아니므로 결과 검증도 필요하다.

#### 1-2. System, User, Assistant의 차이

| 역할 | 의미 | 예시 |
| --- | --- | --- |
| System | 개발자가 정한 AI의 역할과 행동 규칙 | 사내 규정에 근거해서만 한국어로 답변 |
| User | 사용자가 전달하는 질문이나 데이터 | 연차는 며칠 전에 신청해야 하나요? |
| Assistant | AI의 응답 또는 이전 응답 이력 | 연차 사용 예정일 3일 전까지 신청해야 합니다. |

System Prompt를 작성할 때는 **역할(Role), 형식(Format), 제약(Constraint), 말투(Tone)**를 구체적으로 정한다. 사용자 입력은 System 규칙에 섞지 않고 User 채널로 전달하는 것이 기본이다.

#### 1-3. PromptTemplate과 외부 파일 관리

`PromptTemplate`은 쉽게 말하면 **미리 만들어 놓은 프롬프트 양식에 필요한 값을 채워 넣는 기능**이다.

예를 들어 `당신은 {role}입니다.`의 `{role}`에 `여행 전문가`를 넣으면 같은 템플릿을 다른 역할이나 질문에도 재사용할 수 있다.

- `render(Map.of(...))`: 변수를 치환하여 문자열(String)을 반환한다.
- `create(Map.of(...))`: 변수를 치환하여 ChatClient에 전달할 Prompt를 생성한다.
- `askByConcat()`: `+`로 문자열을 연결하는 비교용 안티패턴이다. 지시 구조와 데이터가 섞여 수정과 관리가 어려워진다.

`.st` 파일로 프롬프트를 분리하면 Java 로직을 수정하지 않고도 지시문을 관리할 수 있고, Git을 통한 변경 이력 추적과 코드 리뷰가 쉬워진다.

실제 파일 위치는 `src/main/resources/prompts/`이다. `PromptFileService`의 `ask(service, question)`은 외부 `system.st` 파일의 `{service}`를 `render()`로 치환한다. 반면 `ask(question)`은 Resource를 직접 전달하므로 해당 변수가 치환되지 않는 비교용 코드이다.

주의: 템플릿을 사용한다는 사실만으로 Prompt Injection을 완전히 방지할 수는 없다.

#### 1-4. Zero-shot, Few-shot, Chain-of-Thought(CoT)

| 기법 | 쉽게 말하면 | 적합한 상황 |
| --- | --- | --- |
| Zero-shot | 예시 없이 지시만 전달 | 일반적인 분류·요약 |
| Few-shot | 정답 예시를 몇 개 보여 준 뒤 수행 | 정해진 형식의 응답, 도메인 특수 분류 |
| CoT | 여러 조건을 단계별로 검토하도록 요청 | 복합 계산, 조건이 여러 개인 판단 |

Few-shot 실습에서는 긍정·부정 리뷰 예시 2개를 제공해 답변을 한 단어로 유도한다. 설명만 주는 것보다 원하는 출력 형태를 예시로 보여 주는 것이 효과적일 수 있다.

CoT 실습의 놀이공원 요금 문제를 직접 계산하면 다음과 같다.

```text
어린이 1명: 8,000원
성인 2명: (15,000 - 2,000) × 2 = 26,000원
경로 1명: 6,000원
합계: 40,000원
4인 이상 할인 10%: 4,000원
최종 결제 금액: 36,000원
```

단계를 나누어 조건을 검토하면 계산 오류를 줄이고 결과를 확인하기 쉽다. 다만 출력이 길어져 비용과 응답 시간이 증가할 수 있으므로 모든 문제에 적용할 필요는 없다.

#### 1-5. 토큰과 비용, 한국어 프롬프트 전략

토큰(Token)은 쉽게 말하면 AI 모델이 텍스트를 처리할 때 사용하는 단위이다. 한 글자가 항상 한 토큰인 것은 아니다.

| 구분 | 의미 |
| --- | --- |
| Prompt tokens | 모델에 전달한 입력 토큰 수(시스템 지시, 질문 등) |
| Completion tokens | 모델이 생성한 출력 토큰 수 |
| Total tokens | 입력과 출력 토큰의 합계 |

실습에서는 `PromptCaller`가 `ChatResponse`의 메타데이터에서 토큰 사용량을 가져와 비교한다. 시스템 프롬프트가 매번 전달되므로 의미와 규칙을 유지하면서 불필요한 문장을 줄이는 것이 비용 절감에 도움이 된다.

한국어 서비스에서는 출력 언어를 명시하고, 한국어 지시와 영어 지시 + 한국어 답변 조합을 비교할 수 있다. 한국어의 토큰 소비량은 모델과 문장에 따라 다르므로 실제 사용량을 측정하여 판단해야 한다.

강의 PDF p.17의 V1~V4 실험은 기본 지시 → 역할 추가 → 형식·제약 추가 → Few-shot 추가 순서로 같은 기사를 비교한다. PDF는 각 버전 3회 실행을 권장하며, ZIP의 `/api/s03/lab/prompt-versions`는 기본 `runs=2`이므로 3회 비교하려면 `runs=3`을 지정한다. 형식 일관성, 핵심 포착, 분량 준수가 평가 기준이다.

#### 1-6. Prompt Injection과 3중 방어

Prompt Injection은 쉽게 말하면 **사용자가 AI에게 전달하는 입력을 이용하여 기존 시스템 지시를 무시하게 하거나, 원래 허용되지 않은 응답을 유도하는 공격**이다.

SQL Injection과 마찬가지로 데이터로 취급해야 할 외부 입력이 지시나 명령처럼 해석될 수 있다는 문제가 있다.

```text
사용자 입력
    ↓
1차 입력 검증: 의심 패턴, 입력 길이 등 확인
    ↓
2차 System Prompt 방어: 규칙 변경·내부 지시 공개 요구 거부
    ↓
3차 출력 검증: 금지 표현, 내부 지시 조각 등 유출 여부 확인
    ↓
사용자에게 응답
```

`skipInputCheck=true`는 1차에서 탐지된 입력도 차단하지 않고 2·3차 방어를 관찰하기 위한 강의용 옵션이다. 운영 환경에서 입력 검증을 끄는 용도로 사용하면 안 된다.

ZIP의 `PromptInjectionService`는 방어 전후를 비교하기 위해 방어 없는 모델을 먼저 호출한다. 따라서 실습 전체로 보면 1차 차단 시에도 비교군의 API 호출 비용은 발생할 수 있다. 정규식과 시스템 프롬프트, 금지 문구 검사는 최소 구현이므로 완전한 보안을 보장하지 않는다.

---

### 2. RAG(Retrieval-Augmented Generation) 개념과 Vector Store

#### 2-1. RAG가 필요한 이유

RAG(검색 증강 생성)는 쉽게 말하면 **AI가 질문에 답하기 전에 관련 문서를 찾아보고, 그 내용을 근거로 답하도록 만드는 방법**이다.

일반 LLM은 학습 이후의 정보나 회사 내부 문서를 알지 못할 수 있다(지식 컷오프). 또한 모르는 정보를 그럴듯하게 생성할 수 있다(환각, Hallucination).

강의 PDF p.7에서는 일반 LLM을 닫힌 책 시험, RAG를 오픈북 시험에 비유한다. RAG는 모델을 다시 학습시키는 대신 필요한 자료를 검색해서 제공한다. 모델의 역할은 정보를 전부 외우는 것이 아니라, 찾아낸 자료를 이해하고 답변을 구성하는 것이다.

| 구분 | 문서 전체를 프롬프트에 넣기 | Fine-tuning | RAG |
| --- | --- | --- | --- |
| 방법 | 질문할 때 전체 문서 전달 | 모델 가중치 추가 학습 | 질문과 관련된 문서만 검색 후 전달 |
| 최신 정보 | 매번 문서를 교체 | 재학습 필요 | 문서 갱신 및 재적재 후 반영 |
| 적합한 목적 | 짧은 자료, 일회성 질문 | 말투·응답 형식·도메인 스타일 | 사내 문서 Q&A, 지식 검색 |
| 주요 부담 | 입력 길이와 비용 | 학습 및 반복 학습 비용 | 검색·저장 인프라와 검색 품질 관리 |

RAG도 잘못된 문서를 검색하거나 근거를 잘못 읽으면 틀릴 수 있으므로 환각을 완전히 없애지는 못한다.

#### 2-2. RAG 파이프라인의 두 가지 흐름

RAG는 질문을 받기 전에 자료를 준비하는 **적재(Ingestion)**와 질문이 들어올 때 실행하는 **검색(Retrieval) 및 생성(Generation)**으로 구분한다.

```text
[사전 적재]
PDF / TXT 문서
 → DocumentReader (문서 읽기)
 → TextSplitter (청킹)
 → EmbeddingModel (숫자 벡터로 변환)
 → VectorStore (저장)

[실시간 질의]
사용자 질문
 → 질문 임베딩
 → VectorStore 유사도 검색 (Top-K)
 → 검색 문서를 Prompt의 근거(Context)에 주입
 → LLM 답변 생성
```

핵심은 문서와 질문을 동일한 임베딩 모델로 같은 벡터 공간에 표현하여 비교할 수 있게 하는 것이다. 적재와 질문 시점에 서로 호환되지 않는 모델을 사용하면 검색 결과를 신뢰하기 어렵다.

#### 2-3. Embedding과 코사인 유사도

Embedding(임베딩)은 쉽게 말하면 **텍스트의 의미를 숫자 배열(벡터)로 표현하는 작업**이다. 의미가 비슷한 문장을 가까운 위치에 표현하도록 학습된 모델을 사용한다.

예를 들어 '연차 신청'과 '휴가 내는 방법'은 글자가 다르더라도 의미가 유사하므로 키워드가 일치하지 않아도 관련 문서를 찾을 수 있다.

코사인 유사도는 두 벡터의 방향이 얼마나 비슷한지 나타낸다.

```text
cosine similarity = (A · B) / (||A|| × ||B||)
cosine distance   = 1 - cosine similarity
```

유사도는 높을수록, 코사인 거리는 낮을수록 두 벡터가 가깝다. PDF p.10의 고양이/강아지/동물/자동차 점수는 원리 설명용 예시이며 실제 실습에서 측정한 수치가 아니다.

- `Top-K`: 유사도가 높은 문서를 최대 K개 가져오는 설정이다.
- `similarityThreshold`: 관련성이 너무 낮은 문서를 제외하기 위한 유사도 기준선이다.
- 기준선을 너무 높이면 필요한 근거가 빠지고, 너무 낮으면 관련 없는 근거가 포함될 수 있다.
- 점수 절대값만으로 정답을 판정하지 말고 문서 순위와 점수 차이, 실제 정답 문서의 포함 여부를 같이 확인한다. 내 데이터로 기준선을 보정하는 것을 캘리브레이션(Calibration)이라고 한다.

#### 2-4. Chunking(청킹)

청킹은 쉽게 말하면 **긴 문서를 검색하기 좋은 작은 단위(Chunk)로 나누는 과정**이다.

문서 전체를 하나의 벡터로 변환하면 여러 주제의 의미가 섞이고, 전체 문서를 프롬프트에 전달하면 컨텍스트 한계와 토큰 비용 문제가 발생한다.

| 청크 크기 | 장점 | 단점 |
| --- | --- | --- |
| 작음 | 질문과 관련된 부분을 정밀하게 찾기 쉬움 | 문장이 끊기거나 앞뒤 조항이 분리될 수 있음 |
| 큼 | 앞뒤 문맥을 보존하기 쉬움 | 불필요한 정보가 함께 검색될 수 있음 |

강의 ZIP의 `ChunkingDemo`는 같은 문서를 200 / 500 / 1000 토큰으로 분할하여 청크 개수와 평균 글자 수, 미리보기를 출력한다. MiniRagDemo는 400 토큰, S05 파이프라인은 기본 500 토큰을 사용한다.

Overlap(오버랩)은 인접 청크에 일부 내용을 겹쳐 문맥 단절을 줄이는 개념이다. 제공 코드의 `TokenTextSplitter` 설정에는 별도 오버랩 크기가 지정되어 있지 않으며, `withKeepSeparator(true)`는 구분자를 유지하는 설정이다. 청크의 적정 크기는 문서 성격과 실제 검색 결과를 보고 결정해야 한다.

#### 2-5. Vector Store와 임베딩 모델 선택

Vector Store는 쉽게 말하면 **텍스트를 변환한 벡터를 저장하고, 질문 벡터와 가까운 데이터를 찾아 주는 저장소**이다. 일반적인 RDB 검색은 정확한 값이나 문자열 조건에 적합하고, 벡터 검색은 의미 기반 검색에 적합하다.

| 저장소 | 특징 | 강의에서의 활용 |
| --- | --- | --- |
| SimpleVectorStore | 메모리 기반, 별도 DB 없이 원리 확인 가능 | S04 미니 RAG |
| pgvector | PostgreSQL 확장, 관계형 데이터와 벡터를 함께 관리 | S05 문서 적재 및 질의 API |
| Qdrant, Milvus, Pinecone 등 | 벡터 검색에 특화된 저장소 | 대규모·고성능 환경의 선택지 |

Spring AI의 `VectorStore` 인터페이스를 사용하면 구현체가 달라져도 `add()`와 `similaritySearch()` 같은 핵심 메서드를 공통으로 사용할 수 있다.

임베딩 모델은 한국어 검색 성능, 외부 데이터 전송 가능 여부, 비용과 운영 부담을 고려하여 선택한다. 강의에서는 OpenAI의 `text-embedding-3-small`을 사용하고, 다국어 오픈소스 모델(multilingual-e5, BGE-M3 등)도 선택지로 비교한다.

벡터 검색은 제품 코드, 오류 코드처럼 정확하게 일치해야 하는 데이터에는 약할 수 있다. Top-K에 정답이 반드시 들어가는 것도 아니다. 이후 하이브리드 검색(키워드 + 벡터), Re-ranking(검색 결과 재정렬), 평가를 통해 개선할 필요가 있다.

#### 2-6. Spring AI RAG 주요 클래스

| 클래스 / 인터페이스 | 역할 |
| --- | --- |
| `Document` | 문서 본문과 메타데이터를 담는 객체 |
| `TextReader` / `PagePdfDocumentReader` | TXT/PDF에서 Document 생성 |
| `TokenTextSplitter` | 토큰 기준으로 Document 분할 |
| `EmbeddingModel` | 텍스트를 벡터로 변환 |
| `VectorStore` | 벡터 적재 및 유사도 검색 |
| `SearchRequest` | 질문, Top-K, 검색 필터 등의 조건 설정 |
| `QuestionAnswerAdvisor` | 검색한 근거를 질문에 추가하여 모델 호출을 보조 |
| `ChatClient` | 최종 프롬프트를 모델에 전달하고 답변을 받음 |

S04에서는 `MiniRagDemo`가 검색과 근거 주입을 직접 구현한다. S05에서는 같은 흐름을 `QuestionAnswerAdvisor`로 처리한다는 것이 두 단계의 핵심 차이이다.

---

### 3. Spring AI로 RAG 파이프라인 구축

#### 3-1. 실습 환경과 Docker Compose

Docker는 쉽게 말하면 애플리케이션과 실행 환경을 컨테이너 단위로 관리하는 도구이다. Docker Compose는 `docker-compose.yml`에 컨테이너 실행 설정을 정의하여 일관되게 실행할 수 있게 한다.

이번 실습에서 Docker는 LLM을 실행하는 것이 아니라 **PostgreSQL + pgvector DB를 실행하는 역할**을 한다. 챗 모델과 임베딩 모델은 OpenAI API를 사용한다.

| 설정 | 실제 ZIP의 값 | 의미 |
| --- | --- | --- |
| Java | 17 | 프로젝트의 Java 버전 |
| Spring Boot | 4.0.10 | `pom.xml`에 선언된 버전 |
| Spring AI | 2.0.3 | BOM으로 의존성 버전 관리 |
| Docker 이미지 | `pgvector/pgvector:pg16` | PostgreSQL 16 + 벡터 확장 |
| 컨테이너 | `rag-pgvector` | 컨테이너 이름 |
| DB | `ragdb` | 실습 DB |
| DB 접속 계정 | `rag` / `ragpass` | 로컬 실습 전용 값 |
| 포트 | `5432:5432` | 호스트와 컨테이너 포트 연결 |
| 볼륨 | `pgdata` | DB 데이터를 지속적으로 저장 |
| Chat 모델 | `gpt-4o-mini` | 답변 생성 |
| Embedding 모델 | `text-embedding-3-small` | 문서 및 질문 벡터 변환 |
| 벡터 차원 | 1536 | 임베딩 모델 출력 차원과 일치해야 함 |

S05에서 추가된 의존성은 `spring-ai-pdf-document-reader`, `spring-ai-starter-vector-store-pgvector`, `spring-boot-docker-compose`이다. `spring-ai-vector-store-advisor`는 S04부터 사용한다.

`spring-boot-docker-compose`가 프로젝트 루트의 Compose 파일을 읽어 앱 기동 시 DB 컨테이너를 시작하고, 기본 `start_and_stop` 설정에서 앱이 시작한 컨테이너를 종료 시 정지한다. 이미 외부에서 실행 중인 컨테이너는 동작 방식이 다를 수 있다. 볼륨 덕분에 컨테이너가 정지되어도 적재 데이터는 유지된다.

#### 3-2. pgvector 설정의 의미

- `initialize-schema=true`: 시작 시 필요한 벡터 확장과 테이블을 초기화한다.
- `dimensions=1536`: 벡터를 구성하는 숫자 개수이다. DB와 임베딩 모델의 차원이 다르면 적재할 수 없다.
- `HNSW`: 가까운 벡터를 효율적으로 찾기 위한 근사 최근접 검색 인덱스이다.
- `COSINE_DISTANCE`: 벡터 사이의 코사인 거리를 이용해 검색한다. API에 표시되는 `score`는 유사도 기준이므로 큰 값이 더 가깝다.
- `rag.chunk-size=500`: 문서를 나눌 기준 크기이다.
- `rag.top-k=4`: 검색으로 가져올 최대 근거 수의 기본값이다.

강의 PDF p.7은 YAML 예시와 temperature 0.2를 보여 주지만 실제 ZIP은 `application.properties`와 temperature 0.3을 사용한다. 실행 복습은 ZIP의 값을 기준으로 한다.

#### 3-3. 문서 ETL과 메타데이터

ETL(Extract, Transform, Load)은 쉽게 말하면 **문서를 읽고, 검색하기 적합한 형태로 가공한 뒤 저장하는 과정**이다.

- Extract: `TextReader`로 텍스트, `PagePdfDocumentReader`로 PDF의 본문을 추출한다.
- Transform: 메타데이터를 추가하고 `TokenTextSplitter`로 문서를 청크로 나눈다.
- Load: `vectorStore.add(chunks)`를 호출한다. 내부에서 임베딩 모델이 호출되어 벡터와 문서 정보가 저장된다.

`Document`는 본문뿐 아니라 메타데이터(Metadata: 문서에 대한 부가 정보)를 포함한다.

| 메타데이터 | 역할 | 실습 적용 |
| --- | --- | --- |
| source | 문서 출처, 문서 단위 검색·삭제 | `company-policy.txt`, `sample-contract.pdf` |
| page / section | 페이지나 조항 위치 파악 | PDF Reader의 페이지 관련 정보 |
| category | 문서 분류 | 인사규정(TXT) |
| department | 부서별 검색 범위 설정에 활용 가능 | 인사팀(TXT) |
| updated / version | 최신 문서 관리에 활용 가능 | 2025-11-01(TXT) |
| collection | 장별 데이터를 논리적으로 구분 | `rag-pipeline` |

실습에서는 TXT에 source, category, department, updated, collection을 설정하고 PDF에는 페이지 관련 기본 정보에 source와 collection을 추가한다. 모든 필드가 두 문서에 공통으로 설정된 것은 아니다. 메타데이터는 청킹 후에도 유지된다. 필터가 있다는 것만으로 접근 권한이 자동 보장되는 것은 아니다.

`IngestionService.replace()`는 같은 collection과 source의 기존 청크를 지우고 다시 저장하여 반복 적재에 의한 중복을 줄인다. 메타데이터는 단순 부가 설명이 아니라 재적재 및 검색 범위 관리에 필요한 정보라는 점이 중요하다.

#### 3-4. 실제 업무 문서의 처리 문제

| 문서 유형 | 발생할 수 있는 문제 | 강의에서 제시한 대응 |
| --- | --- | --- |
| 표가 포함된 PDF | 행·열 구조가 무너져 의미 손실 | 표 전용 파서 또는 문장화 전처리 |
| 스캔 PDF | 텍스트 레이어가 없어 본문 추출 실패 | OCR 및 추출 텍스트 길이 검증 |
| 2단 편집·머리글 | 읽는 순서가 꼬이거나 불필요한 내용 포함 | 샘플 검수, 정규식 클리닝 |
| HWP/HWPX | 기본 Reader 지원의 한계 | PDF/DOCX 사전 변환, 라이브러리 직접 파싱, 신규 문서 형식 정책 |

OCR은 이미지로 된 글자를 텍스트로 변환하는 기술이다. 제공 `ingestPdf()`는 빈 페이지 개수를 계산하여 경고하지만 OCR 자체를 실행하지는 않는다. 문서를 잘못 읽으면 그 뒤의 임베딩과 검색을 아무리 개선해도 올바른 답변을 얻기 어렵다.

#### 3-5. QuestionAnswerAdvisor와 API 구조

`QuestionAnswerAdvisor`는 쉽게 말하면 ChatClient가 답변을 요청하기 전에 벡터 저장소에서 관련 문서를 검색하고, 그 내용을 답변의 근거로 전달할 수 있게 해 주는 구성 요소이다.

실제 ZIP의 역할 분담은 다음과 같다.

```text
RagController
 ├─ IngestionService: 문서 읽기 → 청킹 → 기존 청크 교체 → 저장
 └─ RagService
     ├─ search(): LLM 없이 문서 검색 (질문 임베딩은 수행)
     ├─ ask(): Advisor가 적용된 ChatClient 호출
     └─ askWithoutRag(): RAG 없는 ChatClient 호출
```

| HTTP Method | API | 기능 |
| --- | --- | --- |
| POST | `/api/rag/ingest` | 내장 TXT 샘플 적재 |
| POST | `/api/rag/ingest-pdf` | 내장 PDF 샘플 적재 |
| GET | `/api/rag/search?q=연차` | 유사도 검색 결과 확인 |
| GET | `/api/rag/ask?q=...` | 검색 근거를 활용한 답변 |
| GET | `/api/rag/ask-norag?q=...` | RAG를 적용하지 않은 비교 답변 |

적재 API는 임의의 파일을 업로드하는 방식이 아니라 프로젝트 resources에 들어 있는 샘플을 읽는 방식이다. 검색 API는 `source`, `topK`를 추가로 받을 수 있으며, 반환값에는 출처, 점수, 본문의 미리보기가 포함된다.

RAG 답변이 이상하다면 바로 프롬프트를 바꾸기보다 `/search`에서 관련 근거가 실제로 검색되는지 먼저 확인한다. 검색 자체가 실패한 경우에는 LLM이 아무리 좋아도 올바른 근거로 답하기 어렵기 때문이다.

#### 3-6. RAG 적용 전후 비교

오늘 수업 메모에 기록된 문서 고유의 수치와 ZIP의 `RagController`에 명시된 기대 정답을 정리했다. 아래 내용은 가상의 실습 문서에 대한 답변이며 실제 법률이나 회사 정책이 아니다.

| 질문 | 문서 기준 정답 | 근거 |
| --- | --- | --- |
| 연차는 사용일 며칠 전에 신청해야 하나? | 3일 전까지(긴급 사유 예외 가능) | `company-policy.txt` 제12조 ④ |
| 재택근무자의 의자 구입비 지원 한도는? | 30만원 | `company-policy.txt` 제23조 ② |
| 무상 하자보증기간은? | 최종검수 완료일부터 6개월 | `sample-contract.pdf` 제9조 1 (컨트롤러 주석 기준) |
| 검수 요청 후 결과 통보 기한은? | 10영업일 이내 | `sample-contract.pdf` 제5조 2 (컨트롤러 주석 기준) |

RAG 미적용 모델은 이러한 내부 문서의 구체적인 기준을 알기 어려워 일반적인 답변이나 부정확한 값을 생성할 수 있다. 수업 메모에서는 RAG 적용 시 위 수치를 정확히 얻을 수 있었다고 기록되어 있다. 다만 원본 API 응답 로그는 제공되지 않아 여기서는 정답 기준과 비교 원리만 정리했다.

---

## 오늘 직접 작성한 코드

> 첨부 GitHub ZIP에서 금일 진도에 해당하는 핵심 실습 코드만 발췌했다. 직접 타이핑한 범위나 수정 이력은 확인할 수 없으므로 아래 코드는 복습 대상 소스로 기록한다. 일부는 메서드 내부만 발췌하여 해당 클래스의 필드·생성자·import를 전제로 한다.

공통 Java 소스 경로: `src/main/java/dev/first/myspringaiproject/`

### 1. S03 — PromptTemplate 변수 바인딩

파일: `chap03_prompts/service/PromptTemplateService.java`

```java
public String askByTemplate(String question) {
    PromptTemplate template = new PromptTemplate("""
            당신은 {role}입니다.
            아래 질문에 {format} 형식으로 답하세요.

            질문: {question}
            """);

    String answer = chatClient
            .prompt(template.create(Map.of(
                    "role", "여행 전문가",
                    "format", "번호 목록 3개",
                    "question", question)))
            .call()
            .content();

    return answer;
}
```

`Map.of()`의 key는 템플릿 변수 이름에 대응한다. `create()`로 Prompt를 만들고, `.call()`로 모델에 요청한 뒤 `.content()`로 답변 텍스트를 가져온다.

파일: `chap03_prompts/service/PromptFileService.java`

```java
@Value("classpath:/prompts/system.st")
private Resource systemResource;

public String ask(String service, String question) {
    String systemText = new PromptTemplate(systemResource)
            .render(Map.of("service", service));

    return chatClient.prompt()
            .system(systemText)
            .user(question)
            .call().content();
}
```

외부 파일을 읽어 `{service}`를 치환한 뒤 System과 User 역할을 분리하여 전달한다.

### 2. S03 — Few-shot과 토큰 사용량 확인

파일: `chap03_prompts/service/FewShotService.java`

```java
public String fewShot(String review) {
    String prompt = new PromptTemplate(fewShotResource)
            .render(Map.of("review", review));
    return caller.user(prompt);
}
```

파일: `chap03_prompts/service/PromptCaller.java`

```java
private TokenUsage tokens(ChatResponse response) {
    var usage = response.getMetadata().getUsage();
    return new TokenUsage(usage.getPromptTokens(),
            usage.getCompletionTokens(), usage.getTotalTokens());
}
```

첫 번째 코드는 `.st`에 저장된 예시와 리뷰를 조합한다. 두 번째 코드는 입력·출력·전체 토큰 수를 응답 메타데이터에서 읽는다.

### 3. S04 — ApplicationRunner 실행 인자 처리

파일: `chap04_rag_basic/RagBasicDemoRunner.java` (핵심 부분)

```java
List<String> demos = args.getOptionValues("demo");
if (demos == null || demos.isEmpty()) {
    return;
}
String demo = demos.get(0);

switch (demo) {
    case "similarity" -> embeddingSimilarityDemo.run();
    case "chunking"   -> chunkingDemo.run();
    case "minirag"    -> miniRagDemo.run();
    default -> {
        System.out.println("알 수 없는 데모: " + demo);
        System.out.println("사용 가능: similarity | chunking | minirag");
    }
}
```

`--demo=chunking`이면 `getOptionValues("demo")`가 `chunking`을 담은 리스트를 반환한다. 옵션이 없으면 데모가 실행되지 않아 불필요한 임베딩 API 호출을 피할 수 있다.

### 4. S04 — 미니 RAG: 적재, 검색, 근거 주입 직접 구현

파일: `chap04_rag_basic/MiniRagDemo.java` (핵심 부분)

```java
TextReader reader = new TextReader(policyDoc);
reader.getCustomMetadata().put("source", "company-policy.txt");
List<Document> docs = reader.get();

TokenTextSplitter splitter = TokenTextSplitter.builder()
        .withChunkSize(400)
        .withMinChunkSizeChars(100)
        .withMinChunkLengthToEmbed(5)
        .withMaxNumChunks(10000)
        .withKeepSeparator(true)
        .build();

List<Document> chunks = splitter.apply(docs);
VectorStore vectorStore = SimpleVectorStore.builder(embeddingModel).build();
vectorStore.add(chunks);

String question = "15일의 유급휴가를 받는 조건은 무엇인가요? 그리고 자기계발 시간은 언제 인가요?";
List<Document> found = vectorStore.similaritySearch(
        SearchRequest.builder().query(question).topK(5).build());

String context = found.stream().map(Document::getText)
        .collect(Collectors.joining("\n---\n"));

String withRag = chatClient.prompt()
        .system("""
                너는 사내 규정 안내 도우미다.
                아래 [근거]에 있는 내용만 사용해 한국어로 간결하게 답하라.
                근거에 없으면 "제공된 문서에서 확인할 수 없습니다"라고 답하라.""")
        .user(u -> u.text("[근거]\n{ctx}\n\n[질문]\n{q}")
                .param("ctx", context)
                .param("q", question))
        .call()
        .content();
```

`found`는 검색한 문서 목록이다. `getText()`로 본문을 꺼내 `context` 문자열로 합친 후 질문과 함께 전달한다. 문서 기준 기대 답변은 1년간 80% 이상 출근한 직원에게 15일의 유급휴가 부여(제12조 ①), 매주 금요일 오후 자기계발 시간(제22조)이다.

### 5. S05 — Docker Compose와 application.properties

파일: 프로젝트 루트 `docker-compose.yml` (실제 설정)

```yaml
services:
  pgvector:
    image: pgvector/pgvector:pg16
    container_name: rag-pgvector
    environment:
      POSTGRES_USER: rag
      POSTGRES_PASSWORD: ragpass
      POSTGRES_DB: ragdb
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U rag -d ragdb"]
      interval: 5s
      timeout: 5s
      retries: 10
volumes:
  pgdata:
```

파일: `src/main/resources/application.properties` (핵심 설정)

```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.model=gpt-4o-mini
spring.ai.openai.chat.temperature=0.3
spring.ai.openai.chat.max-tokens=500
spring.ai.openai.embedding.options.model=text-embedding-3-small

spring.datasource.url=jdbc:postgresql://localhost:5432/ragdb
spring.datasource.username=rag
spring.datasource.password=ragpass
spring.ai.vectorstore.pgvector.initialize-schema=true
spring.ai.vectorstore.pgvector.dimensions=1536
spring.ai.vectorstore.pgvector.index-type=HNSW
spring.ai.vectorstore.pgvector.distance-type=COSINE_DISTANCE
rag.chunk-size=500
rag.top-k=4
```

DB 이름·계정·비밀번호·포트는 Compose 설정과 일치해야 한다. DB 비밀번호는 강의용 로컬 예시이고 실제 서비스에서는 별도 비밀 관리가 필요하다. OpenAI API Key는 환경 변수로 주입하며 Git에 올리지 않는다.

### 6. S05 — 문서 적재 및 중복 방지

파일: `chap05_rag_pipeline/ingest/IngestionService.java` (핵심 부분)

```java
TextReader reader = new TextReader(policyDoc);
reader.getCustomMetadata().putAll(Map.of(
        "source", SOURCE_POLICY,
        "category", "인사규정",
        "department", "인사팀",
        "updated", "2025-11-01",
        COLLECTION_KEY, COLLECTION
));
List<Document> docs = reader.get();
List<Document> chunks = split(docs);
replace(SOURCE_POLICY, chunks);
```

```java
private void replace(String source, List<Document> chunks) {
    FilterExpressionBuilder b = new FilterExpressionBuilder();
    vectorStore.delete(b.and(b.eq(COLLECTION_KEY, COLLECTION),
            b.eq("source", source)).build());
    vectorStore.add(chunks);
}
```

`split()`으로 청크를 만든 후 기존 문서에 해당하는 청크만 삭제하고 새로 적재한다. `add()` 내부에서 임베딩과 저장이 이루어진다.

PDF 적재 부분:

```java
PagePdfDocumentReader reader = new PagePdfDocumentReader(contractDoc,
        PdfDocumentReaderConfig.builder()
                .withPagesPerDocument(1)
                .build());
List<Document> docs = reader.get();
```

PDF는 페이지 단위 Document를 만들며, 이후 메타데이터 추가와 청킹·저장 절차를 거친다.

### 7. S05 — QuestionAnswerAdvisor 적용과 RAG 비교

파일: `chap05_rag_pipeline/query/RagService.java` (생성자 일부)

```java
this.ragChatClient = builder.clone()
        .defaultSystem(RAG_SYSTEM_PROMPT)
        .defaultAdvisors(
                QuestionAnswerAdvisor.builder(vectorStore)
                        .searchRequest(SearchRequest.builder()
                                .topK(defaultTopK)
                                .filterExpression(collectionFilter().build())
                                .build())
                        .build())
        .build();

this.plainChatClient = builder.clone().build();
```

```java
public String ask(String q) {
    return ragChatClient.prompt().user(q).call().content();
}

public String askWithoutRag(String q) {
    return plainChatClient.prompt().user(q).call().content();
}
```

두 ChatClient는 질문을 받는 방식이 같지만 `ragChatClient`에는 문서 검색용 Advisor와 근거 기반 System Prompt가 있다. `collectionFilter()`는 S05 데이터만 검색하도록 제한한다. 따라서 이 비교는 검색 근거 제공뿐 아니라 System Prompt의 유무도 함께 달라지는 실습이다.

---

### 복습 시 실행 방법 (Windows PowerShell 기준)

#### 1단계. 환경 준비

압축을 푼 뒤 `pom.xml`, `mvnw.cmd`, `docker-compose.yml`이 있는 프로젝트 루트에서 실행한다. Docker Desktop을 먼저 켜고 OpenAI API Key를 환경 변수로 설정한다.

```powershell
$env:OPENAI_API_KEY="<본인의 API Key>"
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
```

현재 ZIP에는 S05의 pgvector 의존성이 포함되어 있으므로 S03·S04를 실행할 때도 DB 자동 구성이 진행된다. Docker Desktop을 켠 상태에서 복습한다. API Key를 입력하는 명령은 예시이며 실제 값을 문서나 Git에 기록하지 않는다.

#### 2단계. S03 프롬프트 비교

앱 실행 후 브라우저에서 다음 GET 주소를 확인한다. 모두 `http://localhost:8080` 뒤에 붙인다.

| 경로 | 확인할 내용 |
| --- | --- |
| `/api/s03/simple/summary` | Before/After 응답 형식 비교 |
| `/api/s03/template/travel` | 변수 바인딩 |
| `/api/s03/template/chat` | 외부 `.st` 파일 변수 치환 |
| `/api/s03/technique/shot/compare` | Zero-shot/Few-shot 응답과 토큰 |
| `/api/s03/technique/cot/compare` | 36,000원 정답, 토큰 차이 |
| `/api/s03/injection/defense` | 입력·시스템·출력 방어 동작 |
| `/api/s03/korean/system-diet` | 프롬프트 축약과 비용 |

#### 3단계. S04 콘솔 데모

실행 중인 앱을 Ctrl+C로 종료한 후, 아래 명령을 하나씩 실행한다. 각 데모의 결과는 브라우저가 아닌 콘솔에서 확인한다.

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--demo=similarity"
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--demo=chunking"
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--demo=minirag"
```

`chunking` 데모 자체는 임베딩 API를 호출하지 않는다. `similarity`, `minirag` 등은 API 사용량이 발생한다.

#### 4단계. S05 RAG API 호출

일반 실행(`.\mvnw.cmd spring-boot:run`)으로 앱을 띄운다. 앱 실행 터미널과 별도의 터미널에서 적재 → 검색 → 질의응답 순서로 호출한다.

```powershell
# 1. 샘플 문서 적재 (POST)
curl.exe -X POST "http://localhost:8080/api/rag/ingest"
curl.exe -X POST "http://localhost:8080/api/rag/ingest-pdf"

# 2. 검색 근거 확인 (GET)
curl.exe -G "http://localhost:8080/api/rag/search" --data-urlencode "q=연차 신청" --data-urlencode "topK=4" --data-urlencode "source=company-policy.txt"

# 3. 같은 질문에 RAG 적용/미적용 비교
curl.exe -G "http://localhost:8080/api/rag/ask" --data-urlencode "q=연차휴가는 사용일 며칠 전까지 신청해야 하나요?"
curl.exe -G "http://localhost:8080/api/rag/ask-norag" --data-urlencode "q=연차휴가는 사용일 며칠 전까지 신청해야 하나요?"
```

예상 확인 내용: 적재 API의 `documents`, `chunks`, `chunkSize` → 검색 API의 `source`, `score`, `text` → 질의 API의 `mode`, `question`, `answer`. 실제 토큰 수, 청크 수, 유사도, 답변은 실행 후 기록한다.

#### 5단계. Docker 명령어 정리

| 명령어 | 역할 |
| --- | --- |
| `docker compose up -d` | 컨테이너를 백그라운드에서 수동 시작 |
| `docker compose ps` | 상태 확인 (`healthy` 여부) |
| `docker compose logs -f` | 실시간 로그 확인 |
| `docker compose stop` | 컨테이너 중지, 데이터 유지 |
| `docker compose down` | 컨테이너 제거, 일반적인 명명 볼륨 유지 |
| `docker compose down -v` | 컨테이너와 Compose 볼륨 제거, 적재 DB 데이터 삭제 |

`-v`를 붙이면 DB 데이터도 삭제되므로 초기화가 필요한 실습 환경에서만 사용한다. 컨테이너가 중지된 상태와 데이터가 삭제된 상태는 다르다.

---

## 어려웠던 점 & 해결 과정

> 실제로 발생한 오류 로그는 첨부되지 않았다. 아래는 수업에서 다룬 혼동하기 쉬운 개념과 강의의 트러블슈팅 절차를 복습용으로 정리한 것이다.

### 1. 임베딩 유사도와 거리의 차이

- 문제: `COSINE_DISTANCE` 설정과 `/search`의 `score`가 같은 방향으로 해석되는지 혼동하기 쉽다.
- 시도: S04의 코사인 유사도 계산과 S05의 검색 설정을 비교한다.
- 해결: 코사인 유사도는 값이 클수록 가깝고, 코사인 거리는 값이 작을수록 가깝다. 이 실습 API의 `score`는 유사도 기준이다.
- 교훈: 검색 점수의 절대값뿐 아니라 정답 문서가 검색 결과에 포함되는지를 확인해야 한다.

### 2. 벡터 차원 불일치와 검색 품질 문제

- 문제: 임베딩 모델을 바꾸거나 잘못된 문서를 적재하면 오류 또는 부정확한 검색이 발생할 수 있다.
- 시도: `dimensions`, 임베딩 모델, 적재 로그, `/search` 결과를 순서대로 확인한다.
- 해결: 모델의 차원과 DB 스키마를 일치시키고 필요한 경우 테스트 DB를 재생성하여 다시 적재한다. 근거가 부정확하면 청킹과 원본 추출 품질을 확인한다.
- 교훈: 모델을 바꾸면 차원뿐 아니라 벡터 공간도 바뀔 수 있어 기존 문서의 재임베딩을 고려해야 한다. DB를 삭제하기 전에 데이터 보존 필요성을 확인한다.

### 3. RAG 답변이 정확하지 않을 때 점검 순서

| 증상 | 원인 후보 | 해결 방향 |
| --- | --- | --- |
| `dimension mismatch` | 임베딩 차원과 DB 차원 불일치 | 차원 확인, 필요한 경우 테이블 재생성·재적재 |
| 검색 결과 0건 | 적재 누락, PDF 추출 실패, 과도한 필터 | 적재 로그, DB 건수, 본문 길이, 필터 확인 |
| 관련 없는 근거 검색 | 청크 크기 부적절, 문서 노이즈 | 청크 조정 및 문서 전처리 |
| 근거가 없다는 응답 반복 | 필요한 문서가 Top-K에 없음, 임계값이 높음 | Top-K 및 임계값을 실제 데이터로 검증·조정 |
| 반복 적재 시 비용 증가 | 동일 문서 재임베딩 | 변경 문서만 적재하도록 개선 |
| Docker 연결 실패 | Docker 미실행, 포트 충돌, DB 접속 설정 불일치 | Compose 상태·로그 및 datasource 설정 확인 |

핵심 교훈: **RAG의 품질은 LLM뿐 아니라 문서의 추출·적재·검색 품질에 달려 있다.** 답변부터 수정하기 전에 근거 검색을 검증하는 습관이 중요하다.

## 내일 계획 & 아직 모르는 것

- 내일 이어서 할 내용: S06 RAG 품질 개선(튜닝과 평가) 학습을 준비하며 S04·S05 실습을 다시 실행한다.
- 아직 흐릿한 것: 임베딩 차원과 유사도 임계값의 차이, Top-K의 적절한 기준, 청크 크기가 검색 품질에 주는 영향, 메타데이터 필터, QuestionAnswerAdvisor 내부의 처리 순서.
- 복습 순서: PromptTemplate 직접 작성 → S04 `--demo=similarity` / `chunking` / `minirag` 실행 → S05 TXT 및 PDF 적재 → `/search` 근거 확인 → `/ask`와 `/ask-norag` 결과 비교.
- 비교 목표: 같은 질문을 기준으로 청크 크기 200/500/1000 토큰, Top-K 변화에 따른 정답 근거 포함 여부를 기록한다. 아직 측정하지 않은 값은 실습 후 추가한다.

### 오늘의 핵심 요약

1. Prompt Engineering: AI가 수행할 역할, 형식, 제약을 설계하여 출력의 일관성을 높인다.
2. RAG: 질문마다 관련 문서를 찾아 AI에게 답변 근거로 제공한다.
3. Embedding: 텍스트를 의미 기반의 숫자 벡터로 변환한다.
4. Chunking: 긴 문서를 작은 단위로 나누어 검색 정밀도와 문맥 보존의 균형을 맞춘다.
5. Vector Store: 문서 벡터를 저장하고 질문과 의미가 가까운 문서를 검색한다.
6. QuestionAnswerAdvisor: 검색과 근거 주입을 자동화하여 RAG 질의응답 흐름을 간결하게 구현한다.
7. 문서 추출 품질과 검색 근거를 먼저 검증해야 최종 답변의 신뢰성을 높일 수 있다.

## 참고 자료

- `261211.txt` — 2026.12.11 수업 메모(S03~S05 및 Docker 명령).
- `S03_Prompt_Engineering.pdf` — pp.5–17, 프롬프트 설계·템플릿·기법·방어.
- `S04_RAG개념과_VectorStore기초.pdf` — pp.5–19, RAG 두 흐름·임베딩·청킹·Vector Store 선택 및 한계.
- `S05_RAG파이프라인_구축.pdf` — pp.5–18, pgvector 구성·문서 ETL·적재 및 질의 API·트러블슈팅.
- `Spring_AI-main (1).zip` — `chap03_prompts`, `chap04_rag_basic`, `chap05_rag_pipeline`, `docs/chap03_prompts.md`, `docs/chap04_rag_basic.md`, `docs/chap05_rag_pipeline.md`, `pom.xml`, `docker-compose.yml`, `application.properties` 및 샘플 문서.
- `TIL작성 양식.md` — 기본 제목, 학습 내용, 코드, 어려웠던 점, AI 활용, 다음 계획 형식.

작성 기준: `261211.txt`와 ZIP 날짜를 기준으로 2026년 12월 11일로 정리했다. 교육 일차는 확인되지 않아 양식의 `Day N`을 유지했다. 코드와 설정은 제공 ZIP을 우선 적용했으며, 실행 결과를 새로 측정하거나 오류 해결 경험을 임의로 만들지 않았다.
