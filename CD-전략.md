# 서비스 CD(지속적 배포) 아키텍처 및 전략

> **배경 및 필요성**
> - **빠른 배포 필요**: 초기 스타트업 특성상 빠른 기능 배포와 피드백 루프가 필수적임.
> - **긴 서비스 체류 시간**: 알고리즘 문제 풀이 서비스 특성상 사용자가 웹 에디터에서 오랜 시간 집중하여 코드를 작성함.
> - **사용자 경험(UX) 보호**: 중단 배포 시 작업 중이던 코드가 유실되거나 연결이 끊겨 사용자 불만이 발생하므로, **백엔드와 프론트엔드 모두 무중단 배포가 필수**임.

---

## 1. Backend & AI (FastAPI) CD 전략

### Backend Blue/Green 배포 아키텍처

```mermaid
flowchart TD
    subgraph CD_Flow [배포 파이프라인]
        A[Git main Push / CI 통과] --> B[Docker Hub에서 새 이미지 Pull]
        B --> C[비활성 컨테이너 실행: Green]
        C --> D{헬스체크 검증}
        D -->|성공 200 OK| E[Nginx 프록시 포트 스위칭 & reload]
        E --> F[이전 컨테이너 안전 종료: Blue]
        D -->|실패| G[신규 컨테이너 즉시 삭제]
        G --> H[기존 Blue 유지 & 롤백 헬스체크]
    end

    subgraph Traffic_Routing [런타임 트래픽 라우팅]
        User[사용자 요청] --> Nginx[Nginx :80/:443]
        Nginx -.->|기존 활성| Blue[Blue 컨테이너 :8081]
        Nginx ==>|스위칭 완료 후| Green[Green 컨테이너 :8082]
    end
```

### 1-1. 브랜치 전략
- 별도의 개발용 서버를 두지 않으므로, **`main` 브랜치로 푸시(또는 PR 머지) 후 CI가 통과하면 CD가 즉시 실행**된다.

### 1-2. 컨테이너 레지스트리
- **Docker Hub 퍼블릭 레포지토리** 사용

### 1-3. 무중단 배포 전략 (Blue/Green)
- **Blue/Green 방식 채택**:
  - 각 서버 컨테이너를 1개씩 운영하므로 롤링 배포 적용이 어려움.
  - 카나리 배포는 단일 인스턴스 메모리 부족(OOM) 위험이 큼.
  - 배포 순간의 일시적 메모리 스파이크를 방어하기 위해 **물리 메모리만큼 Swap 메모리를 증설**하여 Blue/Green 수행.
- **Nginx 리버스 프록시 도입**: Spring 및 FastAPI 컨테이너 앞단에 Nginx를 두어 무중단 트래픽 스위칭 담당.

### 1-4. 헬스체크 (Health Check)
- **FastAPI**: 기동 시간(약 5초 내외)을 고려하여 **10초 동안 2초 간격(총 5회)** 체크
- **Spring Boot**: 컨테이너 기동 시간(JVM/커넥션 풀)을 고려하여 **60초 동안 5초 간격(총 12회)** 체크

### 1-5. 트래픽 전환 및 구버전 정리
1. **Nginx 스위칭**: 신규 컨테이너 헬스체크 성공 시 프록시 포트 변경 후 `nginx -s reload` (연결 끊김 없는 무중단 리로드).
2. **구버전 종료**: 이전 Blue 컨테이너는 인플라이트 요청 종료 대기 후 `docker stop`으로 안전 종료하여 메모리/CPU 확보.

### 1-6. 배포 실패 및 롤백 (Rollback)
- 신규 컨테이너 헬스체크 실패 시 즉시 배포를 중단하고 해당 컨테이너 삭제.
- Nginx 연결을 기존 안정 컨테이너로 유지하며, **롤백 대상 컨테이너의 헬스체크를 재검증**하여 무장애 보장.

### 1-7. 이미지 태그 및 스토리지 관리
- **태그 전략**: 롤백 용이성과 1:1 커밋 추적을 위해 `latest`를 지양하고 **Git Commit SHA** 태그 사용.
- **디스크 용량 관리**: 이미지 생성일시 순으로 정렬하여 **최근 2개(배포용, 롤백용)만 보관**하고 구버전 이미지는 자동 삭제.

### 1-8. 환경변수 관리 전략
- 대상 EC2가 2대에 불과하여 유료 서드파티(AWS Secrets Manager 등) 도입 비용을 배제.
- **EC2 호스트 내부의 `.env` 파일로 관리**:
  - `chmod 600 .env`로 파일 권한을 설정하여 외부 계정 접근 차단.
  - Git 레포지토리(`.gitignore`)에 등록하여 소스코드 유출 원천 방지.

### 1-9. 한계점
- **스모크 테스트 미진행**: API가 100% 개발 완료되지 않아 배포 직후 자동 E2E 스모크 테스트는 생략됨.
- **단일 인스턴스 종속성**: 현재 단일 EC2 기준 스크립트이므로, 향후 인스턴스가 2대 이상으로 스케일아웃될 경우 CI/CD 매니페스트 재작성 필요.

---

## 2. Frontend (React) CD 전략

### Frontend S3 + CloudFront 배포 및 캐싱 아키텍처

```mermaid
flowchart TD
    subgraph Deploy_Steps [S3 순차 업로드 파이프라인]
        A[Git main Push / CI 통과] --> B[React 빌드: dist 생성]
        B --> C[1단계: 번들 JS/CSS 선행 업로드<br/>Cache: 1달 immutable / --delete 금지]
        C --> D[2단계: index.html 덮어쓰기<br/>Cache: no-cache]
        D --> E[3단계: CloudFront Invalidation<br/>대상: /index.html 만 무효화]
    end

    subgraph User_Experience [무중단 세션 보장 원리]
        CF[CloudFront CDN]
        U1[새로운 접속자] -->|1. 항상 최신 index.html 수신| CF
        CF -->|2. 신규 번들 main.new.js 다운로드| U1
        
        U2[기존 접속자: 문제 푸는 중] -.->|3. 남아있는 구버전 번들 chunk.old.js 요청| CF
        CF -.->|4. S3에 파일이 유지되어 에러 없음| U2
    end
```

### 2-1. 브랜치 전략
- `main` 브랜치 푸시 및 CI 통과 시 즉시 S3 배포 및 CDN 갱신이 동작한다.

### 2-2. 호스팅 및 배포 인프라
- **AWS S3 (정적 웹 호스팅) + AWS CloudFront (글로벌 CDN)**
  - 컨테이너나 서버 프로세스 없이 순수 정적 파일(HTML, JS, CSS)만 서빙하여 서버 관리 공수 0원화 및 고가용성 확보.

### 2-3. 무중단 배포 전략
- **Content Hash + 구버전 청크 보존**:
  - 빌드 시 모든 번들 파일명 뒤에 고유 해시(`main.a1b2c.js`)를 부여하여 구/신버전 파일 충돌 방지.
  - S3 동기화 시 **절대 `--delete` 옵션을 사용하지 않음** (이전 청크 보존).
  - 이미 접속해 문제를 풀고 있는 기존 사용자는 남아있는 구버전 청크를 호출하므로 화면 멈춤(`ChunkLoadError`) 없는 무중단 서핑 유지.

### 2-4. 배포 순서 및 캐시 정책
1. **1단계 (번들 선행 업로드)**:
   - 대상: JS, CSS, 이미지 파일
   - 캐시 헤더: `Cache-Control: public, max-age=2592000, immutable` (1달 캐시로 로딩 속도 극대화 & CDN 비용 절감)
2. **2단계 (`index.html` 진입점 업로드)**:
   - 대상: `index.html`
   - 캐시 헤더: `Cache-Control: no-cache, no-store, must-revalidate` (캐싱 금지)
   - 최신 번들을 가리키는 진입점을 마지막에 덮어써서 새 접속자에게 즉시 최신 버전 제공.
3. **3단계 (CDN 캐시 무효화)**:
   - CloudFront에서 **`/index.html`만 Invalidation**을 수행하여 10초 이내 최신화 완료.

### 2-5. 환경변수 관리 전략
- 서버가 없는 서버리스 정적 호스팅이므로 유료 Secrets 서비스 불필요.
- 프론트 환경변수(API URL 등)는 빌드 시점에 JS 코드로 치환(Inlining)되므로 **GitHub Secrets & Variables로 100% 관리**:
  - **AWS 배포 인증키**: GitHub Actions **Secrets**에 암호화 보관.
  - **설정값(`S3_BUCKET_NAME`, `CLOUDFRONT_ID`, `VITE_API_URL`)**: GitHub Actions **Variables**로 분리하여 코드 수정 없이 주입.

### 2-6. 한계점
- **장기 체류 사용자의 구버전 고착**: 사용자가 브라우저 탭을 끄지 않고 며칠 동안 문제를 풀 경우 구버전 JS가 메모리에 유지됨 (추후 새 버전 감지 시 새로고침 유도 팝업 구현 필요).
- **CDN 전파 지연**: CloudFront 캐시 무효화 후 전 세계 엣지 서버로 전파되는 수십 초 동안 일시적인 캐시 불일치 구간이 존재함.

---

## 3. GitHub Actions CD 워크플로우 구현체

### 3-1. Backend & AI Server (Blue/Green) CD 워크플로우
- **파일 경로**: `.github/workflows/backend-cd.yml` (또는 `fastapi-cd.yml`)
- `main` 브랜치에 푸시(또는 PR 머지)되면 SSH를 통해 대상 EC2 인스턴스에 접속하여 Blue/Green 무중단 배포 스크립트를 원격 실행합니다.

```yaml
name: Backend CD Pipeline (Blue/Green)

on:
  push:
    branches: [ main ]

concurrency:
  group: backend-cd-production
  cancel-in-progress: false # 배포 작업의 완주를 위해 진행 중인 배포 취소 안 함

jobs:
  deploy:
    name: Deploy to EC2 via SSH
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Execute Blue/Green Deployment Script
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            export IMAGE_TAG="${{ github.sha }}"
            cd /home/${{ secrets.EC2_USERNAME }}/app
            ./deploy.sh
```

#### [참고] EC2 내부 Blue/Green 무중단 배포 쉘 스크립트 (`deploy.sh`)
```bash
#!/bin/bash
set -e

# 1. 현재 실행 중인 포트 확인 (8081이면 Blue, 8082면 Green)
CURRENT_PORT=$(grep -oE "808[12]" /etc/nginx/conf.d/service-url.inc || echo "8081")

if [ "$CURRENT_PORT" = "8081" ]; then
  TARGET_PORT=8082
  TARGET_COLOR="green"
  OLD_COLOR="blue"
else
  TARGET_PORT=8081
  TARGET_COLOR="blue"
  OLD_COLOR="green"
fi

echo ">> 현재 활성: $OLD_COLOR ($CURRENT_PORT) -> 신규 배포: $TARGET_COLOR ($TARGET_PORT)"

# 2. 최신 이미지 Pull 및 신규 컨테이너 실행
docker pull my-registry/my-app:$IMAGE_TAG
docker stop my-app-$TARGET_COLOR 2>/dev/null || true
docker rm my-app-$TARGET_COLOR 2>/dev/null || true

docker run -d \
  --name my-app-$TARGET_COLOR \
  -p $TARGET_PORT:8080 \
  --env-file .env \
  my-registry/my-app:$IMAGE_TAG

# 3. 헬스체크 검증 (FastAPI: 2초*5회 / Spring: 5초*12회)
echo ">> 신규 컨테이너 헬스체크 시작 (포트: $TARGET_PORT)..."
HEALTH_SUCCESS=false

for i in {1..10}; do
  STATUS_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$TARGET_PORT/health || true)
  if [ "$STATUS_CODE" = "200" ]; then
    HEALTH_SUCCESS=true
    echo ">> 헬스체크 성공!"
    break
  fi
  echo ">> 헬스체크 대기 중... ($i/10)"
  sleep 2
done

# 헬스체크 실패 시 롤백 (신규 컨테이너 삭제 후 배포 중단)
if [ "$HEALTH_SUCCESS" != "true" ]; then
  echo ">> [배포 실패] 헬스체크 실패로 배포를 중단하고 신규 컨테이너를 삭제합니다."
  docker stop my-app-$TARGET_COLOR || true
  docker rm my-app-$TARGET_COLOR || true
  exit 1
fi

# 4. Nginx 트래픽 전환 (reload)
echo "set $service_url http://127.0.0.1:$TARGET_PORT;" | sudo tee /etc/nginx/conf.d/service-url.inc
sudo nginx -s reload
echo ">> Nginx 트래픽 전환 완료: $TARGET_PORT"

# 5. 이전 컨테이너 종료 (Connection Draining 대기)
sleep 5
echo ">> 이전 컨테이너($OLD_COLOR) 안전 종료"
docker stop my-app-$OLD_COLOR || true
docker rm my-app-$OLD_COLOR || true

# 6. 도커 이미지 정리 (최신 2개만 유지)
docker images --format "{{.Repository}}:{{.Tag}} {{.CreatedAt}}" \
  | grep "my-app" \
  | sort -k2 -r \
  | awk '{print $1}' \
  | tail -n +3 \
  | xargs -r docker rmi || true

echo ">> 배포가 성공적으로 완료되었습니다."
```

---

### 3-2. Frontend (React) CD 워크플로우
- **파일 경로**: `.github/workflows/frontend-cd.yml`
- `main` 브랜치에 푸시(또는 PR 머지)되면 빌드 수행 후 번들 선행 업로드, `index.html` 업로드, CloudFront 캐시 무효화를 순차 실행합니다.

```yaml
name: Frontend CD Pipeline (S3 + CloudFront)

on:
  push:
    branches: [ main ]

concurrency:
  group: frontend-cd-production
  cancel-in-progress: false # 배포 일관성을 위해 진행 중인 배포 유지

jobs:
  deploy:
    name: Build, Deploy to S3 & Invalidate CDN
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies (Strict)
        run: npm ci

      # 1. 프로덕션 빌드 (Variables에서 환경변수 주입)
      - name: Production Build
        env:
          VITE_API_BASE_URL: ${{ vars.VITE_API_BASE_URL }}
        run: npm run build

      # 2. AWS 인증 설정
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ vars.AWS_REGION }}

      # 3. 1단계: 정적 애셋 선행 업로드 (1달 캐시, --delete 사용 금지)
      - name: Upload Static Assets to S3
        run: |
          aws s3 sync dist/ s3://${{ vars.S3_BUCKET_NAME }}/ \
            --exclude "index.html" \
            --cache-control "public, max-age=2592000, immutable"

      # 4. 2단계: index.html 업로드 (캐시 없음)
      - name: Upload index.html to S3
        run: |
          aws s3 cp dist/index.html s3://${{ vars.S3_BUCKET_NAME }}/index.html \
            --cache-control "no-cache, no-store, must-revalidate"

      # 5. 3단계: CloudFront 캐시 무효화 (/index.html만 갱신)
      - name: Invalidate CloudFront Cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/index.html"
```

---

### 3-3. GitHub 저장소 필수 환경설정 (Secrets & Variables)

각 레포지토리의 `Settings > Secrets and variables > Actions`에 설정해야 할 항목입니다.

#### Backend (Spring Boot / FastAPI) 저장소
| 구분 | 이름 | 설명 |
| :--- | :--- | :--- |
| **Secrets** | `EC2_HOST` | 배포 대상 EC2 인스턴스 퍼블릭 IP 또는 도메인 |
| **Secrets** | `EC2_USERNAME` | EC2 접속 리눅스 계정명 (예: `ubuntu`) |
| **Secrets** | `EC2_SSH_KEY` | EC2 접속용 PEM 개인키 내용 |

#### Frontend (React) 저장소
| 구분 | 이름 | 설명 |
| :--- | :--- | :--- |
| **Secrets** | `AWS_ACCESS_KEY_ID` | S3/CloudFront 권한을 가진 IAM 액세스 키 |
| **Secrets** | `AWS_SECRET_ACCESS_KEY` | IAM 시크릿 액세스 키 |
| **Variables** | `AWS_REGION` | S3 버킷 리전 (예: `ap-northeast-2`) |
| **Variables** | `S3_BUCKET_NAME` | 배포 대상 S3 버킷 이름 |
| **Variables** | `CLOUDFRONT_DISTRIBUTION_ID` | 캐시 무효화 대상 CloudFront 배포 ID |
| **Variables** | `VITE_API_BASE_URL` | 운영 백엔드 API 도메인 주소 |


### 4. 한계지점 보완지점
- 트래픽 증가로 인한 서버 증설
    - 현재 blue/green 배포 시 동일 서비스의 기존 버전과 신규 버전 컨테이너 순간적으로 하나의 EC2 안에 동시에 실행된다
    - 현재는 이를 대비해 swap 메모리를 잠깐 열어서 해결하는 방식으로 OOM을 대비하고 있지만, 트래픽과 컨테이너의 메모리 사용량이 증가할수록 swap만으로 대비하는 데는 한계가 있음
    - backend, ai server는 트래픽 증가 시 가장 먼저 증설해야되는 서비스인데, 현재 db 컨테이너 2개가 동일한 ec2 안에 있어 서버 인스턴스, 컨테이너 증설 시 db가 병목 지점이 될 수 있음
- 팀 인원 증가로 인한 nginx 설정 관리 문제
    - 현재 blue/green 배포 시 nginx의 proxy 대상 port 변경을 하고 reload하는 방식을 사용한다.
    - 인원이 많아지면 어떤 사람이 어떤 설정을 변경했는지 관리하기 어려워질 수 있다.
        - nginx 설정도 git이나 IaC, 배포 스크립트로 코드로 관리하도록 하여 변경 이력을 남길 필요가 있음
- EC2 내부 .env 환경변수 관리
    - nginx와 마찬가지로 누가 언제 secret을 변경했는지 추적하기 어려움
    - dev, stage, prod 등 환경이 추가되면 관리해야되는 .env 파일이 증가하여 복잡도가 더 커진다.
- ssh 기반 배포
    - 현재 cd는 깃허브 액션에서 ec2로 ssh로 접근한 뒤 배포를 하는 방식이다
    - 서버가 증설될 수록 ssh key 관리가 복잡해질 수 있다.
        - 여러 서버에 각각 ssh 접근 권한을 관리해줘야되기 떄문에 key가 유출 시 문제가 될 수 있음
- DB 마이그레이션 내역까지 롤백하기 힘듦
    - 스키마 변경을 새로운 기능을 포함한 이미지를 배포하기 전에 적용하게 된다면 롤백을 하더라도 db 마이그레이션 내용은 롤백되지 않아 또 다시 장애가 생길 수 있음
