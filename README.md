<div align="center">

<img src="docs/readme/landing.png" alt="Issue Atlas 랜딩 화면" width="820" />

# Issue Atlas

**지역의 문제를, 근거로 읽다**

지역 × 이슈 × 기간을 고르면 공식 통계 · 보도자료 · 기사를 시간과 공간 기준으로 맞춰<br/>
**근거를 먼저, 판단은 그다음에** 보여 주는 지역 이슈 분석 플랫폼

SSAFY 15기 자율 프로젝트 · 기업 연계(스테디윈스) · 2026.10 – 2026.11 · 6인 팀

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.13-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17_%2B_PostGIS-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)

</div>

> 이 저장소는 SSAFY GitLab에서 개발한 원본을 포트폴리오용으로 옮긴 사본입니다.
> 서비스는 프로젝트 기간 동안 `issue-atlas.kr` 에서 운영했습니다.

<br/>

## 목차

- [프로젝트 소개](#프로젝트-소개)
- [주요 기능](#주요-기능)
- [시스템 구조](#시스템-구조)
- [기술 스택](#기술-스택)
- [내가 맡은 일](#내가-맡은-일)
- [팀](#팀)
- [개발 방식](#개발-방식)
- [로컬 실행](#로컬-실행)

<br/>

## 프로젝트 소개

지역 문제를 이야기할 때 숫자는 흩어져 있고, 같은 숫자도 기간 · 경계 · 산출 방식이 달라 비교하기 어렵습니다.
Issue Atlas 는 질문 하나(예: 「여수 미세먼지는 줄어들고 있나」)에 대해

1. 공공 자료에서 **근거를 모으고**
2. 근거가 **같은 조건으로 비교 가능한지** 먼저 확인한 뒤
3. 미리 정한 **이슈 카드 규칙으로 판단**하고
4. 화면의 모든 숫자를 **원문까지 따라갈 수 있게** 합니다.

판단은 규칙으로 계산합니다. AI 는 기사 분류 · 지역과 시간 추출 · 문장 다듬기에만 쓰고 판단에는 쓰지 않아서, 같은 자료로 다시 실행하면 같은 결과가 나옵니다.

| 항목 | 범위 |
| --- | --- |
| 지역 | 광주 5개 구(동구 · 서구 · 남구 · 북구 · 광산구), 여수시 · 행정동 경계 123곳 |
| 이슈 | 대기질(PM2.5), 청년 유출 · 정착 |
| 자료 | KOSIS 통계, 에어코리아 측정자료, 빅카인즈 기사, 시 · 구 보도자료, 온통청년 정책, 지방재정365 세출, SGIS 행정구역 경계 |

<br/>

## 주요 기능

### 1. 근거 → 비교 조건 → 판단 순서의 결과 카드

<img src="docs/design/landing-scroll/baked/screen-map.webp" alt="결과 화면 — 근거 4종과 판단" width="820" />

- **근거 4종**(통계, 기사·보도, 기존 대응, 분모·맥락)을 있는 것과 없는 것 모두 먼저 보여 줍니다.
- **비교 조건 4개**(같은 지표 · 같은 기간 길이 · 같은 경계 · 같은 산출 방식)를 모두 충족해야 판단합니다.
- 판단 문장 아래에 계산값 · 근거 충실도 · 출처 등급과 **「말하지 않는 것」**(원인 · 인과 등 이 숫자로 말할 수 없는 범위)을 함께 적습니다.

### 2. 시공간 뷰 5가지

<img src="docs/design/landing-scroll/baked/screen-judge.webp" alt="변화형 뷰 — 청년 순이동" width="820" />

- **분포형 · 변화형 · 이동형 · 관측 순서 · 사건형** 뷰 가운데 결과가 가진 자료에 맞는 뷰만 켜집니다.
- 측정소 점(월평균 등급 색), 기사 점(주소가 있는 기사 / 행정구역 중심 근사)을 MapLibre 지도 위에 함께 그리고, 시간 슬라이더로 달을 바꿉니다.

### 3. 숫자에서 원문까지

<img src="docs/design/landing-scroll/baked/screen-source.webp" alt="측정소 상세 — 이 값의 근거" width="820" />

- 측정소 · 기사를 누르면 **「이 값의 근거」**와 출처 등급, 원문 링크가 열립니다.
- 보고서에 바로 붙일 수 있는 **각주 복사**(출처 · 자료명 · 날짜 · 조회일)를 제공합니다.
- 기사 본문은 저장하지 않고 요약과 원문 링크만 둡니다.

### 4. 질문 만들기 · 내 질문

- 지도에서 지역을 고르거나 **문장으로 질문**하면 문장에서 지역 · 이슈 · 기간을 읽어 칩으로 보여 줍니다.
- 질문은 자동 저장되고, **다시 실행**하면 회차끼리 결과를 나란히 비교합니다.
- 관리자는 이슈 카드 승인 · 검수 · 새 이슈 후보(카드가 없는 질문)를 관리합니다.

<br/>

## 시스템 구조

```mermaid
flowchart LR
    subgraph SRC["공공 자료"]
        S1["KOSIS · 에어코리아"]
        S2["빅카인즈 · 보도자료"]
        S3["온통청년 · 지방재정365"]
    end

    subgraph ENG["engine · Python"]
        P1["P1 수집"]
        P2["P2 정제<br/>검증 · 중복 · 최신본"]
        P3["P3 지역 · 시간 추출"]
        P4["P4 기사 → 카드 분류<br/>임베딩"]
        AI["문장화 API<br/>FastAPI"]
    end

    DB[("PostgreSQL 17<br/>PostGIS · pgvector")]
    BE["backend · Spring Boot<br/>질문 → 규칙 판정 → 근거 조립"]
    FE["frontend · Next.js<br/>MapLibre 지도"]

    SRC --> P1 -->|raw_record| DB
    DB --> P2 -->|normalized_record · air_monthly| DB
    DB --> P3 --> DB
    DB --> P4 --> DB
    FE -->|/api| BE
    BE <--> DB
    BE -->|판정 결과| AI

    classDef mine fill:#FDE68A,stroke:#D97706,color:#111
    class P2 mine
```

<sub>노란색이 내가 단독으로 맡은 영역입니다. 판정 · 근거 조립 백엔드와 부하 시험도 함께 맡았습니다(아래 「내가 맡은 일」).</sub>

- 레인 사이의 데이터 모양은 [`contracts/`](contracts/) 의 JSON Schema · OpenAPI 로 먼저 합의하고 구현했습니다.
- 배포: GitLab CI/CD 가 `develop` → 개발, `main` → 운영 환경으로 바뀐 구성 요소만 이미지 digest 로 배포합니다. EC2 한 대에서 Nginx · Docker Compose 로 환경을 분리하고 Prometheus · Grafana 로 관측합니다.

<br/>

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · TanStack Query · Zod · MapLibre GL JS · FSD |
| Backend | Java 21 · Spring Boot 4.1 · Spring Data JPA · Spring Security · Flyway · springdoc-openapi |
| Engine | Python 3.13 · FastAPI · psycopg 3 · scikit-learn · uv · ruff |
| Data | PostgreSQL 17 · PostGIS 3.5 · pgvector |
| Test | Vitest · MSW · Playwright · JUnit · Testcontainers · pytest · k6 |
| Infra | Docker Compose · Nginx · GitLab CI/CD · Docker Hub · Prometheus · Grafana · AWS EC2 |

<br/>

## 내가 맡은 일

**박준우** · 데이터 정제(P2) 단독 담당 · 판정 · 근거 백엔드 · 부하 시험

### P2 정제 파이프라인 — [`engine/pipeline/refine`](engine/pipeline/refine) · [`contracts/p2`](contracts/p2)

수집된 원본(`raw_record`)을 검증 · 중복 제거 · 최신본 선택을 거쳐 판정에 쓸 수 있는 정제 레코드로 만드는 단계를 설계부터 구현까지 맡았습니다.

- **계약 우선 설계**: 수집(C1) 스키마를 그대로 검사하고, 정제 레코드 출력 계약을 v0.1 부터 직접 관리했습니다. 같은 입력이면 같은 바이트가 나오도록 출력을 고정했습니다.
- **재수집 · 충돌 처리**: 수집 실행 정보만 다른 레코드는 같은 값을 다시 받은 것으로 보고 마지막 확인본 하나만 남기고, 값이 다른 레코드는 충돌로 보류해 사람이 확인하게 했습니다.
- **기사 처리**: 기사 정제 규칙, 제목 bigram 유사도(0.7 · 3일)로 같은 기사의 전재 묶기, 출처 등급 기준을 만들었습니다. 이용허락을 고려해 요약 뒤 본문을 지운 기사도 정제를 통과하도록 흐름을 바꿨습니다.

### 정제 성능 개선

| 문제 | 한 일 | 결과 |
| --- | --- | --- |
| 에어코리아 3년 치 약 347만 건을 한 번에 읽어 1GB 수집기 컨테이너에 올릴 수 없음 | 원본을 관측 날짜 묶음으로 나눠 정제 · 커밋. 키가 여러 묶음에 걸친 레코드는 따로 모아 결과가 한 번에 정제한 것과 같게 유지 | 최대 메모리 **2,431MB → 73MB**<br/>(합성 288,288건) |
| 시간 단위 정제 행이 3년이면 약 8GB 인데 판정은 월 값만 사용 | 시간값은 검증 · 최신본 선택만 하고 측정소 × 항목 × 월 표(`air_monthly`)에 바로 합산 | 저장 **227MB → 168KB**,<br/>정제 **132초 → 49초**(1개월 치) |
| 새 자료가 몇 건이어도 전체 원본을 다시 정제해 약 40분 | 출처 단위 정제와 「바뀐 출처만」 옵션, 수집 성공 뒤 같은 잠금 안에서 자동 정제 | 바뀐 출처만 정제 |

### 판정 · 근거 백엔드 — Spring Boot

- 논증 판단 배지와 카드 **적용 조건**(C2 v1 `claim.label` · `applicability`) 계약과 구현
- 근거 수요표: 분모 칸 연결, 빈 칸 이유, 보도자료 근거 연결
- 근거 상세의 「이 질문에 쓴 값」 채우기, 기사 원문 상세, 카드 목록 근거 상태 계산
- 관리자 새 이슈 후보 목록 API, Flyway 마이그레이션 작성

### 사용자 여정 부하 시험 — [`docs/perf/user-flow-load-test.md`](docs/perf/user-flow-load-test.md)

k6 로 「지역 → 카드 → 질문 → 결과 → 지도 → 원문」 여정을 동시 사용자 1 → 100명으로 돌리고, Hikari · `pg_stat_statements` · `docker stats` 를 함께 기록해 병목을 찾았습니다.

- 요청 5,080건 **오류 0%**. 다만 DB(CPU 2개)가 **동시 25명에서 포화**
- DB 시간의 **63% 가 보도자료 키워드 매칭 쿼리 하나**였고, 질문 1건마다 같은 매칭이 4번 돌았음
- 질문 없이 조회만 하면 100명에서도 결과 p95 **4ms**. 조회가 느려진 원인은 쿼리가 아니라 질문이 커넥션 풀을 다 잡아서였음
- 효과 큰 순서로 개선안 6가지를 정리하고, 「풀만 키우면 대기 장소만 DB 안으로 옮겨 간다」는 근거를 남겼습니다.

<br/>

## 팀

| 이름 | 주요 담당 |
| --- | --- |
| 박준우 | 데이터 정제(P2) · 판정 · 근거 백엔드 · 부하 시험 |
| 장성우 | 자료 수집(P1) · 백엔드 API · C1 · C2 계약 |
| 최동준 | 기사 분류 · 논증 문장화(AI) · 백엔드 |
| 정우현 | 프론트엔드 · 지역 · 시간 추출(P3) |
| 정호성 | 프론트엔드 · 디자인 시스템 |
| 조석원 | 인프라 · CI/CD · 모니터링 |

<br/>

## 개발 방식

- **계약 우선**: 레인 사이의 입출력을 [`contracts/`](contracts/) 에 JSON Schema · OpenAPI 로 먼저 고정하고, 바꿀 때는 받는 쪽 리뷰를 받았습니다.
- **작업별 실행 계획**: 작업마다 [`docs/plans/`](docs/plans/) 에 완료 조건을 적고 그만큼만 구현했습니다.
- **자동 검사**: push 전 훅이 바뀐 영역만 lint · typecheck · test 를 돌리고, 커밋 메시지 형식을 검사합니다.
- **Jira + GitLab MR**: 이슈 단위 브랜치, Merge commit, 환경별 자동 배포.

<br/>

## 로컬 실행

필요한 것: Node 24(corepack), Java 21, Docker, (engine 작업 시) Python 3.13 + uv

```bash
corepack enable          # pnpm 활성화 (버전은 package.json 에 고정)
pnpm install             # 의존성 설치 + git 훅 연결
cp .env.example .env     # 로컬 값
pnpm infra:up            # PostGIS 기동
pnpm backend:dev         # http://localhost:8080 (Swagger: /swagger-ui.html)
pnpm frontend:dev        # http://localhost:3000
```

| 명령 | 하는 일 |
| --- | --- |
| `pnpm check` | 바뀐 영역만 lint · typecheck · test |
| `pnpm check:all` | 전체 lint · typecheck · test · build · e2e |
| `pnpm engine:test` | engine pytest |

```
├── frontend/    Next.js · FSD (app · pages · widgets · features · entities · shared)
├── backend/     Spring Boot · Flyway 마이그레이션 · k6 부하 시험(loadtest/)
├── engine/      Python · pipeline(수집 · 정제 · 지역 · 시간) · ai(분류) · api(문장화)
├── contracts/   레인 간 계약 (JSON Schema · OpenAPI)
├── deploy/      Compose · CI 배포 · 모니터링
└── docs/        실행 계획 · 성능 기록 · 디자인
```

더 자세한 문서: [포팅 매뉴얼](exec/포팅_매뉴얼.md) · [성능 기록](docs/perf/) · [계약 목록](contracts/README.md)
