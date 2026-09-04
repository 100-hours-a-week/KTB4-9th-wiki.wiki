### 상황

- 스타트업 상황이기 때문에 비용문제가 중요하다.
- 프로젝트의 Mvp가 빠르게 배포되어야하며
- 개발 초기이기 때문에 하루에도 수십건의 pr이 밀려온다.
- 몰려드는 코드들의 Conflict와 품질을 체크해서 배포 단계로 옮겨야한다.

### Github actions

→ 현재 프로젝트의 레포지토리가 모두 깃헙 환경에서 운영되고 있다. 이런 상황에서 가장 운영이 쉽고 빠른 것은 github actions라고 판단하였다. 

→ 모두 퍼블릭 레포이기 때문에 비용도 들지 않아서 비용이 중요한 팀 상황상 아주 적합하다고 판단하였다.

### 브랜치 전략

- 인프라 운영 인원 및 개발 속도를 고려하여서 따로 개발 서버를 두지 않을 예정이다.
- 그리하여 main 브랜치가 배포 브랜치로 운영하기로 했다.
- 각 개발팀들이 1차적으로 코드를 모으는 dev 브랜치는 실제 배포용은 아니다.

                     ┌───────────────┐
                     │     main      │
                     │ 운영/배포 브랜치  │
                     └───────▲───────┘
                             │
                             │ PR / Merge
                             | CI/CD
                             │
                     ┌───────┴───────┐
                     │      dev      │
                     │ 개발 통합 브랜치  │
                     │ Default Branch│
                     └───────▲───────┘
                             │ CI
               ┌─────────────┼─────────────┐
               │             │             │
               │ PR / Merge  │ PR / Merge  │
               │             │             │
      ┌────────┴──────┐ ┌────┴─────────┐ ┌─┴──────────────┐
      │ user-branch-A │ │ user-branch-B│ │ user-branch-C  │
      │ 기능/작업 브랜치  │ │ 기능/작업 브랜치 │ │ 기능/작업 브랜치   │
      └───────────────┘ └──────────────┘ └────────────────┘

# Backend(Spring) CI

## dev

- Dev 브랜치의 pr은 각 팀원이 2명씩이기 때문에 빠른 Merge가 필요하다고 판단하여 별도 리뷰 승인 후 Merge 정책을 세우지 않았다.


### 1. PR 생성
- `user branch → dev`로 PR이 올라감

### 2. 트리거
- PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)

### 3. CI 코드 검증 수행 (`Gradle build`)
- **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
- **3-2.** CI JVM 버전을 실제 배포 Docker 이미지의 JVM 버전과 일치
- **3-3.** Gradle Cache를 깃허브 액션 캐시와 연결
  - 매 CI마다 Gradle 의존성을 다시 다운로드받는 시간 및 비용 절감
- **3-4.** `./gradlew build --no-daemon` 실행
  - 자바 소스 코드 컴파일
  - 테스트 소스 코드 컴파일
  - 테스트 코드 실행 및 통과 여부 검증
  - JAR / `bootJar` 등 빌드 산출물 생성 가능 여부 검증
    - *이 과정을 검증하기 위해 `gradle check`가 아닌 `gradle build`를 수행*
- **3-4-1.** `Dockerfile` 또는 `.dockerignore`가 변경된 경우 추가로 **Docker Build 검증** 수행
  - 빌드 검증용이므로 레지스트리(Docker Hub 등)에는 이미지를 push하지 않음
- **3-5.** 실패 시 PR Merge 차단
- **3-6.** 동일 PR에 새로운 commit 후 push가 일어나면 기존 실행 중인 CI는 취소하고 최신 commit push 기준으로 CI를 수행 (`concurrency: cancel-in-progress`)
- **3-7.** CI Job 타임아웃은 **10분**으로 설정

### 4. 머지 규칙
- `dev` 브랜치는 **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)

---

## main

- dev → main PR은 main 브랜치가 실제 배포용 브랜치이기 때문에 인프라팀 + 개발팀의 리뷰 승인을 하고 Merge를 하도록 하였다
    - main branch로 merge가 된다면 빠른 배포를 위해 바로 CD가 돌아갈 것이기 때문에
    - 최대한 hotfix 상황을 만들지 않고 최소한의 운영 안정성을 확보하기 위해서 이러한 정책을 선택하였습니다.

### 1. PR 생성
- `dev → main`으로 PR이 올라감
  - **1-1.** PR 주기는 팀원들 요청에 의해 진행할 예정 (하루에 수회 예상)

### 2. 트리거
- PR 생성 또는 새로운 commit push를 트리거로 **CI 실행**

### 3. CI 운영 반영 전 최종 검증 수행
- **3-1.** PR에 올라온 `dev` 기준 소스코드를 GitHub Actions Runner에 checkout
- **3-2.** CI JVM 버전을 실제 배포 Docker 이미지의 JVM 버전과 일치
- **3-3.** Gradle Cache를 GitHub Actions Cache와 연결
- **3-4.** `./gradlew build --no-daemon` 실행
  - Java 소스 코드 컴파일
  - 테스트 소스 코드 컴파일
  - 테스트 코드 실행 및 통과 여부 검증
  - JAR / `bootJar` 등 빌드 산출물 생성 가능 여부 검증
- **3-5.** Docker Image 빌드 및 Docker Hub Push
  - 3-4의 빌드가 성공하면 GitHub Secrets에 등록된 Docker Hub 계정 정보로 로그인
  - **이미지 태그 전략**: 추적성과 안전한 롤백을 위해 `latest` 대신 **Git Commit SHA**를 태그로 부여
  - Docker Buildx와 GitHub Actions 캐시를 활용해 이미지를 빌드하고 Docker Hub 원격 레지스트리로 Push
- **3-6.** CI 실패 시 `main` Merge 차단
- **3-7.** 동일 PR에 새로운 commit push가 발생하면 기존 실행 중인 CI는 취소하고 최신 commit 기준으로 다시 CI를 수행 (`concurrency: cancel-in-progress`)
- **3-8.** CI Job Timeout은 **10분**으로 설정

### 4. 머지 규칙 (Branch Protection Rule)
- `main` 브랜치에는 브랜치 보호 규칙을 설정하여 **CI 성공 + 리뷰 승인** 없이는 Merge할 수 없도록 강제

### 5. 배포 트리거 (CD)
- `main` 브랜치로 **Merge가 완료되면 CD(배포) 파이프라인 트리거**

---

## hotfix

- main 브랜치에 긴급한 수정이 필요한 경우 user → dev → main으로 한다면 시간적으로 상대적으로 오래걸린다.
- 따라서 main 브랜치에 긴급한 수정이 필요한 경우 hotfix 브랜치를 만들어서 수정후 바로 main branch로 pr하는 식으로 진행한다.

### 1. Hotfix 브랜치 생성
- 운영 중인 `main` 브랜치 최신 커밋에서 `hotfix/이슈명` 브랜치 분기

### 2. PR 생성
- 긴급 버그 수정 후 `hotfix → main`으로 PR 생성 및 파이프라인 트리거

### 3. 검증 및 AI 코드 리뷰 (Fast-track)
- **AI 기반 PR 코드 리뷰 도구 사용 (CodeRabbit)**
  - 긴급 상황에서 시간을 아끼기 위해 AI 기반 코드 리뷰(Critical 버그 없음)를 신속 확인 후 Merge 승인
- **3-1. Docker Image 빌드 및 Docker Hub Push**
  - 빌드 및 테스트 통과 후 핫픽스 커밋 SHA 태그(`hotfix-commit-sha`)로 배포용 이미지 빌드 & Push

### 4. CD 트리거 (운영 즉시 배포)
- `main` Merge 즉시 CD 파이프라인이 동작하여 운영 서버에 무중단 배포

### 5. dev 브랜치 역병합 (Back-Merge)
- **`hotfix → dev` (또는 `main → dev`) PR 생성 후 Merge**
  - *다음 정규 배포 때 핫픽스 내용이 덮어씌워져 버그가 재발하는 것 방지*

### 6. 브랜치 정리
- 배포 및 역병합 완료 후 `hotfix` 브랜치 삭제

---

# 프론트엔드 CI

프론트엔드 CI도 앞선 스프링부트와 마찬가지로 dev, main(배포용) 브랜치 전략을 사용한다.

단계는 대략 다음과 같이 설정할 예정이다.

1. user branch에서 Dev로 pr을 올리면 Ci가 트리거가 된다.
2. 환경 세팅 및 의존성 캐싱
3. 의존성 설치
4. 테스트 실행
5. 빌드 검증
6. 통과하면 merge 가능
    1. 통과하지 못하면 merge 불가능

github actions는 실패하면 이메일로 알림이 오기 때문에 실패를 바로 알아차릴 수 있다.

## User branch → dev

### 1. PR 생성
- `user branch → dev`로 PR이 올라감

### 2. 트리거
- PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)

### 3. CI 코드 검증 수행
- **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
- **3-2.** CI Node.js 런타임 버전 통일 (배포 환경과 일치)
- **3-3.** 의존성 캐싱 (`package-lock.json` 해시 키를 GitHub Actions Cache와 연결)
- **3-4.** 의존성 검증
  - `npm ci` 실행 (lockfile 기반 엄격 설치)
- **3-5.** 정적 분석 및 린트 검증
  - `npm run lint` 및 `npx tsc --noEmit` (TypeScript 타입 체크)
- **3-6.** 테스트 코드 실행
  - `npm test` (단위 및 컴포넌트 테스트 통과 여부 검증)
- **3-7.** 빌드 검증
  - `npm run build` (정적 번들 산출물 정상 생성 여부 확인)
- **3-8.** 앞선 테스트 및 검증 실패 시 **PR Merge 차단**
- **3-9.** 동일 PR에 새로운 commit 후 push가 일어나면 기존 실행 중인 CI는 취소하고 최신 commit push 기준으로 CI를 수행 (`concurrency: cancel-in-progress`)
- **3-10.** CI Job 타임아웃은 **10분**으로 설정

### 4. 머지 규칙
- `dev` 브랜치는 **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)


---
## Dev -> main

### 1. PR 생성
- `dev → main`으로 PR이 올라감
  - **1-1.** PR 주기는 팀원들 요청에 의해 진행할 예정 (하루에 수회 예상)

### 2. 트리거
- PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)

### 3. CI 코드 검증 수행
- **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
- **3-2.** CI Node.js 런타임 버전 통일 (배포 환경과 일치)
- **3-3.** 의존성 캐싱 (GitHub Actions Cache 연동)
- **3-4.** 의존성 검증
  - `npm ci` 실행 (lockfile 기반 엄격 설치)
- **3-5.** 정적 분석 및 린트 검증
  - `npm run lint` 및 `npx tsc --noEmit` (TypeScript 타입 체크)
- **3-6.** 테스트 코드 실행
  - `npm test` (단위 및 컴포넌트 테스트 통과 여부 검증)
- **3-7.** 빌드 검증
  - `npm run build` (정적 번들 산출물 정상 생성 여부 확인)
- **3-8.** 앞선 테스트 및 검증 실패 시 **PR Merge 차단**
- **3-9.** 동일 PR에 새로운 commit 후 push가 일어나면 기존 실행 중인 CI는 취소하고 최신 commit push 기준으로 CI를 수행 (`concurrency: cancel-in-progress`)
- **3-10.** CI Job 타임아웃은 **10분**으로 설정

### 4. 머지 규칙 (Branch Protection Rule)
- `main` 브랜치에는 브랜치 보호 규칙을 설정하여 **CI 성공 + 리뷰 승인** 없이는 Merge할 수 없도록 강제

### 5. 배포 트리거 (CD)
- `main` 브랜치로 **Merge가 완료되면 프론트엔드 CD(S3 + CloudFront 배포) 파이프라인 트리거**

## 프론트엔드는 컨테이너로 서빙하는 것이 아니기 때문에 도커 관련 빌드는 없다.

## hotfix

- main 브랜치에 긴급한 수정이 필요한 경우 user → dev → main으로 한다면 시간적으로 상대적으로 오래걸린다.
- 따라서 main 브랜치에 긴급한 수정이 필요한 경우 hotfix 브랜치를 만들어서 수정후 바로 main branch로 pr하는 식으로 진행한다.

### 1. Hotfix 브랜치 생성
- 운영 중인 `main` 브랜치 최신 커밋에서 `hotfix/이슈명` 브랜치 분기

### 2. PR 생성
- 긴급 버그 수정 후 `hotfix → main`으로 PR 생성 및 검증 파이프라인 트리거

### 3. 검증 및 AI 코드 리뷰 (Fast-track)
- **AI 기반 PR 코드 리뷰 도구 사용 (CodeRabbit)**
  - 긴급 상황에서 시간을 아끼기 위해 린트/빌드 통과 및 AI 기반 코드 리뷰(Critical 버그 없음)를 신속 확인 후 Merge 승인

### 4. CD 트리거 (운영 즉시 배포)
- `main` Merge 즉시 CD 파이프라인이 동작(무중단 배포)

### 5. dev 브랜치 역병합 (Back-Merge)
- **`hotfix → dev` (또는 `main → dev`) PR 생성 후 Merge**
  - *다음 정규 배포 때 핫픽스 내용이 덮어씌워져 버그가 재발하는 것 방지*

### 6. 브랜치 정리
- 배포 및 역병합 완료 후 `hotfix` 브랜치 삭제

---

# Fastapi CI

fastapi도 마찬가지로 dev 와 main(배포용) 브랜치로 나누어서 ci 진행합니다.

## User branch -> dev

### 1. PR 생성
- `user branch → dev`로 PR이 올라감

### 2. 트리거
- PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)

### 3. CI 코드 검증 수행
- **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
- **3-2.** CI Python 런타임 버전 통일 (배포 Docker 이미지와 동일, 예: Python 3.11 또는 3.12)
- **3-3.** 의존성 캐싱 (`pip` 또는 `poetry` 캐시를 GitHub Actions Cache와 연동)
- **3-4.** 의존성 검증
  - `pip install -r requirements.txt` (또는 `poetry install`)로 lock된 패키지 설치 및 의존성 충돌 검증
- **3-5.** 정적 분석 및 린트 검증
  - Ruff(린트) 및 mypy(타입 체크) 실행
- **3-6.** 테스트 코드 실행
  - `pytest` (`pytest-asyncio` 포함)로 단위 테스트 및 API 엔드포인트 테스트 통과 여부 검증
- **3-7.** 문법 및 앱 기동 검증
  - `python -m compileall .` (문법 검사) 및 FastAPI 앱 인스턴스 import 정상 로드 확인
- **3-7-1.** `Dockerfile` 또는 `.dockerignore`가 변경된 경우 추가로 **Docker Build 검증** 수행
  - 실제 Docker Image 생성 가능 여부만 검증하며, 검증용이므로 Docker Hub에 Push하지 않음
- **3-8.** 실패 시 `dev` PR Merge 차단
- **3-9.** 동일 PR에 새로운 commit 후 push가 일어나면 기존 실행 중인 CI는 취소하고 최신 commit push 기준으로 다시 수행 (`concurrency: cancel-in-progress`)
- **3-10.** CI Job 타임아웃은 **10분**으로 설정

### 4. 머지 규칙
- `dev` 브랜치는 **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)


## Dev -> main

### 1. PR 생성
- `user branch → dev`로 PR이 올라감

### 2. 트리거
- PR 생성 또는 새로운 commit push를 트리거로 **CI만 실행** (배포 없음)

### 3. CI 코드 검증 수행
- **3-1.** PR에 올라온 소스코드를 GitHub Actions Runner에 checkout
- **3-2.** CI Python 런타임 버전 통일 (배포 Docker 이미지와 동일, 예: Python 3.11 또는 3.12)
- **3-3.** 의존성 캐싱 (`pip` 또는 `poetry` 캐시를 GitHub Actions Cache와 연동)
- **3-4.** 의존성 검증
  - `pip install -r requirements.txt` (또는 `poetry install`)로 lock된 패키지 설치 및 의존성 충돌 검증
- **3-5.** 정적 분석 및 린트 검증
  - Ruff(린트) 및 mypy(타입 체크) 실행
- **3-6.** 테스트 코드 실행
  - `pytest` (`pytest-asyncio` 포함)로 단위 테스트 및 API 엔드포인트 테스트 통과 여부 검증
- **3-7.** 문법 및 앱 기동 검증
  - `python -m compileall .` (문법 검사) 및 FastAPI 앱 인스턴스 import 정상 로드 확인
- **3-7-1.** `Dockerfile` 또는 `.dockerignore`가 변경된 경우 추가로 **Docker Build 검증** 수행
  - 실제 Docker Image 생성 가능 여부만 검증하며, 검증용이므로 Docker Hub에 Push하지 않음
- **3-8.** 실패 시 `dev` PR Merge 차단
- **3-9.** 동일 PR에 새로운 commit 후 push가 일어나면 기존 실행 중인 CI는 취소하고 최신 commit push 기준으로 다시 수행 (`concurrency: cancel-in-progress`)
- **3-10.** CI Job 타임아웃은 **10분**으로 설정

### 4. 머지 규칙
- `dev` 브랜치는 **CI 성공 시에만 Merge 가능** (Branch Protection Rule 적용)

### hotfix

- main 브랜치에 긴급한 수정이 필요한 경우 user → dev → main으로 한다면 시간적으로 상대적으로 오래걸린다.
- 따라서 main 브랜치에 긴급한 수정이 필요한 경우 hotfix 브랜치를 만들어서 수정후 바로 main branch로 pr하는 식으로 진행한다.


### 1. Hotfix 브랜치 생성
- 운영 중인 `main` 브랜치 최신 커밋에서 `hotfix/이슈명` 브랜치 분기

### 2. PR 생성
- 긴급 버그 수정 후 `hotfix → main`으로 PR 생성 및 파이프라인 트리거

### 3. 검증 및 AI 코드 리뷰 (Fast-track)
- **AI 기반 PR 코드 리뷰 도구 사용 (CodeRabbit)**
  - 긴급 상황에서 시간을 아끼기 위해 AI 기반 코드 리뷰(Critical 버그 없음)를 신속 확인 후 Merge 승인
- **3-1. Docker Image 빌드 및 Docker Hub Push**
  - 문법/테스트 통과 후 핫픽스 커밋 SHA 태그(`hotfix-commit-sha`)로 배포용 이미지 빌드 & Push

### 4. CD 트리거 (운영 즉시 배포)
- `main` Merge 즉시 CD 파이프라인이 동작하여 운영 서버(Blue/Green)에 무중단 배포

### 5. dev 브랜치 역병합 (Back-Merge)
- **`hotfix → dev` (또는 `main → dev`) PR 생성 후 Merge**
  - *다음 정규 배포 때 핫픽스 내용이 덮어씌워져 버그가 재발하는 것 방지*

### 6. 브랜치 정리
- 배포 및 역병합 완료 후 `hotfix` 브랜치 삭제
	