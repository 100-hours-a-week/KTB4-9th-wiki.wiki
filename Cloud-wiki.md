# 💡 인프라 기술 선정 및 의사결정서

---

## 0. 클라우드 vs 온프레미스 사용 이유
* **선택:** 클라우드 (Cloud)
* **선정 이유:**
  * 초기 하드웨어 구매 비용 및 설치 시간 절감
  * 트래픽 변동에 따른 유연한 리소스 스케일링 (Scale-up / Scale-out)
  * 물리 서버 장애 및 하드웨어 유지보수 리스크 제거

---

## 1. 어떤 클라우드 서비스를 사용할 것인지
* **선정 벤더:** `AWS` (또는 GCP / NCP / OCI)
* **선정 기준 및 이유:**
  * AI/GPU 인스턴스 지원 현황 및 안정성
  * 팀원들의 숙련도 및 레퍼런스 문서의 풍부함
  * 학생/스타트업 크레딧 지원 여부

---

## 2. 컨테이너로 배포해야 하는 이유 (Docker)
* **환경 일관성:** 로컬 개발 환경과 프로덕션 서버 환경의 불일치("내 컴퓨터에선 되는데?") 방지
* **빠른 배포 및 롤백:** 이미지 기반으로 즉각적인 배포 및 이전 버전 복구 용이
* **리소스 격리:** 단일 서버 내에서 여러 서비스(Backend, Worker, AI)가 의존성 충돌 없이 실행 가능

---

## 3. 인프라 비용 측정 (월 예상)

| 서비스 구분 | 리소스 스펙 | 수량 | 월 예상 비용 (USD) | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend/Backend** | `t3.medium` | 1대 | 약 $30 | - |
| **AI Server** | `g4dn.xlarge` (GPU) | 1대 | 약 $150 | Spot 인스턴스 검토 |
| **Judgement Server** | `t3.large` | 1대 | 약 $60 | 채점/실행 격리용 |
| **Database (RDS)** | `db.t3.medium` | 1대 | 약 $50 | Single-AZ |
| **기타 (S3, ECR, NAT)** | - | - | 약 $30 | 트래픽 종량제 |
| **총 예상 비용** | | | **약 $320 / 월** | |


# ⚙️ 1차 서버 구성 요소 상세

---

## 🌐 1. Frontend & 7. Nginx (Web Server)
* **Frontend:** React / Next.js (빌드 결과물 S3+CloudFront 호스팅 또는 Docker 컨테이너)
* **Nginx (Reverse Proxy):**
  * 역할: SSL/TLS(HTTPS) 인증서 처리, 정적 파일 서빙, Backend/AI 서버로의 라우팅
  * 포트 매핑: `80/443` -> 내부 `8000(Backend)`, `5000(AI)`

---

## 🖥️ 2. Backend & 3. AI Server & 4. Judgement Server
* **2. Backend Server:**
  * 프레임워크: `Spring Boot` / `NestJS` / `FastAPI`
  * 역할: 비즈니스 로직, 회원 관리, DB 트랜잭션, 판정/AI 작업 큐 발행
* **3. AI Server:**
  * 프레임워크: `FastAPI` + PyTorch/TensorFlow
  * 역할: 모델 추론(Inference), 비동기 결과 반환
* **4. Judgement Server (판정/채점 서버):**
  * 역할: 사용자 코드/입력값 격리 실행 및 채점 (Docker-in-Docker 또는 Sandbox)
  * 보안 조치: 네트워크 차단, CPU/메모리 사용량 제한 (Timeout 적용)

---

## 🗄️ 5. Database & 8. Redis
* **5. Database (RDBMS):**
  * 엔진: `PostgreSQL` / `MySQL` (AWS RDS)
  * 백업 정책: 일일 자동 스냅샷 (7일 보관)
* **8. Redis (In-Memory DB):**
  * 용도: 세션 및 JWT 블랙리스트 캐싱, Celery/BullMQ 큐 브로커, 랭킹/조회수 캐싱

---

## ⏳ 9. Batch / Worker
* **역할:** 비동기 무거운 작업 처리 (AI 추론 대기열, 대용량 파일 변환, 정기 데이터 정산)
* **라이브러리/도구:** `Celery` / `BullMQ` / `K8s CronJob`

---

## 📦 10. Registry, S3, Queue, Proxy (기타 인프라)
* **Container Registry:** AWS ECR (도커 이미지 저장소)
* **Object Storage (S3):** 사용자 업로드 파일, AI 모델 가중치 파일, 로그 파일 보관
* **Message Queue:** AWS SQS / RabbitMQ / Redis Streams (작업 버퍼링)
* **6. Monitoring:** Prometheus + Grafana 또는 Datadog (CPU, Memory, Disk, 에러 로그 수집)