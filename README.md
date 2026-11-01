<div align="center">
  <img src="frontend/src/assets/brand/logo-wordmark.png" width="240" alt="잘타슈 로고" />
  <h1>잘타슈</h1>
  <p><strong>도착했을 때 탈 수 있는 자전거를 찾고, 오르막이 적은 길로 이동하는 대전 공공자전거 서비스</strong></p>
  <p>대여소 잔여 대수 예측 · 고도 기반 경로 비교 · 주행 안내 · 자전거 제보 · 관리자 웹</p>
</div>

> SSAFY 6인 팀 프로젝트의 코드와 설계·운영 기록을 보존한 저장소입니다. 프로젝트 운영용 서버는 반납 대상이므로, 서비스 이해에는 아래 화면과 시연영상을 참고해 주세요.

## 프로젝트 소개

공공자전거를 이용할 때 지도에 표시된 현재 대수만으로는 **대여소에 도착했을 때도 자전거가 남아 있을지** 알기 어렵습니다. 가까운 길을 선택해도 가파른 오르막 때문에 이동이 부담스러울 수 있습니다.

잘타슈는 대전 공공자전거 타슈의 대여소·날씨·과거 이용 이력을 연결해 **예상 잔여 대수와 고갈 위험을 제공**하고, **일반 경로와 오르막이 적은 경로를 비교**하도록 만든 서비스입니다. 모바일 이용 화면과 제보·사용자·자전거를 관리하는 관리자 웹을 함께 구성했습니다.

| 구분 | 내용 |
| --- | --- |
| 개발 기간 | 2026.09 |
| 팀 구성 | 6명 — Infrastructure 1명, Backend 2명, Frontend·AI 2명, Data 1명 |
| 클라이언트 | React 모바일 웹/PWA, Capacitor 기반 Android 앱, React 관리자 웹 |
| 개인 담당 | 장대산 — Infrastructure 중심 |

## 서비스 미리보기

<table>
  <tr>
    <th>실시간 대여소</th>
    <th>잔여 대수 예측</th>
    <th>경로 비교</th>
    <th>경로별 고도</th>
  </tr>
  <tr>
    <td><img src="frontend/public/install/screens/home-map.jpg" width="190" alt="지도에서 대여소별 현재 자전거 수 확인" /></td>
    <td><img src="frontend/public/install/screens/station-forecast.jpg" width="190" alt="시점별 예상 자전거 잔여 대수 확인" /></td>
    <td><img src="frontend/public/install/screens/route-compare.jpg" width="190" alt="일반 경로와 오르막 적은 경로 비교" /></td>
    <td><img src="frontend/public/install/screens/route-elevation.jpg" width="190" alt="경로의 고도와 누적 상승량 확인" /></td>
  </tr>
</table>

*저장소에 포함된 서비스 화면입니다. 화면의 자전거 수와 예측값은 촬영 시점의 예시이며 현재 상태를 의미하지 않습니다.*

## 시연영상

| 구분 | 시연 흐름 | 영상 |
| --- | --- | --- |
| 모바일 | 목적지 검색 → 대여소·경로 선택 → QR 인식 → 주행·반납 → 이용 기록 → 사진 첨부 고장 제보 | 공개 링크 연결 예정 |
| 관리자 웹 | 대여소 이용 현황·히트맵 → 사용자 관리 → 자전거 이용 기록 → 제보 처리 상태 변경 | 공개 링크 연결 예정 |

<!-- 공개 전 확인: 위 두 셀을 각각 [모바일 시연영상 보기](실제 공개 URL), [관리자 시연영상 보기](실제 공개 URL)로 교체합니다. -->
<!-- 원본 영상은 Git에 추가하지 않았습니다. GitHub 첨부 또는 별도 영상 호스팅 후 실제 URL만 연결합니다. 개인정보·계정·민감 화면은 공개 전에 확인합니다. -->

## 핵심 기능

### 모바일

| 기능 | 설명 |
| --- | --- |
| 대여소 탐색 | 지도에서 현재 자전거 수와 대여소 상태를 확인합니다. |
| 잔여 대수 예측 | 대여소별 미래 잔여 대수와 고갈 위험을 제공해 도착 시점의 선택을 돕습니다. |
| 경로 비교 | 일반 자전거 경로와 오르막이 적은 경로의 이동 시간·거리·누적 상승량을 비교합니다. |
| 주행 안내 | 선택한 경로의 이동 방향과 남은 거리, 음성 안내를 제공합니다. |
| 자전거 상태·제보 | QR 인식으로 자전거를 확인하고 사진을 첨부해 고장 등을 제보합니다. |
| 이동 기록 | 이용 이력과 경로, 이동 거리 등을 확인합니다. |

### 관리자 웹

| 기능 | 설명 |
| --- | --- |
| 대여소 이용 현황 | 히트맵과 시간대별 이용 흐름을 확인합니다. |
| 사용자 관리 | 사용자와 이용 내역을 조회하고 이용 제한을 관리합니다. |
| 자전거 관리 | 자전거별 정보와 이용 기록을 확인합니다. |
| 제보 관리 | 제보 내용·사진을 확인하고 처리 상태를 변경합니다. |
| 공지 관리 | 공지사항과 이미지가 포함된 팝업을 관리합니다. |

## 시스템 구성

### 서비스·운영 배치

![잘타슈 인프라 구성도](docs/images/infrastructure-architecture.png)

*프로젝트 발표에 사용한 구성도입니다. 일부 연결은 개략적으로 표현했으며, 실제 수집·예측 경로는 아래 상세 흐름도를 기준으로 설명합니다.*

- EC2 두 대는 **기능별 역할 분리**이며 이중화 구성이 아닙니다.
- Production의 Blue·Green은 **동일한 EC2 안에서 Frontend 1개와 Backend 1개를 묶은 배포 단위**입니다. Nginx는 한 시점에 활성 슬롯으로만 운영 요청을 전달합니다.
- 두 운영 슬롯은 같은 서비스 DB를 공유합니다. 애플리케이션 전환·롤백이 DB 스키마 변경까지 되돌리지는 않습니다.
- Staging은 별도 컨테이너와 서비스 DB를 사용합니다. Kafka 단일 broker 구성은 고가용성을 보장하지 않습니다.
- 관리 UI는 SSH 터널로 접근하고, DB·Kafka·Spark·관측 도구를 공인망에 직접 공개하지 않도록 구성했습니다.

### 수집·예측 경로

```mermaid
flowchart LR
    API["타슈 API / 기상청 관측"] --> COL["Python Collectors"]
    COL --> RAW["로컬 Parquet"]
    RAW -->|장기 원본 보관| S3["Private S3"]
    COL -->|현재 상태| RT["Redis · 실시간 키"]
    COL --> K["Kafka"]
    COL -.->|발행 실패 이벤트| SPOOL["로컬 Spool"]
    SPOOL -.->|재전송| K
    K --> SP["Spark Structured Streaming"]
    SP --> HOT["MySQL · 최근 원본 이력"]
    HOT --> PRED["학습된 LightGBM을 이용한 예측 배치"]
    MODEL["과거 이용 이력으로 학습한 모델"] --> PRED
    PRED --> CACHE["Redis · 예측 키"]
    RT --> BE["Spring Boot"]
    CACHE --> BE
    BE --> APP["모바일 서비스"]
```

원본 장기 보관과 실시간 처리 경로를 분리했습니다. AI는 대여량·반납량 모델과 최근 대여소·날씨 이력을 이용하며, 예측 결과는 Redis에 저장해 Backend가 조회합니다. **오르막 회피는 OSRM·고도 데이터를 이용하는 별도 경로 계산**이며 LightGBM이 길찾기를 학습하는 구조는 아닙니다.

세부 데이터 변환·모델 학습·예측 및 서비스 로직은 팀 담당자가 구현했습니다. 아래 개인 기여는 이를 연결하는 실행 환경·배포·운영 범위로 구분합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 21, Spring Boot 4.1.1, Gradle Wrapper, Spring Data JPA, Spring Security, OAuth2, Actuator |
| Frontend·관리자 | React, TypeScript, Vite, Tailwind CSS, TanStack Query |
| Mobile | Capacitor, Android |
| Data·AI | Python, Apache Kafka, Apache Spark Structured Streaming, Parquet, LightGBM |
| DB·Cache | MySQL 8.4, Redis |
| Routing·Map | OSRM, DEM 고도 데이터, Naver Maps |
| Infra·DevOps | AWS EC2·ECR·S3·IAM, Ubuntu, Docker, Docker Compose, Nginx, Jenkins, JCasC, systemd |
| Observability | Prometheus, Grafana, Loki, Alloy, node_exporter |
| Test | JUnit, Vitest, Testing Library, pytest, Python unittest |

*프로젝트 전체 기술 스택입니다. 개인이 직접 개발한 영역을 의미하지 않으며, 운영 AI 실행 방식은 HTTP API가 아닌 주기적 예측 배치입니다.*

## 개인 기여 — 장대산 / Infrastructure

### 1. 서비스와 데이터 모듈의 실행 환경 연결

- 두 EC2의 Docker·네트워크·계정·실행 경로를 구성하고 서비스·수집 영역과 데이터·배포·관측 영역을 분리했습니다.
- MySQL·Redis, OSRM 세 경로 엔진, 팀의 Collector·Spark 작업·AI 컨테이너가 연결되도록 실행 환경과 Secret 주입 경로를 구성했습니다.
- Redis의 운영 인증·실시간 상태(DB 0), Staging 인증(DB 1), AI 예측(DB 2) 용도를 구분했습니다. Staging도 실시간 상태는 DB 0에서 조회합니다.
- AI 모델 파일을 읽기 전용으로 마운트하고, DB·캐시 접근과 배포에 필요한 권한을 용도별로 분리했습니다.

### 2. 승인형 Blue/Green 배포와 취소 후 정리

`테스트 → SHA 이미지 빌드·ECR push → 비활성 슬롯 배포 → Health Check → 수동 승인 → Nginx 전환 → 응답 확인`

- `develop`은 테스트 후 Staging에 자동 배포하고, `main`은 후보 검증 뒤 수동 승인하도록 Jenkins Pipeline을 구성했습니다.
- 승인 취소 후 후보 컨테이너가 남는 문제에 후처리를 추가했습니다. 후보 SHA가 다르거나 활성 슬롯이면 삭제를 거부하도록 보호 조건을 두었습니다.
- 후처리 SSH 계정 불일치를 수정한 뒤 실제 승인 취소 경로에서 후보 정리와 기존 활성 슬롯 유지 여부를 확인했습니다.
- 전환 후 응답 검사 실패 시 이전 슬롯으로 돌아가는 롤백 로직을 구현했습니다. 모든 실패 경로의 운영 시험을 완료했다는 의미는 아닙니다.

### 3. Jenkins 재시작 후 자격증명 복구

- Controller와 Docker Build Agent를 분리하고 Controller의 내장 executor를 0으로 구성했습니다.
- 재시작 뒤 UI 등록 자격증명이 사라져 저장소 scan 인증이 실패하는 문제를 확인했습니다.
- Docker Secret 공급과 JCasC의 자격증명 ID 선언을 맞추고, 필수 Secret이 없으면 시작을 차단하도록 수정했습니다.
- 당시 서버 재시작 후 자격증명 유지와 Polling 빌드 성공을 확인했습니다.

### 4. 관측·백업·복원

- Prometheus·Grafana·Loki로 서버 자원, 수집 상태와 로그를 확인하는 환경을 구성했습니다.
- MySQL 백업에 중복 실행 lock, 임시 파일, gzip 검사, 완료 파일명 전환과 SHA-256 검사를 적용했습니다.
- 로컬 DB 백업과 S3 업로드 작업을 분리하고, 외부 네트워크와 영구 볼륨이 없는 임시 MySQL에서 복원을 확인했습니다.
- 당시 복원 검증은 두 스키마 확인 범위였습니다. 프로젝트 후속 격리 시험에서는 합성 데이터로 테이블별 행 수·주요 값 비교를 추가했으며, 이를 운영 데이터 전체의 무손실 복구 성과로 확대하지 않습니다.

**담당 범위:** 팀의 Backend 비즈니스 로직, 데이터 변환 코드와 AI 모델 개발·예측 성능은 위 개인 인프라 성과에 포함하지 않습니다.

## 저장소 구조

```text
backend/good-tashu/     Spring Boot API
frontend/              모바일 웹·관리자 웹·Android 프로젝트
data-pipeline/         대여소·날씨 수집과 Kafka → MySQL 스트리밍
tashu-ai/              전처리·학습·예측 배치·평가
osrm/                  도보·자전거·오르막 회피 경로 엔진
infra/                 Jenkins·실행 환경·관측·DB·백업 설정
benchmarks/            Spark 비교 실험 자료
docs/                  AI 설계·구현·피처 계약
exec/                  빌드·배포·외부 서비스·시연 안내
```

## 로컬 실행과 검증

전체 운영 환경은 외부 API 설정·모델 파일·경로 데이터가 필요합니다. 아래 명령은 각 모듈의 개발·검증 시작점이며, 별도 설정 없이 운영 서비스를 그대로 재현하는 명령은 아닙니다. 실제 비밀값과 운영 덤프는 저장소에 추가하지 않습니다.

### Frontend — Backend 없는 화면 개발

Node.js 22 환경에서 저장소 루트 기준으로 실행합니다.

```bash
cd frontend
npm ci
```

`.env.example`을 `.env.local`로 복사하고 `VITE_ENABLE_MSW=true`를 설정한 뒤 실행합니다. 실제 지도·외부 연동에는 별도 설정이 필요합니다.

```bash
npm run dev
```

화면·타입·빌드 검증:

```bash
npm test
npm run lint
npm run build
```

### Backend

JDK 21을 사용합니다. Windows는 `gradlew.bat`, Linux/macOS는 `./gradlew`를 사용합니다.

```powershell
cd backend/good-tashu
.\gradlew.bat test
```

서비스 실행에는 로컬 MySQL·Redis와 환경 설정이 추가로 필요합니다. 설정 순서와 Android APK 빌드, Collector·AI 실행은 [빌드 및 배포 가이드](exec/01-launching.md)를 참고하세요. 이 README 작성 과정에서 위 테스트를 새로 실행하지는 않았습니다.

## 관련 문서

- [빌드 및 배포 가이드](exec/01-launching.md)
- [외부 서비스 설정](exec/02-external-services.md)
- [DB 덤프 범위와 복원 안내](exec/03-db-dump.md)
- [시연 시나리오](exec/04.%20시연시나리오.md)
- [Frontend 개발 안내](frontend/README.md)
- [Production Blue/Green](infra/runtime/production/README.md)
- [Jenkins Controller·Secret 관리](infra/jenkins/README.md)
- [관측 환경](infra/observability/README.md)
- [MySQL 백업·격리 복원](infra/mysql/BACKUP.md)
- [Redis 연결 계약](infra/redis/README.md)
- [실시간 데이터 처리](data-pipeline/streaming/README.md)
- [AI 모델·예측 실행](tashu-ai/README.md)
- [OSRM 실행 환경](osrm/README.md)
