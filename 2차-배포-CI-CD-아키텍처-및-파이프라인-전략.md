
## 1. 개요 및 설계 목표

1차 배포 파이프라인은 단일 환경에서 Docker Hub와 수동 Nginx 스위칭 스크립트에 의존하여 배포 속도와 안정성에 한계가 존재했다.
2차 배포 CI/CD는 "개발 피드백 루프의 극대화"와 "운영 환경의 완전 자동화된 무중단 롤링 배포"를 목표로 설계한다.

### 핵심 설계 원칙

1. **개발(Dev) 배포의 무검증 초고속화**:
    - 복잡한 블루/그린 배포 및 수동 승인 절차를 전면 제거.
    - `dev` 브랜치에 코드가 머지되면 CI 통과 즉시 1~2초 만에 개발 서버에 반영(Continuous Deployment).
2. **운영(Prod) 배포의 완전 관리형 무중단 롤링 업데이트**:
    - 스왑 메모리에 의존하던 기존 방식을 버리고, AWS ECS 네이티브 롤링 업데이트(`minimumHealthyPercent: 100`, `maximumPercent: 200`)를 통해 완전 무중단 배포 구현.
3. **보안 및 레지스트리 내부화**:
    - Public Docker Hub에서 AWS ECR (Private Registry)로 전환하여 속도 향상 및 이미지 보안 확보.
    - `.env` 파일 관리에서 **AWS Systems Manager (SSM) Parameter Store** 기반 중앙 집중식 관리로 전환.

---

## 2. 브랜치 전략 및 파이프라인 흐름도

### 2.1 Git 브랜치 파이프라인 구조

```mermaid
flowchart TD
    subgraph FeatureWork ["1. 기능 개발 단계"]
        F1["feature/기능-A"]
        F2["feature/기능-B"]
    end

    subgraph DevPipeline ["2. 개발 환경 파이프라인 - 초고속 반영"]
        PR_Dev["PR 생성 및 머지"]
        DevBranch["dev 브랜치 - 통합"]
        CI_Dev["CI 파이프라인<br/>빌드 및 단위테스트 검증"]
        CD_Dev["Dev CD 파이프라인<br/>도커 빌드 및 배포 트리거"]
        DevServer[("개발 서버 - Dev<br/>단일 EC2 / Docker Compose")]
    end

    subgraph ProdPipeline ["3. 운영 환경 파이프라인 - 안정적 롤링"]
        PR_Prod["운영 PR 검증 - main"]
        MainBranch["main 브랜치 - 배포"]
        CI_Prod["CI 정밀 검증<br/>통합 검증 및 ECR Push"]
        CD_Prod["Prod CD 파이프라인<br/>Task Def 갱신"]
        ProdServer[("운영 서버 - Prod<br/>AWS ECS Fargate 무중단")]
    end

    F1 -->|"PR 생성"| PR_Dev
    F2 -->|"PR 생성"| PR_Dev
    PR_Dev -->|"CI 자동 검증"| CI_Dev
    CI_Dev -->|"머지 완료"| DevBranch
    DevBranch -->|"Push 트리거 - 리뷰 없이 즉시 배포"| CD_Dev
    CD_Dev -->|"인플레이스 갱신"| DevServer

    DevBranch -->|"릴리즈 준비 시 PR"| PR_Prod
    PR_Prod -->|"관리자 승인 및 머지"| MainBranch
    MainBranch -->|"Push 트리거"| CI_Prod
    CI_Prod -->|"ECR 이미지 배포"| CD_Prod
    CD_Prod -->|"무중단 롤링 업데이트"| ProdServer
```

---

### 2.2 브랜치별 상세

| 브랜치 명 | 역할 및 목적 | 트리거 조건 | CI/CD 파이프라인 동작 | 배포 타깃 및 배포 방식 |
| :--- | :--- | :--- | :--- | :--- |
| **`feature/*`** | 개별 기능 개발 및 버그 수정 | 로컬 커밋 및 원격 푸시 | - PR 생성 시 단위 테스트 및 린트 검증 실행<br>- 배포는 발생하지 않음 | 로컬 개발 환경 |
| **`dev`** | 개발팀 코드 통합 및 기능 테스트 (Default) | `feature/*` $\rightarrow$ `dev` 머지 완료 시 | - 빌드 및 테스트 자동 실행<br>- **승인 절차 없음 (Zero Gate)**<br>- 통과 시 즉시 배포 트리거 | **개발 서버 (Dev)**<br>- 단일 EC2<br>- Docker Compose 즉시 갱신 (1~2초) |
| **`main`** | 상용 서비스 운영 및 정식 릴리즈 | `dev` $\rightarrow$ `main` 머지 완료 시 | - 프로덕션 멀티 아키텍처 빌드<br>- AWS ECR 프라이빗 푸시<br>- 보안 취약점 스캔 | **운영 서버 (Prod)**<br>- AWS ECS Fargate<br>- 무중단 롤링 업데이트 |

---

## 3. 서비스별 CI (지속적 통합) 파이프라인 명세

각 레포지토리의 환경 특성(모노레포 vs 독립 레포)에 맞춰 불필요한 빌드를 방지하도록 트리거를 분리 구성함.

---

### [레포지토리 1] 메인 웹 서비스 (Spring Boot + React 모노레포)

#### 3.1 Spring Boot (메인 백엔드)
- **트리거**: `backend/**` 디렉토리 내 파일 변경 시 (Push / PR)
  * 프론트엔드(`frontend/`) 코드만 수정된 경우 백엔드 CI는 자동으로 스킵됨.
- **단계별 파이프라인**:
    1. `actions/checkout@v4`: 소스코드 체크아웃
    2. `actions/setup-java@v4`: JDK 25 (Temurin) 설정
    3. `Gradle Caching`: `~/.gradle/caches` 캐싱을 통한 빌드 시간 단축 (평균 4분 $\rightarrow$ 1분 30초)
    4. `Unit & Slice Test`: `./gradlew test` 실행
    5. `Docker Buildx`: ARM64 타깃 멀티플랫폼 빌드 캐시 검증

#### 3.2 React (프론트엔드)
- **트리거**: `frontend/**` 디렉토리 내 파일 변경 시 (Push / PR)
  * 백엔드(`backend/`) 코드만 수정된 경우 프론트엔드 CI는 자동으로 스킵됨.
- **단계별 파이프라인**:
    1. `actions/setup-node@v4`: Node.js 20.x 설정
    2. `npm / yarn Cache`: 의존성 모듈 캐싱
    3. `Code Quality`: ESLint 및 Prettier 포맷팅 검증
    4. `Production Build`: `npm run build` 번들링 무결성 검증

---

### [레포지토리 2] AI 서비스 (FastAPI 레포)

#### 3.3 FastAPI
- **트리거**: 레포지토리 내 `dev`, `main` 브랜치 Push 또는 PR 생성 시 (전체 트리거)
- **단계별 파이프라인**:
    1. `actions/setup-python@v5`: Python 3.11 설정
    2. `Poetry / Pip Cache`: 가상환경 의존성 캐싱
    3. `Lint & Formatting`: `flake8` 또는 `ruff` 정적 코드 분석
    4. `Automated Test`: `pytest` 단위 테스트 검증

---

### [레포지토리 3] 채점 엔진 (Judge0 포크 레포)

#### 3.4 Judge API & Worker
- **트리거**: 레포지토리 내 `dev`, `main` 브랜치 Push 또는 PR 생성 시 (전체 트리거)
- **단계별 파이프라인**:
    1. API 및 Worker 소스코드 체크아웃
    2. 언어별 런타임 및 의존성 캐싱
    3. 샌드박스 실행 모듈 무결성 검증
    4. Docker 컨테이너 이미지 빌드 검증
---

## 4. 환경별 CD (지속적 배포) 파이프라인 명세

### 4.1 개발 서버 (Dev CD) — 단일 배포 (No Blue/Green)

- **목표**: 2인 인프라 팀과 개발팀 간의 피크 타임 병목 제거. 블루/그린 없이 가장 단순하고 빠르게 배포.
- **배포 절차**:
    1. `dev` 브랜치 푸시 감지 및 CI 성공 확인.
    2. GitHub Actions에서 ECR(또는 로컬 Docker)로 이미지 빌드 및 푸시 (`:dev-latest` 태그).
    3. 개발 EC2 서버로 배포 트리거 (GitHub Actions Self-hosted Runner 또는 AWS SSM Run Command / SSH).
    4. 개발 서버 배포.
    5. 헬스체크 확인 후 Discord/Slack으로 "개발 서버 배포 완료" 알림 발송.
- **특징**:
    - 복잡한 Nginx 포트 스위칭(8081 $\leftrightarrow$ 8082) 스크립트 전면 폐기.
    - 컨테이너 재기동 중 발생하는 1~2초 내외의 순단은 개발 환경 특성상 전면 허용.

---

### 4.2 운영 서버 (Prod CD) — AWS ECS 네이티브 무중단 롤링 배포

- **목표**: 서비스 중단 및 사용자 연결 끊김 없는 안정적 배포.
- **배포 절차**:
    1. `main` 브랜치 푸시 또는 버전 태그(`v*.*.*`) 생성 시 트리거.
    2. **AWS OIDC 인증**: 장기 자격 증명(Access Key) 대신 GitHub Actions OIDC(OpenID Connect)를 통해 안전하게 임시 IAM Role 획득.
    3. **Amazon ECR 로그인 및 이미지 빌드/푸시**:
        - Commit SHA 및 Semantic Version 태그 동시 부여.
        - BuildKit 캐시(`type=gha`)를 활용하여 빌드 시간 60% 단축.
    4. **Task Definition 갱신**:
        - AWS CLI / `amazon-ecs-deploy-task-definition` 액션을 통해 새 ECR 이미지 URI 주입.
    5. **ECS Service 무중단 롤링 업데이트 실행**:
        - 파라미터 설정:
            - `minimumHealthyPercent: 100` (배포 중에도 기존 정상 태스크 100% 유지)
            - `maximumPercent: 200` (새 태스크를 먼저 띄운 후 트래픽 전환)
        - ALB 타깃 그룹 헬스체크 통과 확인 후 이전 태스크 단계적 Graceful Shutdown (Drain 시간 30초).
    6. **배포 완료 검증 및 롤백**:
        - 새 태스크 헬스체크 실패 시 ECS 서킷 브레이커(Deployment Circuit Breaker)가 즉시 감지하여 이전 정상 태스크 정의로 **완전 자동 롤백**.

---

### 4.3 프론트엔드 (Prod CD) — S3 + CloudFront CDN

- **배포 절차**:
    1. React 프로덕션 빌드 완료.
    2. AWS S3 버킷으로 정적 에셋 동기화.
    3. CloudFront 글로벌 엣지 캐시 무효화.
    4. Content Hash 파일명 유지 정책을 통해 이미 접속 중인 사용자의 화면 멈춤 없는 무중단 서빙 보장.

---

## 5. 시크릿 및 설정 관리 전략 (Secret Management)

- **기존 문제점**: EC2 내부에 평문 `.env` 파일을 두고 수동 수정하여 유출 위험 및 다중 서버 확장 불가.
- **개선 전략**:
    1. **일반 환경변수**: **AWS Systems Manager (SSM) Parameter Store** (Standard 무료 티어) 활용.
        - 경로 구조: `/{environment}/{service-name}/{config-key}` (예: `/prod/backend/DB_HOST`)
    2. **민감 정보(DB 비밀번호, JWT 시크릿)**: SSM Parameter Store의 `SecureString` (KMS 암호화) 사용.
    3. **ECS 주입 방식**:
        - Task Definition 내 `secrets` 블록에서 SSM 파라미터 ARN을 매핑.
        - ECS Fargate 에이전트가 컨테이너 기동 시 메모리 환경변수로 자동 주입하여 디스크 평문 저장 원천 차단.

---

## 6. 테스트 및 부하 검증 운영 가이드 (온디맨드 Staging)

상시 테스트 서버를 24시간 가동하지 않고, 필요 시에만 다음과 같이 운영한다.

1. **E2E 및 배포 전 최종 검증**:
    - 개발 서버(Dev)에서 단위/통합 테스트 완료 후, 프로덕션 배포 전 검증은 운영 ECS 클러스터 내의 `staging` 네임스페이스에 태스크를 1개 기동하여 확인.
2. **배틀 피크 부하 테스트 (Performance Test)**:
    - 채점 엔진(Judge Worker Spot ASG) 및 배틀 동시 접속(300~500 RPS) 부하 테스트가 필요할 경우:
    - GitHub Actions의 `load-test.yml` 워크플로우를 수동 트리거(`workflow_dispatch`)하여 테스트용 임시 스팟 EC2 인스턴스를 프로비저닝하고, Locust/k6 테스트 스크립트 실행 후 즉시 인스턴스 자동 종료 (비용 $0원에 수렴).