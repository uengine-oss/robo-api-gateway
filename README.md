# API Gateway

Robo 플랫폼의 모든 HTTP 요청이 통과하는 **단일 진입점**입니다. Spring Cloud Gateway(리액티브,
Netty 기반)로 구현되어 포트 `9000`에서 수신하고, 경로 패턴에 따라 뒤편의 마이크로서비스로
프록시하며 CORS를 한곳에서 통합 관리합니다.

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.18-6DB33F?style=flat&logo=spring-boot)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2021.0.9-6DB33F?style=flat&logo=spring)](https://spring.io/projects/spring-cloud-gateway)

---

## 목차

1. [무엇을 하는 서비스인가](#1-무엇을-하는-서비스인가)
2. [시스템 안에서의 위치](#2-시스템-안에서의-위치)
3. [아키텍처](#3-아키텍처)
4. [요청 처리 흐름](#4-요청-처리-흐름)
5. [라우팅 테이블](#5-라우팅-테이블)
6. [경로 재작성 규칙](#6-경로-재작성-규칙)
7. [CORS](#7-cors)
8. [타임아웃과 페이로드 한도](#8-타임아웃과-페이로드-한도)
9. [프로파일](#9-프로파일)
10. [환경 변수](#10-환경-변수)
11. [프로젝트 구조](#11-프로젝트-구조)
12. [실행](#12-실행)
13. [운영·관찰](#13-운영관찰)
14. [배포](#14-배포)
15. [라우트 추가·수정](#15-라우트-추가수정)
16. [문제 해결](#16-문제-해결)

---

## 1. 무엇을 하는 서비스인가

Robo 플랫폼은 Java·Python·Node로 만든 여러 서비스가 각기 다른 포트에서 도는 구조입니다.
프론트엔드가 이들을 직접 호출하면 매번 다른 origin이 되어 CORS 설정이 서비스마다 흩어지고,
포트가 바뀔 때마다 프론트 빌드를 다시 해야 합니다. 게이트웨이는 그 문제를 해결합니다.

| 책임 | 내용 |
|---|---|
| **단일 base URL** | 프론트엔드는 `http://localhost:9000` 하나만 알면 됩니다. 뒤편 서비스의 실제 포트를 몰라도 됩니다 |
| **경로 기반 라우팅** | `/antlr/**` → 파서, `/robo/analyze/**` → 분석기 식으로 first-match 라우팅 |
| **경로 재작성** | `/api/gateway/<서비스>/**` 접두를 떼어 대상 서비스의 원래 경로로 변환 |
| **CORS 통합** | 각 서비스가 CORS를 느슨하게 열어두고, 실제 origin 통제는 이 한 곳에서 |
| **환경별 대상 전환** | 로컬은 `127.0.0.1:<포트>`, 컨테이너는 서비스명 DNS. 코드 수정 없이 프로파일·환경변수로 전환 |
| **스트리밍 통과** | NDJSON·SSE 같은 장시간 스트림 응답을 버퍼링 없이 흘려보냄 |

라우팅과 CORS 외의 로직은 없습니다 — 인증·인가·레이트리밋·서킷브레이커·로드밸런싱은 구현되어
있지 않고, 요청 본문을 검사하거나 변형하지도 않습니다. 유일한 요청 변형은 모든 라우트에 걸린
`RemoveRequestHeader=Origin`입니다.

---

## 2. 시스템 안에서의 위치

```mermaid
flowchart TB
    subgraph clients[클라이언트]
        WEB[robo-data-frontend<br/>:3000]
        ARC[robo-architect 프론트<br/>:5173 / :15173]
        EL[robo-architect Electron]
    end

    GW{{api-gateway<br/>:9000}}

    subgraph inrepo[project/ 안의 형제 서비스]
        ANTLR[antlr-code-parser<br/>:8081]
        AN[robo-data-analyzer<br/>:5502]
        CAT[robo-data-catalog<br/>:5503]
        FAB[robo-data-fabric<br/>:8004]
        ARCH[robo-architect API<br/>:8001]
    end

    subgraph outrepo[저장소 밖 · 선언만 존재]
        T2S[text2sql :8000]
        DOM[ontology/domain-layer :8002]
        RISK[risk-calculator :8003]
        WI[whatif :8005]
        SEC[security :8006]
        OLAP[olap :8007]
        SCH[agent-scheduler :8089 / :8091]
        GLO[robo-glossary :5504]
    end

    WEB --> GW
    ARC --> GW
    EL --> GW

    GW -->|/antlr/**| ANTLR
    GW -->|/robo/analyze,/robo/pipeline| AN
    GW -->|/api/gateway/robo/** 나머지| CAT
    GW -->|/data-fabric/**| FAB
    GW -->|/architect/**, /langchain/**| ARCH
    GW -.-> T2S
    GW -.-> DOM
    GW -.-> RISK
    GW -.-> WI
    GW -.-> SEC
    GW -.-> OLAP
    GW -.-> SCH
    GW -.-> GLO
    GW -->|/** fallback| WEB
```

`project/` 안에 실제 저장소가 있는 서비스는 6개(`antlr-code-parser`, `robo-data-analyzer`,
`robo-data-catalog`, `robo-data-fabric`, `robo-data-frontend`, `robo-architect`)입니다. 나머지
라우트(text2sql, olap, ontology, risk-calculator, whatif, security, agent-scheduler,
node-agent-scheduler, robo-glossary)는 다른 팀·향후 서비스를 위한 선언이며, 로컬에서 대상이
떠 있지 않으면 `502 Bad Gateway`가 나는 것이 정상 동작입니다.

**게이트웨이를 거치지 않는 연결** — `antlr-code-parser` → `robo-data-analyzer`의 AST 전달은
HTTP가 아니라 공유 파일시스템(`data/analysis/`)이고, `robo-architect` → `robo-data-analyzer`의
레거시 코드 검색은 MCP 프로토콜입니다. 게이트웨이는 이 경로들에 관여하지 않습니다.

---

## 3. 아키텍처

```mermaid
flowchart LR
    REQ[HTTP 요청] --> NETTY[Reactor Netty<br/>서버]
    NETTY --> CORSF[CorsWebFilter<br/>CorsConfig.java]
    CORSF --> GCORS[globalcors<br/>application.yml]
    GCORS --> PRED[RoutePredicateHandlerMapping<br/>선언 순서 first-match]
    PRED --> FILT[GatewayFilterChain<br/>RewritePath · RemoveRequestHeader]
    FILT --> HTTPC[Netty HttpClient<br/>connect 5s · response 30s]
    HTTPC --> UP[업스트림 서비스]
    UP --> RESP[응답 그대로 통과]

    ACT[/actuator/health · info · gateway/] -.-> NETTY
```

**구성 요소는 세 개뿐입니다.**

| 파일 | 역할 |
|---|---|
| `ApiGatewayApplication.java` | `@SpringBootApplication` 진입점. 커스텀 빈 없음 |
| `config/CorsConfig.java` | `CorsWebFilter` 빈 — 명시 origin 목록 + 패턴 + `HEAD` 포함 메서드 |
| `resources/application.yml` | 포트, 전역 CORS, HTTP 클라이언트 타임아웃, **전체 라우트 선언**, actuator, 로깅 |
| `resources/application-docker.yml` | `docker` 프로파일에서 라우트를 컨테이너 DNS 기준으로 대체 |

라우팅 로직은 전부 YAML 선언이고 자바 코드에는 라우트가 없습니다.

**기술 스택**

| 항목 | 값 |
|---|---|
| Spring Boot | 2.7.18 |
| Spring Cloud | 2021.0.9 (`spring-cloud-starter-gateway`) |
| 런타임 모델 | WebFlux / Reactor Netty (블로킹 서블릿 아님) |
| 추가 의존성 | `spring-boot-starter-actuator`, Lombok(옵션) |
| `pom.xml`의 `java.version` | `1.8` (컨테이너 이미지는 Temurin 17로 빌드·실행) |

---

## 4. 요청 처리 흐름

```mermaid
sequenceDiagram
    participant C as 브라우저 / Electron
    participant GW as api-gateway :9000
    participant U as 업스트림 서비스

    C->>GW: OPTIONS /api/gateway/robo/graph (preflight)
    GW-->>C: 204 + Access-Control-Allow-* 헤더

    C->>GW: GET /api/gateway/robo/graph
    Note over GW: 1) CorsWebFilter — origin 허용 판정
    Note over GW: 2) 라우트 매칭 — 선언 순서대로 첫 일치
    Note over GW: 3) RewritePath — /api/gateway/robo/graph → /robo/graph
    Note over GW: 4) RemoveRequestHeader=Origin
    GW->>U: GET http://127.0.0.1:5503/robo/graph
    U-->>GW: 200 application/json
    GW-->>C: 200 (본문·헤더 그대로)
```

**단계별 설명**

1. **CORS 판정** — `CorsWebFilter`가 먼저 적용되고, 그 뒤 게이트웨이의 `globalcors` 설정이
   적용됩니다. preflight(`OPTIONS`)는 업스트림까지 가지 않고 게이트웨이에서 응답합니다.
2. **라우트 매칭** — `application.yml`의 `routes` 배열을 **선언 순서대로** 훑어 `Path` 술어가
   처음 일치하는 라우트를 씁니다. 더 구체적인 경로가 위에, catch-all이 아래에 있어야 합니다.
3. **필터 적용** — 라우트별 `RewritePath`로 경로를 변환하고, 모든 라우트가 `Origin` 요청
   헤더를 제거합니다. 업스트림이 자체 CORS 로직으로 이중 응답 헤더를 붙이는 것을 막습니다.
4. **프록시** — Netty HTTP 클라이언트로 업스트림에 전달하고, 응답 본문과 헤더를 변형 없이
   클라이언트로 흘려보냅니다. NDJSON/SSE 스트림도 그대로 통과합니다.

**요청 실패 시**

| 상황 | 응답 |
|---|---|
| 업스트림이 떠 있지 않음 | `502 Bad Gateway` (연결 거부) |
| 업스트림이 5초 내 연결 수락 안 함 | `504 Gateway Timeout` (connect-timeout) |
| 업스트림이 30초 내 응답 시작 안 함 | `504 Gateway Timeout` (response-timeout, 라우트별 오버라이드 가능) |
| 매칭되는 라우트 없음 | 없음 — 맨 마지막 `/**` fallback이 항상 프론트엔드로 보냄 |

---

## 5. 라우팅 테이블

라우트는 **선언 순서대로 first-match**입니다. 아래 표는 `application.yml`의 실제 순서를
그대로 따릅니다.

### 5.1 `/api/gateway/**` 접두 라우트

프론트엔드가 하나의 base URL로 여러 서비스를 부를 때 쓰는 형태입니다. 접두를 떼고 전달합니다.

| # | 라우트 id | 경로 술어 | 대상 (기본값) |
|---:|---|---|---|
| 1 | `api-gateway-antlr` | `/api/gateway/antlr/**` | `ROBO_ANTLR_URL` · `127.0.0.1:8081` |
| 2 | `api-gateway-robo-analyze` | `/api/gateway/robo/analyze/**`<br/>`/api/gateway/robo/pipeline/**`<br/>`/api/gateway/robo/search/**` | `ROBO_ANALYZER_URL` · `127.0.0.1:5502` |
| 3 | `api-gateway-robo-catalog` | `/api/gateway/robo/**` (그 외 전부) | `ROBO_CATALOG_URL` · `127.0.0.1:5503` |
| 4 | `api-gateway-text2sql` | `/api/gateway/text2sql/**` | `127.0.0.1:8000` |
| 5 | `api-gateway-olap` | `/api/gateway/olap/**` | `127.0.0.1:8007` |
| 6 | `api-gateway-architect` | `/api/gateway/architect/**` | `ROBO_ARCHITECT_URL` · `127.0.0.1:8001` |
| 7 | `api-gateway-langchain` | `/api/gateway/langchain/**` | `ROBO_ARCHITECT_URL` · `127.0.0.1:8001` |
| 8 | `api-gateway-agent-scheduler` | `/api/gateway/agent-scheduler/**` | `127.0.0.1:8089` |
| 9 | `api-gateway-node-agent-scheduler` | `/api/gateway/node-agent-scheduler/**` | `127.0.0.1:8091` |
| 10 | `api-gateway-ontology` | `/api/gateway/ontology/**` | `127.0.0.1:8002` · **response-timeout 600s** |
| 11 | `api-gateway-domain-whatif` | `/api/gateway/domain-whatif/**` | `127.0.0.1:8002` · **response-timeout 600s** |
| 12 | `ontology-api-direct` | `/api/ontology/**` | `127.0.0.1:8002` · **response-timeout 600s** |
| 13 | `api-gateway-data-fabric` | `/api/gateway/data-fabric/**` | `ROBO_DATA_FABRIC_URL` · `127.0.0.1:8004` |
| 14 | `api-gateway-whatif` | `/api/gateway/whatif/**` | `127.0.0.1:8005` |
| 15 | `api-gateway-security` | `/api/gateway/security/**` | `127.0.0.1:8006` |
| 16 | `security-api-direct` | `/api/security/**` | `127.0.0.1:8006` |

### 5.2 직접 경로 라우트

접두 없이 업스트림의 원래 경로 그대로 부르는 형태입니다.

| # | 라우트 id | 경로 술어 | 대상 (기본값) |
|---:|---|---|---|
| 17 | `antlr-service` | `/antlr/**` | `ROBO_ANTLR_URL` · `127.0.0.1:8081` |
| 18 | `robo-analyzer-service` | `/robo/analyze/**`, `/robo/pipeline/**` | `ROBO_ANALYZER_URL` · `127.0.0.1:5502` |
| 19 | `robo-catalog-service` | `/robo/glossary/**`, `/robo/business-calendar/**` | `ROBO_CATALOG_URL` · `127.0.0.1:5503` |
| 20 | `robo-glossary-service` | `/robo/**` (그 외 전부) | `127.0.0.1:5504` |
| 21 | `text2sql-service` | `/text2sql/**` | `127.0.0.1:8000` |
| 22 | `olap-service` | `/olap/**` | `127.0.0.1:8007` |
| 23 | `architect-service` | `/architect/**` | `ROBO_ARCHITECT_URL` · `127.0.0.1:8001` |
| 24 | `langchain-service` | `/langchain/**` | `ROBO_ARCHITECT_URL` · `127.0.0.1:8001` |
| 25 | `agent-scheduler-service` | `/agent-scheduler/**` | `127.0.0.1:8089` |
| 26 | `node-agent-scheduler-service` | `/node-agent-scheduler/**` | `127.0.0.1:8091` |
| 27 | `ontology-service` | `/ontology/**` | `127.0.0.1:8002` |
| 28 | `api-gateway-risk-calculator` | `/api/gateway/risk-calculator/**` | `127.0.0.1:8003` |
| 29 | `risk-calculator-service` | `/risk-calculator/**` | `127.0.0.1:8003` |
| 30 | `data-fabric-service` | `/data-fabric/**` | `ROBO_DATA_FABRIC_URL` · `127.0.0.1:8004` |
| 31 | `whatif-service` | `/whatif/**` | `127.0.0.1:8005` |
| 32 | `frontend` | `/**` (fallback, 항상 마지막) | `localhost:3000` |

### 5.3 `/robo/**` 분기 정리

`/robo/*` 네임스페이스는 접두 형태와 직접 형태의 catch-all 대상이 **서로 다릅니다**.

| 요청 | 대상 | 비고 |
|---|---|---|
| `/api/gateway/robo/analyze/**`, `/pipeline/**`, `/search/**` | 분석기 `5502` | 분석 실행, 파이프라인, 의미 기반 코드 검색 |
| `/api/gateway/robo/**` (그 외) | 카탈로그 `5503` | 그래프·스키마·계보·데이터 확인 등 |
| `/robo/analyze/**`, `/robo/pipeline/**` | 분석기 `5502` | |
| `/robo/glossary/**`, `/robo/business-calendar/**` | 카탈로그 `5503` | |
| `/robo/**` (그 외) | **`5504`** | 접두 형태와 달리 카탈로그가 아니라 별도 glossary 서비스로 갑니다 |

직접 형태에는 `/robo/search` 전용 라우트가 없어 `5504`로 갑니다. 분석기의 의미 검색을
게이트웨이 경유로 부를 때는 `/api/gateway/robo/...` 형태를 씁니다.

`docker` 프로파일에서는 이 구성이 단순화되어 `/robo/**` catch-all이 카탈로그 컨테이너로
갑니다(§9).

---

## 6. 경로 재작성 규칙

모든 라우트에 `RemoveRequestHeader=Origin`이 걸려 있고, 그 외 `RewritePath`는 라우트마다
다릅니다.

| 패턴 | 재작성 | 예시 |
|---|---|---|
| `/api/gateway/antlr/(.*)` | `/antlr/$1` | `/api/gateway/antlr/parsing` → `/antlr/parsing` |
| `/api/gateway/robo/(.*)` | `/robo/$1` | `/api/gateway/robo/graph` → `/robo/graph` |
| `/api/gateway/(.*)` (text2sql) | `/$1` | `/api/gateway/text2sql/query` → `/text2sql/query` |
| `/api/gateway/olap/(.*)` | `/$1` | `/api/gateway/olap/cube` → `/cube` |
| `/api/gateway/architect/(.*)` | `/$1` | `/api/gateway/architect/api/health` → `/api/health` |
| `/api/gateway/langchain/(.*)` | `/$1` | |
| `/api/gateway/ontology/(.*)` | `/ontology/$1` | `/api/gateway/ontology/schema` → `/ontology/schema` |
| `/api/gateway/domain-whatif/(.*)` | `/whatif/$1` | |
| `/api/ontology/(.*)` | `/ontology/$1` | |
| `/api/gateway/data-fabric/(.*)` | `/$1` | `/api/gateway/data-fabric/datasources` → `/datasources` |
| `/api/gateway/whatif/(.*)` | `/api/$1` | `/api/gateway/whatif/run` → `/api/run` |
| `/api/gateway/security/(.*)` | `/api/security/$1` | |
| `/api/gateway/(agent-scheduler\|node-agent-scheduler\|risk-calculator)/(.*)` | `/$2` | |
| `/architect/(.*)`, `/langchain/(.*)` | `/$1` | `/architect/api/health` → `/api/health` |
| `/olap/(.*)`, `/risk-calculator/(.*)`, `/data-fabric/(.*)` | `/$1` | `/data-fabric/datasources` → `/datasources` |
| `/whatif/(.*)` | `/api/$1` | |
| `/agent-scheduler/(.*)`, `/node-agent-scheduler/(.*)` | `/$1` | |
| `/antlr/**`, `/robo/**`, `/text2sql/**`, `/ontology/**`, `/api/security/**`, `/**` | 재작성 없음 | 경로 그대로 전달 |

`Origin` 헤더를 제거하는 이유는 업스트림 서비스들이 각자 느슨한 CORS 설정을 갖고 있어, 그대로
전달하면 게이트웨이와 업스트림이 각각 `Access-Control-Allow-Origin`을 붙여 중복 헤더로 브라우저가
요청을 거부하기 때문입니다.

---

## 7. CORS

CORS는 **두 겹**으로 설정되어 있습니다. 둘 다 `/**`에 적용되며, 프론트 origin이 CORS 오류를
내면 양쪽을 함께 확인해야 합니다.

### 7.1 `CorsConfig.java` — `CorsWebFilter` 빈

| 항목 | 값 |
|---|---|
| 명시 origin | `http://localhost:{3000,3001,3002,5173,5174,5175,15173}` 및 동일 포트의 `127.0.0.1` |
| origin 패턴 | `http://localhost:[*]`, `http://127.0.0.1:[*]` |
| 메서드 | `GET` `POST` `PUT` `DELETE` `PATCH` `OPTIONS` **`HEAD`** |
| 허용 헤더 | `*` |
| 노출 헤더 | `Content-Disposition`, `Content-Type`, `X-Total-Count` |
| credentials | 허용 |
| max-age | 3600초 |

명시 목록은 역호환을 위해 남아 있고, 패턴이 있어 워크스페이스·E2E가 런타임에 임의 로컬 포트를
할당해도 이 클래스를 고치지 않아도 됩니다.

### 7.2 `application.yml` — `spring.cloud.gateway.globalcors`

| 항목 | 값 |
|---|---|
| origin 패턴 | `http://localhost:[*]`, `http://127.0.0.1:[*]`, `https://*.ngrok-free.app` |
| 메서드 | `GET` `POST` `PUT` `DELETE` `PATCH` `OPTIONS` (HEAD 없음) |
| 허용 헤더 | `*` |
| 노출 헤더 | `Content-Disposition`, `Content-Type` |
| credentials | 허용 |
| max-age | 3600초 |

ngrok 터널 origin은 이쪽에만 있고, `HEAD` 메서드와 `X-Total-Count` 노출은 `CorsConfig` 쪽에만
있습니다.

---

## 8. 타임아웃과 페이로드 한도

| 설정 | 값 | 위치 |
|---|---|---|
| `spring.cloud.gateway.httpclient.connect-timeout` | 5,000 ms | 전역 |
| `spring.cloud.gateway.httpclient.response-timeout` | 30 s | 전역 |
| 라우트별 `metadata.response-timeout` | 600,000 ms (10분) | `api-gateway-ontology`, `api-gateway-domain-whatif`, `ontology-api-direct` |
| `spring.codec.max-in-memory-size` | 1024 MB | 대용량 PDF 온톨로지 요청(base64 본문) 수용 |

장시간 스트리밍 응답(파서의 NDJSON, 분석기의 진행 스트림)은 **첫 바이트가 30초 안에 도착하면**
그 뒤로는 response-timeout에 걸리지 않습니다. 응답 시작 자체가 오래 걸리는 업스트림은
라우트별 `metadata.response-timeout`으로 개별 상향합니다.

---

## 9. 프로파일

| 프로파일 | 설정 파일 | 대상 주소 방식 |
|---|---|---|
| (기본) | `application.yml` | `127.0.0.1:<포트>` — 환경변수로 오버라이드 가능 |
| `docker` | `application.yml` + `application-docker.yml` | 컨테이너 서비스명 DNS — **환경변수 오버라이드 없이 고정** |

`docker` 프로파일에서 라우트는 같은 `id`로 덮어써지며, 다음 차이가 있습니다.

| 항목 | 기본 | `docker` |
|---|---|---|
| `/api/gateway/robo/analyze` 술어 | `analyze` `pipeline` `search` | `analyze` `pipeline`만 |
| `/robo/**` catch-all | `127.0.0.1:5504` | `robo-data-catalog:5503` |
| `/api/gateway/data-fabric` 재작성 | `/api/gateway/data-fabric/(.*)` → `/$1` | `/api/gateway/data-fabric(.*)` → `$1` |
| `/api/datasources/**` | 없음 | `robo-data-fabric:8004` (신규) |
| 프론트 fallback | `localhost:3000` (Vite) | `robo-frontend:80` (Nginx) |
| olap · whatif · risk-calculator · glossary · langchain · architect 라우트 | 있음 | 없음 |

컨테이너 이름: `robo-antlr-parser`, `robo-analyzer`, `robo-data-catalog`, `robo-data-fabric`,
`robo-text2sql`, `robo-domain-layer`, `robo-agent-scheduler`, `robo-security-api`,
`robo-frontend`.

---

## 10. 환경 변수

| 변수 | 기본값 | 영향 라우트 |
|---|---|---|
| `SERVER_PORT` | `9000` | 게이트웨이 수신 포트 |
| `SPRING_PROFILES_ACTIVE` | (없음) | `docker` 지정 시 컨테이너 라우팅 |
| `ROBO_ANTLR_URL` | `http://127.0.0.1:8081` | `api-gateway-antlr`, `antlr-service` |
| `ROBO_ANALYZER_URL` | `http://127.0.0.1:5502` | `api-gateway-robo-analyze`, `robo-analyzer-service` |
| `ROBO_CATALOG_URL` | `http://127.0.0.1:5503` | `api-gateway-robo-catalog`, `robo-catalog-service` |
| `ROBO_ARCHITECT_URL` | `http://127.0.0.1:8001` | `api-gateway-architect`, `api-gateway-langchain`, `architect-service`, `langchain-service` |
| `ROBO_DATA_FABRIC_URL` | `http://127.0.0.1:8004` | `api-gateway-data-fabric`, `data-fabric-service` |

환경변수가 걸려 있지 않은 대상(text2sql `8000`, ontology `8002`, risk-calculator `8003`,
whatif `8005`, security `8006`, olap `8007`, agent-scheduler `8089`/`8091`, glossary `5504`,
프론트 `3000`)은 `application.yml`에 하드코딩되어 있어 바꾸려면 파일을 수정해야 합니다.

`robo-workspace` 공통 실행기로 기동하면 위 다섯 개 URL이 실제 할당 포트로 자동 주입됩니다.
로컬 실행 포트는 배포 기본값과 다를 수 있으므로(예: Architect API가 `8501`), 직접 실행할 때만
손으로 맞추면 됩니다.

프론트엔드 쪽에서는 `VITE_API_GATEWAY_URL`(기본 `http://localhost:9000`)이 게이트웨이 주소를
가리킵니다.

---

## 11. 프로젝트 구조

```
api-gateway/
├── src/main/java/com/roboanalyz/gateway/
│   ├── ApiGatewayApplication.java     @SpringBootApplication 진입점
│   └── config/CorsConfig.java         CorsWebFilter 빈
├── src/main/resources/
│   ├── application.yml                포트 · CORS · 타임아웃 · 라우트 32개 · actuator · 로깅
│   └── application-docker.yml         docker 프로파일 라우트 오버레이
├── deploy/k8s.yaml                    Deployment + Service (namespace: robo)
├── Dockerfile                         멀티스테이지 · EXPOSE 9000
├── run-gateway.sh                     로컬 실행 편의 스크립트
├── pom.xml                            Spring Boot 2.7.18 · Spring Cloud 2021.0.9
├── mvnw · mvnw.cmd                    Maven Wrapper
└── specs/                             기능별 스펙 (001 라우팅 · 002 CORS · 003 업스트림 설정화)
```

`docker-compose.yml`은 이 저장소에 없습니다. 테스트 소스 디렉터리도 없습니다.

---

## 12. 실행

### 단독 실행

요구사항: JDK 17 (또는 Maven이 지원하는 JDK), Maven 3.9+ 또는 동봉된 `mvnw`

```bash
mvn spring-boot:run
```

```bash
# JAR 패키징 후 실행
mvn clean package -DskipTests
java -jar target/api-gateway-1.0.0-SNAPSHOT.jar
```

```bash
# 업스트림 주소를 바꿔서 실행
ROBO_ANALYZER_URL=http://127.0.0.1:15502 \
ROBO_CATALOG_URL=http://127.0.0.1:15503 \
ROBO_ARCHITECT_URL=http://127.0.0.1:8501 \
mvn spring-boot:run
```

`run-gateway.sh`는 `mvn`이 있으면 `mvn spring-boot:run`, 없으면 `./mvnw spring-boot:run`을
실행하는 래퍼입니다.

### 형제 서비스와 함께

여러 서비스를 함께 띄울 때는 단독 실행 대신 `robo-workspace` 공통 실행기를 씁니다. 각 서비스의
실제 할당 포트가 게이트웨이 환경변수로 자동 주입됩니다.

```cmd
cd robo-workspace
robo.cmd up analyzer
```

### Docker

```bash
docker build -t robo/api-gateway:latest .
docker run -p 9000:9000 -e SPRING_PROFILES_ACTIVE=docker robo/api-gateway:latest
```

멀티스테이지 빌드(빌더 `maven:3.9-eclipse-temurin-17`, 런타임 `eclipse-temurin:17-jre`)이며
힙은 `-Xms256m -Xmx512m`입니다. 컨테이너 헬스체크는 30초 간격으로
`/actuator/health`를 호출합니다(시작 유예 60초, 3회 실패 시 unhealthy).

---

## 13. 운영·관찰

### Actuator

노출 엔드포인트는 `health`, `info`, `gateway` 세 가지입니다.

```bash
# 헬스 (상세 항상 표시)
curl http://localhost:9000/actuator/health

# 적재된 라우트 전체 — 실제 매칭 순서와 대상 URI 확인
curl http://localhost:9000/actuator/gateway/routes

# 특정 라우트
curl http://localhost:9000/actuator/gateway/routes/robo-analyzer-service

# 라우트 리프레시 (설정 변경 반영)
curl -X POST http://localhost:9000/actuator/gateway/refresh
```

`/actuator/gateway/routes`는 **YAML을 읽는 것보다 정확한 진실**입니다 — 프로파일 오버레이와
환경변수 치환이 모두 반영된 최종 상태를 보여줍니다.

### 로깅

| 로거 | 레벨 |
|---|---|
| `org.springframework.cloud.gateway` | `DEBUG` — 라우트 매칭 결과와 필터 체인이 요청마다 출력 |
| `reactor.netty` | `INFO` |

라우팅이 의도와 다를 때 DEBUG 로그에서 어떤 라우트 id가 선택됐는지 바로 확인할 수 있습니다.

### 라우팅 검증

```bash
# 파서로 가는지
curl -i http://localhost:9000/antlr/

# 분석기로 가는지
curl -i http://localhost:9000/api/gateway/robo/analyze/health

# 카탈로그로 가는지
curl -i http://localhost:9000/api/gateway/robo/graph

# preflight
curl -i -X OPTIONS http://localhost:9000/api/gateway/robo/graph \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: GET'
```

---

## 14. 배포

`deploy/k8s.yaml`은 이 서비스 단독의 Deployment + Service입니다.

| 리소스 | 내용 |
|---|---|
| Deployment | `namespace: robo`, replicas 1, image `robo/api-gateway:latest`(엄브렐러 kustomization에서 레지스트리 치환), `SPRING_PROFILES_ACTIVE=docker`, containerPort 9000 |
| Service | `port 9000 → targetPort 9000`, selector `app: api-gateway` |

Ingress는 이 파일에 없습니다 — 클러스터 단일 진입점 연결은 상위 엄브렐러 차트가 담당합니다.

---

## 15. 라우트 추가·수정

라우팅은 전부 YAML 선언이므로 자바 코드를 건드릴 일이 없습니다.

**새 서비스를 붙일 때**

1. `application.yml`의 `routes` 배열에 항목을 추가합니다. 필수 키는 `id`, `uri`,
   `predicates[].Path`이고, 접두를 떼야 하면 `filters[].RewritePath`를, 관례상 모든 라우트에
   `RemoveRequestHeader=Origin`을 넣습니다.
2. **위치가 중요합니다.** 구체적인 경로일수록 위에 둡니다. `/**` fallback(`frontend`)보다
   아래에 두면 절대 매칭되지 않습니다.
3. 대상 주소를 환경별로 바꿔야 하면 `uri: ${MY_SERVICE_URL:http://127.0.0.1:9999}` 형태로
   기본값 있는 플레이스홀더를 씁니다.
4. 응답이 30초 넘게 걸릴 수 있으면 그 라우트에 `metadata.response-timeout`을 지정합니다.
5. 컨테이너 배포도 한다면 `application-docker.yml`에 같은 `id`로 컨테이너 DNS 버전을
   추가합니다.

**경로 접두를 새로 만들 때** — 이미 `/api/gateway/<서비스>/**` 규약이 있으므로 새 접두를
만들기보다 이 형태를 따르는 편이 프론트 코드가 단순해집니다.

**CORS origin을 추가할 때** — 로컬 포트라면 이미 `http://localhost:[*]` 패턴에 걸리므로 추가
작업이 없습니다. 외부 도메인이면 `application.yml`의 `globalcors.allowedOriginPatterns`와
`CorsConfig.java`의 `setAllowedOrigins`/`setAllowedOriginPatterns` 양쪽을 맞춥니다.

---

## 16. 문제 해결

| 증상 | 원인 | 확인·조치 |
|---|---|---|
| 모든 요청이 프론트엔드로 감 | 새 라우트가 `/**` fallback 아래에 선언됨 | `/actuator/gateway/routes`에서 순서 확인 후 위로 이동 |
| `/robo/...`가 예상과 다른 서비스로 감 | 직접 형태 catch-all은 `5504`, 접두 형태 catch-all은 카탈로그 `5503` | §5.3 표 확인. 분석기 소스·검색은 `/api/gateway/robo/...` 사용 |
| `502 Bad Gateway` | 대상 서비스가 떠 있지 않음 | 해당 포트 리스너 확인. 저장소 밖 서비스면 정상 |
| `504 Gateway Timeout` (즉시) | connect-timeout 5초 초과 | 대상 호스트·포트 도달성 확인 |
| `504 Gateway Timeout` (30초 후) | 업스트림이 응답을 시작하지 못함 | 라우트에 `metadata.response-timeout` 상향 검토 |
| CORS 오류 (preflight 실패) | origin이 두 CORS 설정 중 한쪽에만 허용됨 | `CorsConfig.java`와 `globalcors` 양쪽 확인 |
| `Access-Control-Allow-Origin` 헤더 중복 | 업스트림이 자체 CORS 헤더를 붙임 | 해당 라우트에 `RemoveRequestHeader=Origin`이 있는지 확인 |
| 대용량 업로드가 실패 | 인메모리 코덱 한도 | `spring.codec.max-in-memory-size` (현재 1024MB) 확인 |
| NDJSON 스트림이 한꺼번에 도착 | 중간 프록시 버퍼링 | 업스트림이 `X-Accel-Buffering: no`를 보내는지 확인 |
| 환경변수를 바꿨는데 반영 안 됨 | 프로세스 재시작 없이 변경 | 재시작 후 `/actuator/gateway/routes`로 최종 URI 확인 |
| `docker` 프로파일에서 URL 오버라이드가 안 먹음 | `application-docker.yml`은 컨테이너명이 하드코딩 | 컨테이너 이름을 맞추거나 해당 YAML 수정 |

---

## 참고

- [Spring Cloud Gateway Reference](https://docs.spring.io/spring-cloud-gateway/docs/3.1.x/reference/html/)
- [Spring Boot 2.7 Reference](https://docs.spring.io/spring-boot/docs/2.7.18/reference/html/)
