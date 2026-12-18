<div align="center">

<img src="profile/chippo-logo-140x140.png" alt="CHIPPO 로고" width="140" />

# 취뽀기원단 학습 로드맵 (CHIPPO)

**목표 직무와 회사를 정하면, AI 역량 진단 결과에 맞춘 날짜별 학습 로드맵을 만들어 주는 예비 사회초년생 취업 준비 서비스**

🔗 [chippo.cloud](https://chippo.cloud)

[![Backend CI](https://github.com/CHIPPOREPPO/app/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/CHIPPOREPPO/app/actions/workflows/backend-ci.yml)
[![Frontend CI](https://github.com/CHIPPOREPPO/app/actions/workflows/frontend-ci.yml/badge.svg)](https://github.com/CHIPPOREPPO/app/actions/workflows/frontend-ci.yml)

</div>

---

## 목차

1. [프로젝트 소개](#1-프로젝트-소개)
2. [주요 기능](#2-주요-기능)
3. [기술 스택과 선택 이유](#3-기술-스택과-선택-이유)
4. [아키텍처](#4-아키텍처)
5. [설치 및 실행 방법](#5-설치-및-실행-방법)
6. [사용 방법](#6-사용-방법)
7. [트러블슈팅과 앞으로의 계획](#7-트러블슈팅과-앞으로의-계획)
8. [팀원](#8-팀원)
9. [참고 자료](#9-참고-자료)
10. [라이선스](#10-라이선스)

---

## 1. 프로젝트 소개

### 프로젝트 동기

혼자 취업을 준비하기 시작하면 대부분 같은 벽에 부딪힙니다.

- **"내가 지금 어느 수준인지"** 객관적으로 알기 어렵습니다.
- **"무엇을, 언제까지, 어떤 순서로"** 공부해야 하는지 정리된 정보가 없습니다.
- 채용 공고, 강의, 자료가 여기저기 흩어져 있어 **스스로 계획을 짜는 데만 많은 시간**이 듭니다.

> <!-- TODO: 팀 사전 설문 결과(응답 수, 주요 응답 비율 등)가 있다면 여기에 한두 줄로 넣어 주세요. -->

### 해결하려는 문제

CHIPPO는 **진단 → 비교 → 계획**을 한 흐름으로 묶어 이 문제를 해결합니다.

1. 직무별 주관식 문항으로 **현재 역량을 진단**하고,
2. 목표 회사의 **실제 채용 공고 요구 역량**과 비교해 부족한 부분을 찾고,
3. 목표일과 하루 공부 시간에 맞춰 **실제 날짜가 박힌 학습 로드맵**을 제시합니다. (첫 실습 과제는 추후 제공)

### 대상 사용자

혼자 취업을 준비하며 시험·면접 같은 목표일이 있는 **예비 사회초년생**

---

## 2. 주요 기능

| 기능 | 설명 |
| --- | --- |
| **SSO 로그인** | 네이버 로그인으로 간편하게 시작 |
| **목표 설정** | 직무, 목표 회사(선택), 목표일, 하루 공부 시간 입력 |
| **주관식 역량 진단** | 직무별 자격증형 문항 세트, 문항마다 여러 NCS 능력단위를 동시에 평가 |
| **2단계 AI 채점** | 1차 AI 채점 + 2차 AI 재검토, **둘 다 통과해야 통과**(보수적 판정) |
| **프롬프트 인젝션 방어** | 답안 제출 시 인젝션 여부를 먼저 검사하고, 검사 장애 시 안전하게 차단(fail-closed) |
| **숙련도 산정** | 난이도 가중 평균으로 역량별 숙련도 0~3단계 산출 |
| **공고 매칭** | ALIO 공공기관 채용정보 Open API로 받은 공고 중 목표 회사·선택 분야의 공고를 보여주고, 공고 제목·요약을 역량명과 매칭해 요구 역량 비교 |
| **날짜별 학습 로드맵** | 숙련도가 낮은 역량부터, 검수된 강의 길이를 기준으로 실제 일정 배정 |
| **채점 문의** | 진단 결과는 "참고용"으로 표시하고, 결과 화면에서 채점 문의 접수 가능 |

### 지원 직무 (7개)

| 직무 | NCS 세분류 코드 |
| --- | --- |
| 클라우드·인프라 | `20010215` (클라우드인프라스트럭쳐엔지니어링) |
| 디지털 마케팅 | `20010502` (IT마케팅) |
| 회계·감사 | `02030201` (회계·감사) |
| 시각디자인 | `08020101` (시각디자인) |
| 전기설비설계 | `19010601` (전기설비설계) |
| 기계안전관리 | `23060101` (기계안전관리) |
| 병원행정 | `06010201` (병원행정) |

> 문항은 **팀이 직접 만들고 검수한 데이터**를, 강의·채용 공고·자격증은 **공공데이터(K-MOOC, ALIO, Q-Net)**를 사용합니다. AI가 만든 가짜 링크나 공고는 보여주지 않습니다.

---

## 3. 기술 스택과 선택 이유

| 영역 | 기술 | 선택 이유 |
| --- | --- | --- |
| Frontend | React, TypeScript, Vite (Node 22) | 컴포넌트 단위 개발과 타입 안정성, 빠른 개발 서버 |
| Backend | Kotlin, Spring Boot (JDK 25), Gradle Kotlin DSL | 안정적인 생태계, Kotlin의 null 안정성과 간결한 문법 |
| Database | PostgreSQL 18, Flyway | 채점 작업 상태·진단 상태 저장, 마이그레이션으로 환경 간 스키마 일관성 유지 |
| AI | Gemini 등 외부 LLM API | 주관식 답안의 루브릭 기반 채점 및 재검토 |
| API 명세 | OpenAPI 3.1, Swagger UI, Prism 목 서버 | 프론트·백엔드가 명세를 기준으로 동시에 개발 |
| CI | GitHub Actions, GHCR | 테스트·빌드 자동화, amd64/arm64 멀티 아키텍처 이미지 게시 |
| 배포 | GKE, Kustomize, ArgoCD | GitOps 방식으로 이미지 태그 커밋만으로 배포 |
| 네트워크 | Cloudflare → GKE Ingress | 단일 도메인, 원본 서버 보호 |
| 개발 서버 | Docker Compose | 팀원 모두 같은 환경에서 실행 |

---

## 4. 아키텍처

### 서비스 구조

하나의 도메인(`chippo.cloud`) 아래에서 `/`는 프론트엔드, `/api`는 백엔드로 나눕니다. 별도 백엔드 도메인을 쓰지 않아 CORS와 SSO 쿠키 문제를 피합니다.

```mermaid
flowchart LR
    U[사용자] --> CF[Cloudflare<br/>chippo.cloud]
    CF --> ING[GKE Ingress]
    ING -- "/" --> FE[chippo-frontend<br/>React + nginx]
    ING -- "/api" --> BE[chippo-backend<br/>Spring Boot]
    BE --> DB[(Cloud SQL<br/>PostgreSQL 18)]
    BE --> AI[외부 AI API<br/>1차 채점 · 2차 재검토]
```

### 비동기 AI 채점

Cloudflare 무료 플랜은 요청 시간이 약 100초로 제한됩니다. AI 채점은 이보다 오래 걸릴 수 있어서 **비동기 처리 + 폴링** 구조를 사용합니다.

```mermaid
sequenceDiagram
    participant F as Frontend
    participant B as Backend
    participant D as PostgreSQL
    participant A as AI API
    F->>B: 답안 제출
    B->>A: 프롬프트 인젝션 검사 (동기)
    B->>D: 채점 작업 저장 (대기 중)
    B-->>F: 작업 ID 반환
    B->>A: 1차 채점 → 2차 재검토 (백그라운드)
    B->>D: 결과 저장
    loop 결과가 나올 때까지
        F->>B: 채점 상태 조회 (폴링)
    end
    B-->>F: 채점 결과
```

### 배포 흐름

```mermaid
flowchart LR
    PR[feature 브랜치 → PR] --> M[main 병합]
    M --> GA[GitHub Actions<br/>테스트 · 빌드]
    GA --> GH[GHCR<br/>sha 태그 이미지]
    GH --> TAG[prod overlay<br/>이미지 태그 커밋]
    TAG --> AR[ArgoCD 자동 동기화]
    AR --> GKE[GKE]
```

### 디렉토리 구조

```
app/
├── frontend/          # React 웹 애플리케이션 (/)
├── backend/           # Spring Boot API 서버 (/api)
├── db/
│   ├── migrations/    # Flyway 마이그레이션 SQL
│   └── seeds/         # 초기 시드 데이터
├── data/              # 팀이 검수한 기준 데이터
│   ├── competencies/  #   직무별 역량 + 키워드 사전
│   ├── questions/     #   주관식 문항 + 채점 루브릭
│   ├── curriculum/    #   강의·자료 + 첫 실습 과제
│   └── job-postings/  #   목표 회사 공식 공고 링크
├── infra/
│   ├── docker/        # 로컬/스테이징 Docker Compose
│   ├── k8s/           # GKE Kustomize 매니페스트
│   └── argocd/        # ArgoCD 설정
├── docs/              # PRD, OpenAPI 명세, API 가이드
├── scripts/           # 데이터 검증·적재 스크립트
└── .github/workflows/ # CI 파이프라인
```

---

## 5. 설치 및 실행 방법

### 사전 준비

- Docker, Docker Compose
- Node.js 22
- JDK 25

### 1) 저장소 받기

```bash
git clone https://github.com/CHIPPOREPPO/app.git
cd app
```

### 2) 데이터베이스 실행

```bash
cp infra/docker/.env.example infra/docker/.env   # 값 수정 (커밋 금지)
docker compose -f infra/docker/compose.yml --env-file infra/docker/.env up -d postgres
```

### 3) 백엔드 실행

```bash
cd backend
./gradlew test build
CHIPPO_DB_PORT=15432 CHIPPO_DB_PASSWORD=<.env 값> CHIPPO_SERVER_PORT=18080 ./gradlew bootRun
```

- 헬스 체크: `GET /api/health`
- API 문서: `/api/swagger-ui.html` (local/staging 전용)

### 4) 프론트엔드 실행

```bash
cd frontend
npm install
cp .env.example .env.local   # VITE_NAVER_CLIENT_ID 등 수정 (커밋 금지)
npm run dev                  # http://127.0.0.1:3443
```

### 한 번에 실행 (Docker Compose)

```bash
docker compose -f infra/docker/compose.yml --env-file infra/docker/.env --profile app up -d --build
```

> 프로덕션 배포(GKE · ArgoCD)는 [`infra/k8s/README.md`](infra/k8s/README.md)를 참고하세요.

---

## 6. 사용 방법

1. **로그인** — 네이버 계정으로 로그인합니다.
2. **목표 설정** — 직무, 목표 회사(선택), 목표일, 하루 공부 시간을 입력합니다.
3. **역량 진단** — 직무별 주관식 문항에 답합니다. 채점 중에는 로딩 화면이 표시됩니다.
4. **결과 확인** — 역량별 숙련도와 목표 회사 공고와의 비교 결과를 봅니다.
5. **로드맵 확인** — 날짜별 학습 일정을 확인하고, 강의·공고 링크는 새 탭으로 엽니다. (첫 실습 과제는 추후 제공)

<!-- TODO: 각 단계 화면 스크린샷 또는 GIF 추가 -->
| 목표 설정 | 역량 진단 | 결과 | 로드맵 |
| :---: | :---: | :---: | :---: |
| (스크린샷) | (스크린샷) | (스크린샷) | (스크린샷) |

### 로그인 없이 화면만 확인하기 (시연 모드)

```bash
cd frontend
npm run dev:demo
```

진단·채점·결과를 브라우저 샘플 데이터로 대신해 화면 전환을 확인할 수 있습니다. (개발 서버 전용)

---

## 7. 트러블슈팅과 앞으로의 계획

### 당면했던 문제와 해결

| 문제 | 해결 |
| --- | --- |
| Cloudflare 무료 플랜의 약 100초 요청 제한으로 AI 채점이 끊김 | 채점을 비동기 작업으로 분리하고 상태를 DB에 저장, 프론트엔드는 폴링 |
| AI 채점 결과를 그대로 믿기 어려움 | 1차 채점 + 2차 재검토, 두 결과가 모두 통과일 때만 통과로 판정 |
| 답안에 AI를 조작하려는 문장이 들어올 수 있음 | 제출 시 프롬프트 인젝션 검사, 검사 실패 시 저장하지 않고 차단 |
| AI가 존재하지 않는 강의·공고를 추천할 위험 | 팀이 검수한 `data/`의 데이터만 사용하도록 제한 |
| 개발 서버(amd64)와 배포 노드(arm64) 아키텍처 차이 | Buildx로 amd64/arm64 멀티 아키텍처 이미지 빌드 |

<!-- TODO: 팀이 실제로 겪은 문제를 더 추가해 주세요. -->

### 앞으로 추가하고 싶은 기능

- 지원 직무 확대 (NCS 분류 전체 데이터는 이미 DB에 적재되어 있음)
- 학습 진도 관리
- 채용 공고 자동 수집 및 마감 알림
- 근거 문서를 참고하는 RAG 기반 채점

### 이 프로젝트를 통해 배운 점

<!-- TODO: 팀원별로 한두 줄씩 작성해 주세요. 예시:
- 최윤서: ...
- 배재현: ...
- 김예지: ...
-->

---

## 8. 팀원 구성 및 역할

### 최윤서 (팀장)
[ @yunseo89 ](https://github.com/yunseo89)

**Frontend & Product**
- 프로젝트 관리 및 일정 조율 (PM)
- 웹 프론트엔드 개발
- UI/UX 설계 및 디자인
- 사용자 인터페이스 구현

---

### 배재현
[ @csnewcs ](https://github.com/csnewcs)

**Backend & Infrastructure**
- 백엔드 및 API 개발
- 데이터베이스 설계 및 관리
- 공공데이터 수집·가공 파이프라인 구축
- 클라우드 인프라 및 DevOps

---

### 김예지
[ @tamina1221 ](https://github.com/tamina1221)

**AI & Data Engineering**
- AI 서비스 기획 및 요구사항 분석
- 데이터 확보 방식 조사·설계 및 AI 데이터 수집·정제·데이터셋 구축
- 프롬프트 엔지니어링 및 AI 응답 구조 설계
- AI 결과 검증 및 평가 기준 설계

---

## 9. 참고 자료

- [NCS 국가직무능력표준](https://www.ncs.go.kr) — 직무 분류 코드 및 능력단위
- 프로젝트 문서
  - [`docs/openapi.yaml`](docs/openapi.yaml) — REST API 명세
  - [`docs/api-guide.md`](docs/api-guide.md) — 프론트엔드 연동 가이드
  - [`data/questions/README.md`](data/questions/README.md) — 문항 작성 가이드
  - [`infra/k8s/README.md`](infra/k8s/README.md) — 배포 가이드
  - [`AGENTS.md`](AGENTS.md) — 개발 규칙 전체

<!-- TODO: 참고한 튜토리얼이나 블로그 링크 추가 -->

---

## 10. 라이선스

<!-- TODO: 팀에서 라이선스를 정한 뒤 수정해 주세요. https://choosealicense.com 참고 -->
이 프로젝트의 라이선스는 아직 정해지지 않았습니다.
