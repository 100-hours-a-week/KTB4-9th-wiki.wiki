# 서비스 CI(지속적 통합) 아키텍처 및 파이프라인 명세

> **상황 및 배경**
> - **비용 문제**: 스타트업 상황상 비용 절감이 중요함.
> - **빠른 배포**: 프로젝트의 MVP가 빠르게 배포되어야 함.
> - **다수의 PR**: 개발 초기 단계로 하루에도 수십 건의 PR이 유입됨.
> - **품질 관리**: 몰려드는 코드들의 충돌(Conflict)과 품질을 자동 체크하여 배포 단계로 안전하게 이관해야 함.

---

## 1. CI/CD 도구 및 브랜치 전략

### GitHub Actions 선정 이유
- 모든 프로젝트 레포지토리가 GitHub 환경에서 운영되고 있어 가장 도입이 쉽고 빠름.
- 퍼블릭 레포지토리 환경이므로 Actions 러너 비용이 발생하지 않아 팀 상황에 적합함.

### 브랜치 전략
- 인프라 운영 인원과 개발 속도를 고려하여 별도의 개발 서버를 두지 않음.
- `main` 브랜치를 운영 및 실제 배포 브랜치로 사용.
- `dev` 브랜치는 각 개발팀이 1차적으로 코드를 모으는 기본(Default) 통합 브랜치이며 실제 배포용은 아님.

```mermaid
flowchart TD
    Main[main 브랜치<br/>운영 및 배포]
    Dev[dev 브랜치<br/>1차 개발 통합 / Default]
    UserA[user-branch-A<br/>기능 작업]
    UserB[user-branch-B<br/>기능 작업]
    UserC[user-branch-C<br/>기능 작업]
    Hotfix[hotfix 브랜치<br/>운영 긴급 패치]

    UserA -->|PR / CI 통과 시 Merge| Dev
    UserB -->|PR / CI 통과 시 Merge| Dev
    UserC -->|PR / CI 통과 시 Merge| Dev
    
    Dev -->|PR / CI 통과 + 리뷰 승인| Main
    Main -.->|긴급 수정 필요 시 분기| Hotfix
    Hotfix -->|CodeRabbit 검증 후 Merge| Main
    Hotfix -.->|역병합 Back-Merge| Dev
```

---

## 2. 파트별 CI 파이프라인 비교

| 구분 | Backend (Spring Boot) | Frontend (React) | AI Server (FastAPI) |
| :--- | :--- | :--- | :--- |
| **런타임** | JVM (배포 환경과 일치) | Node.js (배포 환경과 일치) | Python (배포 환경과 일치) |
| **빌드 도구** | Gradle (`./gradlew build`) | npm (`npm ci`, `npm run build`) | pip (`requirements.txt`) |
| **정적 분석** | **Checkstyle (자바 린트 검사)** | ESLint + TypeScript (`tsc`) | Ruff + mypy |
| **테스트 도구** | JUnit / Spring Test | 단위 및 컴포넌트 테스트 | pytest (`pytest-asyncio`) |
| **도커 빌드** | O (Docker Hub Push) | X (순수 정적 번들 서빙) | O (Docker Hub Push) |

---

## 3. Backend (Spring Boot) CI

```mermaid
flowchart LR
    A[PR 트리거] --> B[JVM 세팅 & Gradle 캐시]
    B --> C[./gradlew build<br/>컴파일+테스트+bootJar]
    C --> D{브랜치 구분}
    D -->|user -> dev| E[빌드 검증 완료]
    D -->|dev -> main| F[Docker Build & Push<br/>Tag: Git Commit SHA]
    E --> G[Merge 허용]
    F --> H[Merge 승인 후 CD 트리거]
    C -.->|Dockerfile 변경 시| I[Docker Build 검증<br/>No Push]
```

### 3-1. user branch -> dev
- 각 팀원이 2명씩이므로 빠른 Merge를 위해 별도 리뷰 승인 없이 CI 통과 시 자율 Merge 진행.

1. **PR 생성**: `user branch → dev`로 PR이 올라감
2. **트리거**: PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)
3. **CI 코드 검증 수행 (`Gradle build`)**:
   - **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
   - **3-2.** CI JVM 버전을 실제 배포 Docker 이미지의 JVM 버전과 일치
   - **3-3.** Gradle Cache를 GitHub Actions Cache와 연결 (의존성 재다운로드 시간/비용 절감)
   - **3-4.** **정적 분석 및 린트 검증**:
     - Checkstyle(또는 Spotless)을 실행하여 코드 컨벤션 및 자바 스타일 린트 검사 수행
   - **3-5.** `./gradlew build --no-daemon` 실행
     - 자바 소스 코드 컴파일
     - 테스트 소스 코드 컴파일
     - 테스트 코드 실행 및 통과 여부 검증
     - JAR / `bootJar` 등 빌드 산출물 생성 가능 여부 검증 (*검증을 위해 `check`가 아닌 `build` 수행*)
   - **3-5-1.** `Dockerfile` 또는 `.dockerignore`가 변경된 경우 추가로 **Docker Build 검증** 수행 (검증용이므로 레지스트리 Push 없음)
   - **3-6.** 실패 시 PR Merge 차단
   - **3-7.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 수행 (`cancel-in-progress`)
   - **3-8.** CI Job 타임아웃은 **10분**으로 설정
4. **머지 규칙**: **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)

---

### 3-2. dev -> main
- `main` 브랜치는 실제 배포용 브랜치이므로, 최소한의 운영 안정성 확보를 위해 **인프라팀 + 개발팀의 리뷰 승인 후 Merge** 진행.


1. **PR 생성**: `dev → main`으로 PR이 올라감 (팀원들 요청에 의해 하루 수회 진행)
2. **트리거**: PR 생성 또는 새로운 commit push를 트리거로 **CI 실행**
3. **CI 운영 반영 전 최종 검증 수행**:
   - **3-1.** PR에 올라온 `dev` 기준 소스코드를 GitHub Actions Runner에 checkout
   - **3-2.** CI JVM 버전을 실제 배포 Docker 이미지의 JVM 버전과 일치
   - **3-3.** Gradle Cache를 GitHub Actions Cache와 연결
   - **3-4.** **정적 분석 및 린트 검증**: Checkstyle을 통한 코드 품질 및 컨벤션 검사
   - **3-5.** `./gradlew build --no-daemon` 실행 (컴파일, 테스트, bootJar 검증)
   - **3-6.** **Docker Image 빌드 및 Docker Hub Push**:
     - 린트 및 빌드가 성공하면 GitHub Secrets에 등록된 Docker Hub 계정 정보로 로그인
     - 이미지 태그 전략: 롤백 용이성과 추적성을 위해 `latest` 대신 **Git Commit SHA**를 태그로 부여
     - Docker Buildx와 Actions 캐시를 활용해 이미지를 빌드하고 Docker Hub 원격 레지스트리로 Push
   - **3-7.** CI 실패 시 `main` Merge 차단
   - **3-8.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 수행 (`cancel-in-progress`)
   - **3-9.** CI Job Timeout은 **10분**으로 설정
4. **머지 규칙**: Branch Protection Rule을 설정하여 **CI 성공 + 리뷰 승인** 없이는 Merge 불가
5. **배포 트리거**: `main` 브랜치로 **Merge가 완료되면 CD(배포) 파이프라인 트리거**

---

### 3-3. hotfix
- 긴급 수정이 필요한 경우 `user → dev → main` 절차를 거치면 시간이 오래 걸리므로, `hotfix` 브랜치를 생성하여 `main`으로 직통 PR을 진행.

1. **Hotfix 브랜치 생성**: 운영 중인 `main` 브랜치 최신 커밋에서 `hotfix/이슈명` 브랜치 분기
2. **PR 생성**: 긴급 버그 수정 후 `hotfix → main`으로 PR 생성 및 파이프라인 트리거
3. **검증 및 AI 코드 리뷰 (Fast-track)**:
   - **AI 기반 PR 코드 리뷰 도구 사용 (CodeRabbit)**: 시간을 아끼기 위해 AI 코드 리뷰(Critical 버그 없음)를 신속 확인 후 Merge 승인
   - **3-1. Docker Image 빌드 및 Docker Hub Push**: 빌드 및 테스트 통과 후 핫픽스 커밋 SHA 태그로 배포용 이미지 빌드 & Push
4. **CD 트리거**: `main` Merge 즉시 CD 파이프라인이 동작하여 운영 서버에 무중단 배포
5. **dev 브랜치 역병합 (Back-Merge)**: `hotfix → dev` PR 생성 후 Merge (다음 정규 배포 시 버그 재발 방지)
6. **브랜치 정리**: 배포 및 역병합 완료 후 `hotfix` 브랜치 삭제

---

## 4. Frontend (React) CI

> **특이사항**: 프론트엔드는 S3 + CloudFront 정적 서빙 구조이므로 컨테이너(Docker) 빌드가 없음.

```mermaid
flowchart LR
    A[PR 트리거] --> B[Node.js 세팅 & npm 캐시]
    B --> C[npm ci 의존성 설치]
    C --> D[ESLint & TypeScript tsc 검증]
    D --> E[npm test 실행]
    E --> F[npm run build<br/>정적 번들 dist 생성]
    F --> G{브랜치 구분}
    G -->|user -> dev| H[CI 통과 -> Merge]
    G -->|dev -> main| I[리뷰 승인 -> S3 CD 트리거]
```

### 4-1. user branch -> dev
1. **PR 생성**: `user branch → dev`로 PR이 올라감
2. **트리거**: PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)
3. **CI 코드 검증 수행**:
   - **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
   - **3-2.** CI Node.js 런타임 버전 통일 (배포 환경과 일치)
   - **3-3.** 의존성 캐싱 (`package-lock.json` 해시 키를 GitHub Actions Cache와 연결)
   - **3-4.** 의존성 검증: `npm ci` 실행 (lockfile 기반 엄격 설치)
   - **3-5.** 정적 분석 및 린트 검증: `npm run lint` 및 `npx tsc --noEmit` (TypeScript 타입 체크)
   - **3-6.** 테스트 코드 실행: `npm test` (단위 및 컴포넌트 테스트 통과 검증)
   - **3-7.** 빌드 검증: `npm run build` (정적 번들 산출물 정상 생성 확인)
   - **3-8.** 앞선 테스트 및 검증 실패 시 **PR Merge 차단**
   - **3-9.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 수행 (`cancel-in-progress`)
   - **3-10.** CI Job 타임아웃은 **10분**으로 설정
4. **머지 규칙**: **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)

---

### 4-2. dev -> main
1. **PR 생성**: `dev → main`으로 PR이 올라감 (팀원들 요청에 의해 하루 수회 예상)
2. **트리거**: PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)
3. **CI 코드 검증 수행**:
   - **3-1.** 소스코드 checkout
   - **3-2.** Node.js 런타임 버전 통일
   - **3-3.** 의존성 캐싱 (GitHub Actions Cache 연동)
   - **3-4.** 의존성 검증: `npm ci`
   - **3-5.** 정적 분석 및 린트 검증: `npm run lint`, `npx tsc --noEmit`
   - **3-6.** 테스트 코드 실행: `npm test`
   - **3-7.** 빌드 검증: `npm run build` (환경변수 주입 상태에서 번들 생성 확인, 도커 빌드 없음)
   - **3-8.** 실패 시 **PR Merge 차단**
   - **3-9.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 수행 (`cancel-in-progress`)
   - **3-10.** CI Job 타임아웃은 **10분**으로 설정
4. **머지 규칙**: Branch Protection Rule을 설정하여 **CI 성공 + 리뷰 승인** 없이는 Merge 불가
5. **배포 트리거**: `main` 브랜치로 **Merge가 완료되면 프론트엔드 CD(S3 + CloudFront 배포) 파이프라인 트리거**

---

### 4-3. hotfix
1. **Hotfix 브랜치 생성**: 운영 중인 `main` 브랜치 최신 커밋에서 `hotfix/이슈명` 브랜치 분기
2. **PR 생성**: 긴급 버그 수정 후 `hotfix → main`으로 PR 생성 및 검증 파이프라인 트리거
3. **검증 및 AI 코드 리뷰 (Fast-track)**:
   - **AI 기반 PR 코드 리뷰 도구 사용 (CodeRabbit)**: 린트/빌드 통과 및 AI 기반 코드 리뷰(Critical 버그 없음)를 신속 확인 후 Merge 승인
4. **CD 트리거**: `main` Merge 즉시 CD 파이프라인이 동작하여 S3 업로드 및 CloudFront 캐시 무효화 진행 (무중단 배포)
5. **dev 브랜치 역병합 (Back-Merge)**: `hotfix → dev` PR 생성 후 Merge
6. **브랜치 정리**: 배포 및 역병합 완료 후 `hotfix` 브랜치 삭제

---

## 5. AI Server (FastAPI) CI

```mermaid
flowchart LR
    A[PR 트리거] --> B[Python 세팅 & pip 캐시]
    B --> C[pip install requirements.txt]
    C --> D[Ruff 린트 & mypy 타입 검증]
    D --> E[pytest 테스트 실행]
    E --> F[compileall & 앱 import 검증]
    F --> G{브랜치 구분}
    G -->|user -> dev| H[CI 통과 -> Merge]
    G -->|dev -> main| I[Docker Build & Push<br/>Tag: Git Commit SHA]
```

### 5-1. user branch -> dev
1. **PR 생성**: `user branch → dev`로 PR이 올라감
2. **트리거**: PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)
3. **CI 코드 검증 수행**:
   - **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
   - **3-2.** CI Python 런타임 버전 통일 (배포 Docker 이미지와 일치)
   - **3-3.** 의존성 캐싱 (`pip` 또는 `poetry` 캐시를 GitHub Actions Cache와 연동)
   - **3-4.** 의존성 검증: `pip install -r requirements.txt` (또는 `poetry install`)로 패키지 설치 및 충돌 검증
   - **3-5.** 정적 분석 및 린트 검증: Ruff(린트) 및 mypy(타입 체크) 실행
   - **3-6.** 테스트 코드 실행: `pytest` (`pytest-asyncio` 포함)로 단위/엔드포인트 테스트 검증
   - **3-7.** 문법 및 앱 기동 검증: `python -m compileall .` (문법 검사) 및 FastAPI 앱 인스턴스 import 정상 로드 확인
   - **3-7-1.** `Dockerfile` 또는 `.dockerignore`가 변경된 경우 추가로 **Docker Build 검증** 수행 (검증용이므로 Docker Hub Push 없음)
   - **3-8.** 실패 시 `dev` PR Merge 차단
   - **3-9.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 수행 (`cancel-in-progress`)
   - **3-10.** CI Job 타임아웃은 **10분**으로 설정
4. **머지 규칙**: **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)

---

### 5-2. dev -> main
1. **PR 생성**: `dev → main`으로 PR이 올라감 (팀원들 요청에 의해 하루 수회 예상)
2. **트리거**: PR 생성 또는 새로운 commit push를 트리거로 **CI 실행**
3. **CI 운영 반영 전 최종 검증 수행**:
   - **3-1.** 소스코드 checkout
   - **3-2.** Python 런타임 버전 통일 (배포 환경과 일치)
   - **3-3.** 의존성 캐싱 (GitHub Actions Cache 연동)
   - **3-4.** 의존성 검증: `pip install -r requirements.txt`
   - **3-5.** 정적 분석 및 린트 검증: Ruff 및 mypy 실행
   - **3-6.** 테스트 코드 실행: `pytest` 실행 및 전체 통과 검증
   - **3-7.** 문법 및 기동 검증: `compileall` 문법 검증 및 운영 환경 기준 FastAPI 로드 검증
   - **3-8.** **Docker Image 빌드 및 Docker Hub Push**:
     - 롤백 용이성과 추적성을 위해 `latest` 대신 **Git Commit SHA** 태그 부여
     - Docker Buildx와 Actions 캐시를 적용하여 Docker Hub 원격 레지스트리로 Push
   - **3-9.** 실패 시 `main` PR Merge 차단
   - **3-10.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 수행 (`cancel-in-progress`)
   - **3-11.** CI Job 타임아웃은 **10분**으로 설정
4. **머지 규칙**: Branch Protection Rule을 설정하여 **CI 성공 + 리뷰 승인** 없이는 Merge 불가
5. **배포 트리거**: `main` 브랜치로 **Merge가 완료되면 운영 서버(Blue/Green) CD 배포 파이프라인 트리거**

---

### 5-3. hotfix
1. **Hotfix 브랜치 생성**: 운영 중인 `main` 브랜치 최신 커밋에서 `hotfix/이슈명` 브랜치 분기
2. **PR 생성**: 긴급 버그 수정 후 `hotfix → main`으로 PR 생성 및 파이프라인 트리거
3. **검증 및 AI 코드 리뷰 (Fast-track)**:
   - **AI 기반 PR 코드 리뷰 도구 사용 (CodeRabbit)**: 신속 버그 검토 및 승인
   - **3-1. Docker Image 빌드 및 Docker Hub Push**: 문법/테스트 통과 후 핫픽스 커밋 SHA 태그로 배포용 이미지 빌드 & Push
4. **CD 트리거**: `main` Merge 즉시 CD 파이프라인이 동작하여 운영 서버(Blue/Green)에 무중단 배포
5. **dev 브랜치 역병합 (Back-Merge)**: `hotfix → dev` PR 생성 후 Merge
6. **브랜치 정리**: 배포 및 역병합 완료 후 `hotfix` 브랜치 삭제

---

## 6. GitHub Actions 워크플로우 구현체

### 6-1. Backend (Spring Boot) 워크플로우
- **파일 경로**: `.github/workflows/backend-ci.yml`
- `dev` PR은 Checkstyle 린트 검증 및 Gradle 빌드/테스트를 수행하고, `main` PR은 추가로 배포용 Docker Image 빌드 및 Docker Hub Push를 실행합니다.

```yaml
name: Backend (Spring Boot) CI Pipeline

on:
  pull_request:
    branches: [ dev, main ]
    types: [ opened, synchronize, reopened ]

concurrency:
  group: spring-ci-${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: true

jobs:
  validate-and-build:
    name: Spring Boot CI & Docker Build
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 2

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: '17' # 프로젝트 런타임 버전 지정
          distribution: 'temurin'
          cache: 'gradle'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Run Checkstyle (Java Lint)
        run: ./gradlew checkstyleMain --no-daemon

      - name: Build with Gradle
        run: ./gradlew build --no-daemon

      - name: Check for Dockerfile changes (dev PR)
        if: github.base_ref == 'dev'
        id: docker-diff
        run: |
          CHANGES=$(git diff --name-only HEAD^ HEAD | grep -E 'Dockerfile|\.dockerignore' || true)
          if [ -n "$CHANGES" ]; then
            echo "changed=true" >> $GITHUB_OUTPUT
          else
            echo "changed=false" >> $GITHUB_OUTPUT
          fi

      - name: Docker Build Verification (No Push)
        if: github.base_ref == 'dev' && steps.docker-diff.outputs.changed == 'true'
        run: |
          echo ">> dev PR: Dockerfile 변경 감지로 단순 빌드 검증을 수행합니다."
          docker build -t spring-test:${{ github.sha }} .

      - name: Set up Docker Buildx
        if: github.base_ref == 'main'
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        if: github.base_ref == 'main'
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and Push Docker Image
        if: github.base_ref == 'main'
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/my-spring-app:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

### 6-2. Frontend (React) 워크플로우
- **파일 경로**: `.github/workflows/frontend-ci.yml`
- S3 + CloudFront 정적 호스팅 환경이므로 Docker 빌드/푸시 없이 린트, TypeScript 타입 체크, 단위 테스트, 프로덕션 번들 빌드 검증만 수행합니다.

```yaml
name: Frontend (React) CI Pipeline

on:
  pull_request:
    branches: [ dev, main ]
    types: [ opened, synchronize, reopened ]

concurrency:
  group: frontend-ci-${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: true

jobs:
  validate-frontend:
    name: React Lint, Test & Build Validation
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20 # 프로젝트 런타임 버전 지정
          cache: 'npm'

      - name: Install dependencies (Strict)
        run: npm ci

      - name: Run ESLint & Type Check
        run: |
          npm run lint
          npx tsc --noEmit

      - name: Run Tests
        run: npm test -- --watchAll=false

      - name: Build Verification
        env:
          VITE_API_BASE_URL: https://api.example.com
        run: npm run build
```

---

### 6-3. AI Server (FastAPI) 워크플로우
- **파일 경로**: `.github/workflows/fastapi-ci.yml`
- `dev` PR은 Ruff 린트, mypy 타입 체크, pytest 및 문법 검사를 수행하고, `main` PR은 추가로 배포용 Docker Image 빌드 및 Docker Hub Push를 실행합니다.

```yaml
name: AI Server (FastAPI) CI Pipeline

on:
  pull_request:
    branches: [ dev, main ]
    types: [ opened, synchronize, reopened ]

concurrency:
  group: fastapi-ci-${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: true

jobs:
  validate-and-build:
    name: FastAPI CI & Docker Build
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 2

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11" # 프로젝트 런타임 버전 지정
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install ruff mypy pytest pytest-asyncio

      - name: Run Ruff (Linter) & mypy (Type Check)
        run: |
          ruff check .
          mypy .

      - name: Run Tests
        run: pytest -v

      - name: Syntax & App Startup Verification
        run: |
          python -m compileall .
          python -c "import main; print('FastAPI instance loaded successfully')"

      - name: Check for Dockerfile changes (dev PR)
        if: github.base_ref == 'dev'
        id: docker-diff
        run: |
          CHANGES=$(git diff --name-only HEAD^ HEAD | grep -E 'Dockerfile|\.dockerignore' || true)
          if [ -n "$CHANGES" ]; then
            echo "changed=true" >> $GITHUB_OUTPUT
          else
            echo "changed=false" >> $GITHUB_OUTPUT
          fi

      - name: Docker Build Verification (No Push)
        if: github.base_ref == 'dev' && steps.docker-diff.outputs.changed == 'true'
        run: |
          echo ">> dev PR: Dockerfile 변경 감지로 단순 빌드 검증을 수행합니다."
          docker build -t fastapi-test:${{ github.sha }} .

      - name: Set up Docker Buildx
        if: github.base_ref == 'main'
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        if: github.base_ref == 'main'
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and Push Docker Image
        if: github.base_ref == 'main'
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/my-fastapi-app:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

### 6-4. GitHub 저장소 필수 환경설정 (Secrets)

Spring Boot 및 FastAPI 레포지토리는 Docker Hub 원격 이미지 푸시를 위해 각 레포지토리의 `Settings > Secrets and variables > Actions` 메뉴에 아래 2개 시크릿을 등록해야 합니다.

| 시크릿 이름 | 설명 | 등록 대상 레포지토리 |
| :--- | :--- | :--- |
| **`DOCKERHUB_USERNAME`** | Docker Hub 계정 사용자명 | Backend(Spring), AI(FastAPI) |
| **`DOCKERHUB_TOKEN`** | Docker Hub 발급 Access Token | Backend(Spring), AI(FastAPI) |

### 7. 한계지점, 보완지점
PR이 merge 되지 않더라도 레지스트리에 사용되지 않는 image가 생성될 수 있다.

hotfix에서는 빠르게 코드를 반영하기 위해 규칙을 좀 풀어놨는데 운영 장애를 직접 수정하는 것이기 때문에 오히려 더 큰 문제를 일으킬 수 있음 → hotfix에 대한 검증이 약함

- main에 hotfix를 하고 난 이후 일시적으로 dev와의 시차가 생김 이걸 다시 동기화하는 절차를 자동화를 하거나 hotfix 절차에 포함시키는 규칙이 필요함

현재 코드 내에 github actions ci/cd yaml 파일이 존재하게끔 되어 있는데

- 개발 인원이 많아질 수록 워크플로우 파일을 의도치 않게 수정하게 될 수 있음

DB 마이그레이션에 대한 검증 부족
- 초기에는 엔티티나 스키마가 변경이 잦을 수 있음
- CI가 단순히 코드에 대한 build/test만 수행하기 때문에 db 마이그레이션에 대한 위험을 발견하기 어려움

외부 시스템 연동 검증 부족
- 현재 서비스가 redis, 채점 서버, ai server, db 등등 외부 시스템 호출이 많기 때문에
- 단위 테스트가 통과하더라도 서비스 간 api, 스펙 설정 등이 달라지면 장애가 발생할 수 있음

테스트 코드가 부족하거나 엄밀하지 않을 경우 CI 신뢰도가 낮아질 수 있음
- 테스트 코드가 통과한다는 것은 작성된 즉, 예측한 문제에 대한 테스트에 통과했다는 뜻이지, 모든 기능이 정상적으로 동작한다라고 보기는 힘듦
- build, test가 통과해도 비즈니스 오류가 있는 기능이 배포 환경에 올라갈 수 있음
