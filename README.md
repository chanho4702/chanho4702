<div align="center">

<img src="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/work-banner.svg" alt="Work — 셀프호스팅 협업 제품군: 문서·이슈·AI 팀원을 우리 서버에서" width="100%" />

<br/>

**셀프호스팅 협업 제품군 — 문서·이슈·AI 팀원을 우리 서버에서.**<br/>
하나의 로그인·게이트웨이(**WorkBase**) 위에 올라가며, 제품마다 따로 도입할 수도 있습니다.

<br/>

<a href="#제품"><img src="https://img.shields.io/badge/제품-5-8FAEFF?style=flat-square&labelColor=121826" alt="제품 5"></a>
<a href="#직접-설치해-보기"><img src="https://img.shields.io/badge/배포-self--hosted-F2A24C?style=flat-square&labelColor=121826" alt="self-hosted"></a>

</div>

<br/>

## 제품

<table>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/workpage-wordmark-dark.svg"><img src="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/workpage-wordmark-light.svg" alt="WorkPage" height="40"></picture>

**팀 문서·위키 — Confluence 대안**

- 스페이스·계층형 페이지, 저장 포맷은 마크다운 — 문서가 에디터에 갇히지 않음
- 실시간 공동 편집 · 인라인 댓글 · 구독 · 리비전 · 라벨 · 백링크
- 템플릿·매크로, 컨플루언스·노션 이관

<a href="https://github.com/chanho4702/WIKI"><code>WIKI</code></a> · <a href="https://github.com/chanho4702/wiki-backend"><code>wiki-backend</code></a> · <a href="https://github.com/chanho4702/collaboration-service"><code>collaboration-service</code></a> · <a href="https://github.com/chanho4702/migration-service"><code>migration-service</code></a>

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/worktrack-wordmark-dark.svg"><img src="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/worktrack-wordmark-light.svg" alt="WorkTrack" height="40"></picture>

**이슈·스프린트 관리(ALM) — Jira 대안**

- 백로그 · 스프린트 · 칸반 · 간트 · 대시보드 · 워크로그
- 워크플로 캔버스·상태/타입 레지스트리, AQL 질의, 자동화
- 한국어 스마트 검색 · 필터 URL 공유

<a href="https://github.com/chanho4702/ALM"><code>ALM</code></a> · <a href="https://github.com/chanho4702/alm-backend"><code>alm-backend</code></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/workmate-wordmark-dark.svg"><img src="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/workmate-wordmark-light.svg" alt="WorkMate" height="40"></picture>

**MCP로 WorkPage·WorkTrack을 직접 다루는 AI 팀원**

- Claude Code·Codex 같은 코딩 에이전트가 MCP 도구 27종으로 이슈를 만들고 옮기고 위키에 보고서를 씀
- 에이전트는 조직 멤버(페르소나) — 모든 기록이 사람이 아닌 페르소나 명의로 남음
- 승인 게이트·예산 상한·킬 스위치, 보고서 없는 완료 금지

<sub>비공개 저장소</sub>

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/worktalk-wordmark-dark.svg"><img src="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/worktalk-wordmark-light.svg" alt="WorkTalk" height="40"></picture>

**사내 게시판**

- 게시글·댓글을 관리하는 게시판 서비스
- WorkBase SSO 한 계정으로 다른 제품과 같이 로그인
- 개인 API 토큰의 게시판 읽기·쓰기 스코프로 자동화

<a href="https://github.com/chanho4702/backend-server"><code>backend-server</code></a>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/workbase-wordmark-dark.svg"><img src="https://raw.githubusercontent.com/chanho4702/chanho4702/main/assets/brand/workbase-wordmark-light.svg" alt="WorkBase" height="40"></picture>

**플랫폼 코어 — Keycloak SSO · 게이트웨이 · 이벤트 기반 MSA 골격**

- Keycloak OIDC 리다이렉트(구글 포함) + 자체 RS256 JWT, 백채널 로그아웃
- Spring Cloud Gateway 단일 진입점 — JWT 조기 차단 · rate-limit, Eureka 디스커버리
- 조직·권한(org-service) · 통합 검색 · Redis Streams 이벤트 · stdout JSON → Alloy → Loki → Grafana 관측

<a href="https://github.com/chanho4702/platform-backend"><code>platform-backend</code></a> · <a href="https://github.com/chanho4702/auth-server"><code>auth-server</code></a> · <a href="https://github.com/chanho4702/gateway-server"><code>gateway-server</code></a> · <a href="https://github.com/chanho4702/eureka-server"><code>eureka-server</code></a> · <sub>infra-settings(비공개)</sub>

</td>
</tr>
</table>

<br/>

## 어떻게 맞물리나

모든 제품은 같은 SSO와 게이트웨이 위에서 돕니다. 사람은 브라우저로, AI 팀원은 MCP로 같은 문을 지나고, WorkMate는 WorkTrack에서 이슈를 집어 일한 뒤 WorkPage에 작업 보고서를 남깁니다.

```mermaid
flowchart LR
    U["팀원<br/>브라우저"] --> GW
    AI["Claude Code · Codex"] -- "MCP · agp_ 토큰" --> GW
    KC["Keycloak SSO"] -. OIDC .-> AUTH["auth-server<br/>RS256 JWT"]
    AUTH -.-> GW
    subgraph BASE["WorkBase"]
        GW["게이트웨이<br/>Spring Cloud Gateway"]
        ORG["조직·권한 · 검색"]
    end
    GW --> WP["WorkPage<br/>위키·문서"]
    GW --> WT["WorkTrack<br/>이슈·스프린트"]
    GW --> WK["WorkTalk<br/>게시판"]
    GW --> WM["WorkMate<br/>MCP 서버"]
    WM -- "claim_issue · 상태 전이" --> WT
    WM -- "create_page · 작업 보고서" --> WP
    WP & WT & WK -. 권한 확인 .-> ORG

    classDef product fill:#121826,stroke:#8FAEFF,color:#F6F5F1
    classDef core fill:#F6F5F1,stroke:#4F63D8,color:#121826
    classDef ext fill:#F2A24C,stroke:#F2A24C,color:#121826
    class WP,WT,WK,WM product
    class GW,ORG,AUTH,KC core
    class U,AI ext
```

<br/>

## 직접 설치해 보기

- **셀프호스팅(온프렘)** — 서버 한 대에 Docker Compose 한 벌로 올립니다. 서비스 이미지는 GitHub Actions가 빌드해 GHCR에 올립니다.
- **오리진 하나** — nginx 아래 `/wiki/`, `/alm/` 처럼 한 주소에서 모든 제품을 씁니다. 로그인은 한 번(Keycloak SSO).
- **설치 옵션은 스위치 하나** — 메일은 `MAIL_MODE`(none / external / relay / full), 통합 검색은 `SEARCH_MODE`(lite 기본 / opensearch / external).
- **필요한 제품만** — WorkBase 위에 WorkPage·WorkTrack·WorkMate·WorkTalk을 골라 올릴 수 있습니다.

<sub>상세 설치 문서는 비공개 인프라 저장소에서 관리합니다.</sub>

<br/>

## 기술 스택

<div align="center">

![Java 24](https://img.shields.io/badge/Java_24-121826?style=for-the-badge&logo=openjdk&logoColor=8FAEFF) ![Spring Boot 4](https://img.shields.io/badge/Spring_Boot_4-121826?style=for-the-badge&logo=springboot&logoColor=8FAEFF) ![Spring Cloud Gateway](https://img.shields.io/badge/Spring_Cloud_Gateway-121826?style=for-the-badge&logo=spring&logoColor=8FAEFF) ![Keycloak](https://img.shields.io/badge/Keycloak-121826?style=for-the-badge&logo=keycloak&logoColor=8FAEFF) ![gRPC](https://img.shields.io/badge/gRPC-121826?style=for-the-badge&logo=google&logoColor=8FAEFF)
<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-121826?style=for-the-badge&logo=postgresql&logoColor=8FAEFF) ![Redis Streams](https://img.shields.io/badge/Redis_Streams-121826?style=for-the-badge&logo=redis&logoColor=8FAEFF) ![OpenSearch](https://img.shields.io/badge/OpenSearch-121826?style=for-the-badge&logo=opensearch&logoColor=8FAEFF) ![MinIO](https://img.shields.io/badge/MinIO-121826?style=for-the-badge&logo=minio&logoColor=8FAEFF)
<br/>
![React 19](https://img.shields.io/badge/React_19-121826?style=for-the-badge&logo=react&logoColor=8FAEFF) ![TypeScript](https://img.shields.io/badge/TypeScript-121826?style=for-the-badge&logo=typescript&logoColor=8FAEFF) ![Vite](https://img.shields.io/badge/Vite-121826?style=for-the-badge&logo=vite&logoColor=8FAEFF) ![TipTap](https://img.shields.io/badge/TipTap-121826?style=for-the-badge&logo=tiptap&logoColor=8FAEFF)
<br/>
![Docker Compose](https://img.shields.io/badge/Docker_Compose-121826?style=for-the-badge&logo=docker&logoColor=8FAEFF) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-121826?style=for-the-badge&logo=githubactions&logoColor=8FAEFF) ![Nginx](https://img.shields.io/badge/Nginx-121826?style=for-the-badge&logo=nginx&logoColor=8FAEFF) ![Grafana Loki](https://img.shields.io/badge/Grafana_Loki-121826?style=for-the-badge&logo=grafana&logoColor=8FAEFF) ![MCP](https://img.shields.io/badge/MCP-121826?style=for-the-badge&logo=modelcontextprotocol&logoColor=8FAEFF)

</div>

<br/>

## 저장소 맵

| 제품 | 저장소 | 역할 |
|---|---|---|
| **WorkPage** | [WIKI](https://github.com/chanho4702/WIKI) | 위키 프론트엔드 (React 19 · TipTap) |
| | [wiki-backend](https://github.com/chanho4702/wiki-backend) | 스페이스·페이지·버전 이력·첨부 정본 |
| | [collaboration-service](https://github.com/chanho4702/collaboration-service) | 실시간 공동 편집 (Hocuspocus / Yjs) |
| | [migration-service](https://github.com/chanho4702/migration-service) | 컨플루언스·노션 이관 엔진 |
| **WorkTrack** | [ALM](https://github.com/chanho4702/ALM) | 이슈 트래커 프론트엔드 |
| | [alm-backend](https://github.com/chanho4702/alm-backend) | 프로젝트·이슈 정본 |
| **WorkMate** | agent-service <sub>(비공개)</sub> | MCP 서버 · 페르소나 · 에이전트 토큰 |
| **WorkTalk** | [backend-server](https://github.com/chanho4702/backend-server) | 게시판 서비스 (board-service) |
| **WorkBase** | [platform-backend](https://github.com/chanho4702/platform-backend) | 조직·권한(org-service) · 통합 검색 · 공유 proto/starter |
| | [auth-server](https://github.com/chanho4702/auth-server) | Keycloak 위임 로그인 · 자체 JWT 발급 |
| | [gateway-server](https://github.com/chanho4702/gateway-server) | 단일 진입점 · 라우팅 · rate-limit |
| | [eureka-server](https://github.com/chanho4702/eureka-server) | 서비스 레지스트리 |
| | infra-settings <sub>(비공개)</sub> | Compose · nginx · 배포 |
| 공용 | [design-system](https://github.com/chanho4702/design-system) | Chanho Design System — Work 제품군 공용 UI |
| | [myFront](https://github.com/chanho4702/myFront) | 제품 사이트 |

<br/>

---

<details>
<summary><b>만든 사람 · 이 플랫폼의 출발점</b> — Chanho Kim, MSA Starter Template과 로드맵</summary>

<br/>

<div align="center">

**Chanho Kim** — Backend Developer · Platform Builder · AI-Driven Engineering

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3500&pause=900&color=8FAEFF&center=true&vCenter=true&width=720&lines=Don%27t+build+services+repeatedly.;Build+a+platform+that+builds+services.)](https://github.com/Chanho-Kim)

</div>

> ### "Don't build services repeatedly. Build a platform that builds services."

현재 AI 기반 개발 환경(**Claude Code · Harness · Superpowers**)을 활용해 개발 생산성을 극대화하는 방법을 연구하고 있습니다.
코드 작성은 더 이상 병목이 아닙니다 — 진짜 병목은 **인프라 · 아키텍처 설계 · 서비스 간 연동**입니다.
그래서 새 프로젝트마다 반복되는 작업을 제거하기 위해 재사용 가능한 **MSA Starter Platform** 을 구축하고 있습니다.

#### 처음 구상한 스택

<div align="center">

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-437291?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Cloud Gateway](https://img.shields.io/badge/Spring_Cloud_Gateway-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)
<br/>
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp_Vault-FFEC6E?style=for-the-badge&logo=vault&logoColor=black)
<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
<br/>
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

</div>

---

## 🎯 목표

- **빠른 프로젝트 시작** — 표준화된 환경으로 보일러플레이트 최소화
- **MSA Best Practice** 기본 적용
- **확장 가능한 아키텍처** — 서비스 / 인프라 교체 및 추가 용이
- **CI/CD 및 모니터링** 기본 제공
- **단계적 성장** — 1단계 (Compose) → 2단계 (K8s) → 3단계 (AI)

---


## 🏗️ MSA Starter Template

> 확장 가능한 MSA(Microservice Architecture) 개발 기본 템플릿
> **단계별 학습 목표 프로젝트** — Docker Compose → Kubernetes + ArgoCD → Spring AI

표준화된 환경에서 빠르게 시작하고, 공통 모듈을 재사용하며, 인프라를 자유롭게 교체·확장할 수 있는 MSA 스타터 템플릿입니다.
로컬 개발(Docker Compose)부터 운영 배포(Kubernetes), AI 기능 확장까지 단계적으로 성장하도록 설계했습니다.

<div align="center">
  <img width="900" alt="MSA Starter Template Architecture with Vault" src="https://github.com/user-attachments/assets/55fcc063-e024-4295-bad6-c3c529622bd5" />
</div>

---

## 🔀 아키텍처 개요

```mermaid
flowchart LR
    Client["Client<br/>(Web / Mobile)"] --> Nginx["Nginx<br/>Reverse Proxy · SSL"]
    Nginx --> Gateway["API Gateway<br/>Spring Cloud Gateway"]
    Gateway --> Services["MSA Services<br/>(Spring Boot)"]
    Keycloak["Keycloak<br/>OAuth2 / OIDC / JWT"] -.JWT 검증.-> Gateway
    Services --> Infra["Infrastructure Layer<br/>MySQL · Redis · Kafka · Vault"]
    Services --> Observe["Observability<br/>Prometheus · Grafana"]
```

요청 흐름: **Client → Nginx → API Gateway → MSA Services**
인증은 **Keycloak** 이 담당하고, Gateway 단에서 JWT를 검증합니다.

---

## 🧩 핵심 구성 요소

### Gateway & 인증
| 구성 | 역할 |
|------|------|
| **Nginx** | Reverse Proxy, Static Files, SSL Termination |
| **API Gateway** (Spring Cloud Gateway) | Routing, Filter, Rate Limiting, Circuit Breaker, Logging |
| **Keycloak** | OAuth2 / OIDC, SSO, JWT, RBAC |

### 공통 모듈 (Common Modules)
| 모듈 | 역할 |
|------|------|
| `starter-core` | 공통 핵심 기능 |
| `starter-security` | 보안 / 인증 / 인가 |
| `starter-logging` | 로그 / MDC / 추적 |
| `starter-domain` | 공통 도메인 / 유틸 |

### 인프라 (Infrastructure Layer)
| 구분 | 구성 | 역할 |
|------|------|------|
| **Data** | MySQL | 관계형 데이터 |
| **Data** | Redis | Cache / Session |
| **Data** | Kafka `선택` | 이벤트 스트리밍 |
| **Data** | OpenSearch `선택` | 검색 / 분석 |
| **Secret** | HashiCorp Vault | DB Password · API Keys · JWT Secret · 외부 서비스 키 관리 |

<details>
<summary><b>Cross-Cutting Infra (2차 이후)</b></summary>

| 구성 | 역할 |
|------|------|
| Config Server | 설정 중앙화 |
| Service Discovery | Eureka / Consul |
| Vault | Secret 관리 |
| OpenTelemetry | 분산 추적 |
| Loki | 로그 수집 |
| Istio `선택` | Service Mesh |

</details>

### 관측 & 모니터링 (Observability)
| 구성 | 역할 |
|------|------|
| **Spring Actuator** | 애플리케이션 모니터링 |
| **Prometheus** | Metrics 수집 |
| **Grafana** | 시각화 / 대시보드 |
| **Alertmanager** | 알림 |

---

## 🔧 DevOps & CI/CD Pipeline

```mermaid
flowchart LR
    A["GitHub<br/>소스"] --> B["Jenkins<br/>빌드/테스트"]
    B --> C["SonarQube<br/>코드 품질"]
    C --> D["Nexus<br/>아티팩트"]
    D --> E["Docker Build<br/>이미지 빌드"]
    E --> F["Registry<br/>Push"]
```

---

## 🚀 단계별 로드맵

#### Phase 1 — Docker Compose 기반 개발환경 ✅
- [x] 핵심 인프라 제공 · 빠른 로컬 개발 환경
- [x] 일관된 개발 경험
- [x] `docker compose up -d` 로 전체 환경 실행

#### Phase 1.5 — 메시징 / 검색 기능 확장 `선택`
- [ ] **Kafka** — 이벤트 처리(비동기)
- [ ] **OpenSearch** — 검색 / 로그 분석

#### Phase 2 — Kubernetes + ArgoCD 배포
- [ ] 컨테이너 오케스트레이션
- [ ] GitOps 기반 배포
- [ ] 확장성 / 고가용성

#### Phase 3 — Spring AI 추가
- [ ] AI Gateway · LLM 연동 (OpenAI, Claude 등)
- [ ] 문서 요약 / 생성
- [ ] 자동화 / 챗봇 등

---

## 📦 배포 환경

| 단계 | 환경 | 구성 |
|------|------|------|
| **1차** | Docker Compose (개발) | Nginx · Gateway · Keycloak · MSA Services · MySQL · Redis · Kafka · OpenSearch · Prometheus · Grafana |
| **2차** | Kubernetes + ArgoCD (운영) | K8s 오케스트레이션 + ArgoCD GitOps 배포 |

---

## ➕ 새 서비스 추가 방법

1. `starter-template` 기반 새 서비스 생성
2. 공통 모듈 의존성 추가
3. `application.yml` / Config 설정
4. Gateway 라우팅 등록
5. 배포 (Compose / K8s)

---

## 📚 학습 포인트

- MSA 기본 구조와 서비스 간 통신
- API Gateway / 인증·인가 (Keycloak, JWT)
- 공통 모듈 설계와 재사용
- 인프라 구성 (DB · 캐시 · 메시징 · 시크릿 관리)
- 관측성(Observability) 및 모니터링 체계
- CI/CD 파이프라인 구축
- 컨테이너 오케스트레이션과 GitOps (K8s · ArgoCD)
- AI 기능 통합 (Spring AI)

> **로드맵 & 공부 정리** — [학습 공간](https://app.notion.com/p/9feba17c225e4cfc9ca149c15c9a3443) · [공부 로드맵](https://app.notion.com/p/380a0d2516be80d49931e9aa35de19ac)

https://chanho4702.github.io/service-architecture/
https://chanho4702.github.io/MyProjectTemplate-architecture/system-architecture.html

</details>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8FAEFF,100:121826&height=110&section=footer" width="100%" />
