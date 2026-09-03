# AWS

---

##  목차
1. [인프라 설계 요약 및 핵심 전략](#1-인프라-설계-요약-및-핵심-전략)
2. [리전(Region) 선정: 비용 vs 레이턴시](#2-리전region-선정-비용-vs-레이턴시)
3. [네트워크 아키텍처 (VPC & Subnet)](#3-네트워크-아키텍처-vpc--subnet)
4. [컴퓨팅 아키텍처 (EC2 vs ECS)](#4-컴퓨팅-아키텍처-ec2-vs-ecs)
5. [데이터베이스 전략 (RDS vs EC2 Docker)](#5-데이터베이스-전략-rds-vs-ec2-docker)
6. [보안 그룹 (Security Group) 포트 설계](#6-보안-그룹-security-group-포트-설계)
7. [프론트엔드 및 CDN 배포 (S3 & CloudFront)](#7-프론트엔드-및-cdn-배포-s3--cloudfront)
8. [IAM 권한 거버넌스 및 감사](#8-iam-권한-거버넌스-및-감사)
9. [환경 변수 관리 및 컨테이너 레지스트리](#9-환경-변수-관리-및-컨테이너-레지스트리)

---

## 1. 인프라 설계 요약 및 핵심 전략

* **목표**: 초기 스타트업 및 MVP 3개월 운영 기준 **인프라 비용 극대화 절감 + 운영 복잡도 최소화**
* **핵심 결정**:
  * 단가가 20~25% 저렴한 **미국 서부(오레곤, us-west-2)** 리전 채택
  * 고비용 관리형 서비스(RDS, NAT Gateway, ALB, ECR) 배제
  * **2대의 EC2 인스턴스**에 Docker Compose 기반으로 전체 서비스(App, AI, DB, Judge) 집약

---

## 2. 리전(Region) 선정: 비용 vs 레이턴시

### 2.1. 리전별 `t3.small` 비용 비교 (720시간 기준)

| 리전 | 시간당 단가 (1대) | 월 비용 (1대) | 월 비용 (2대) |
| :--- | :---: | :---: | :---: |
| **서울 (ap-northeast-2)** | $0.0260 | $18.98 | $37.96 |
| **미국 서부 오레곤 (us-west-2)** | **$0.0208** | **$15.18** | **$30.37** |

> **절감 효과**: 서울 리전 대비 **매월 인스턴스 비용 약 20~25% 절감**

### 2.2. 오레곤(us-west-2) 리전 채택 사유
* [cloudping.info](https://www.cloudping.info/) 실측 기준 한국-오레곤 간 약 **158ms**의 네트워크 지연(Latency)이 발생함.
* 하지만 현재 단계는 **초기 MVP 검증 단계**로 초저지연 응답보다 **인프라 런웨이(비용 절감) 확보가 압도적으로 중요**하다고 판단하여 미국 서부 리전을 최종 채택함.

---

## 3. 네트워크 아키텍처 (VPC & Subnet)

### 3.1. Custom VPC (1개)
* Default VPC와 Custom VPC 간 인프라 비용 차이는 없음 ($0).
* 초기 몇 가지 설정만 추가하면 서비스 격리 및 IP 대역 통제가 가능하므로 **Custom VPC를 구축하여 사용**.
* **Public IPv4 주소 비용**: 시간당 $0.005 (인스턴스당 월 약 $3.65 발생). [VPC 요금 안내](https://aws.amazon.com/ko/vpc/pricing/)

### 3.2. Public Subnet (단일 서브넷 운용)
* **Private Subnet 미사용 사유**:
  1. Private Subnet 구성 시 외부 패키지 다운로드(apt, docker pull 등)를 위해 **NAT Gateway가 필수**임.
  2. NAT Gateway 요금: 시간당 $0.059 + 데이터 처리 GB당 $0.059.
  3. **3개월 운영 시 NAT 요금만 최소 $129.21 (약 17만 원) 발생** $\to$ 예산 낭비. (43.07달러/월 $\times$ 3개월)
  4. 메인 DB를 외부 RDS로 분리하지 않고 서버와 동일한 EC2 내부 컨테이너로 격리 배포하므로 Private Subnet을 둘 필요가 없음.

---

## 4. 컴퓨팅 아키텍처 (EC2 vs ECS)

### 4.1. EC2 인스턴스 구성 (총 2대)

```text
[EC2 #1 : 백엔드 & AI 통합 서버]
 ├── Spring Boot (백엔드 메인)
 ├── FastAPI (AI 서버 / LangGraph)
 └── PostgreSQL 16 + pgvector (메인 DB & RAG 벡터 DB)

[EC2 #2 : 알고리즘 채점 전용 서버]
 ├── Judge0 Server
 ├── Judge0 Worker (Isolate 샌드박스 격리 실행)
 ├── Redis (채점 대기 큐)
 └── PostgreSQL (Judge0 내부 관리 DB)
```

### 4.2. ECS 대신 EC2 + Docker Compose를 채택한 사유
* [ECS 요금 안내](https://aws.amazon.com/ko/ecs/pricing/): EC2나 ECS의 기본 컴퓨팅 비용 차이는 없음.
* 하지만 ECS 사용 시 ECS Cluster, Task Definition, Service, ECS Agent 등 관리해야 할 추상화 리소스가 과도하게 증가함.
* 현재 아키텍처는 2대의 서버에 각각 몇 개의 컨테이너만 띄우는 구조이므로, `docker-compose.yml` 단일 파일로 배포/관리하는 것이 **학습 비용 및 유지보수 측면에서 훨씬 단순하고 직관적**임.
* 추후 인스턴스 분리 및 서비스 오토스케일링이 요구되는 시점에 ECS/EKS 도입 재검토 예정.

---

## 5. 데이터베이스 전략 (RDS vs EC2 Docker)

### 5.1. AWS RDS 배제 사유
* [RDS 요금 안내](https://aws.amazon.com/ko/rds/pricing/): 2025년 7월 15일 이후 신규 가입 계정 정책상 RDS는 시간당 과금 서비스로 전환됨.
* 가장 작은 `db.t4g.micro`를 쓰더라도 **월 $18 이상(USD 0.025 $\times$ 720h) + gp3 스토리지 요금($2.76+)**이 고정 지출됨.

### 5.2. 실제 데이터 용량 계산 검증 (MAU 300명 / 1개 언어 / 일 225문제 기준)

#### [문제 도메인] 30일간 누적 데이터 (총 6,750개 문제)
| 테이블 명 | 1문제당 행 수 | 30일 총 행 수 | 행(Row) 1개당 바이트 계산 | 30일 실제 용량 |
| :--- | :---: | :---: | :--- | :---: |
| `problems` | 1개 | 6,750 행 | 헤더(24) + PK(8) + 난이도(4) + 카테고리(15) + 본문(1500) + JSONB제약(300) 등 $\approx$ 1.9 KB | 12.8 MB |
| `problem_examples` | 3개 | 20,250 행 | 헤더(24) + PK/FK(16) + 입출력(25) + 설명(100) + 순서(2) $\approx$ 167 B | 3.4 MB |
| `test_cases` | 15개 | 101,250 행 | 헤더(24) + PK/FK(16) + 입력(50) + 출력(20) + 순서(4) $\approx$ 114 B | 11.5 MB |
| `keywords` | 5개 | 33,750 행 | 헤더(24) + PK/FK(16) + 키워드(20) $\approx$ 60 B | 2.0 MB |
| `running_limits` | 1개 | 6,750 행 | 헤더(24) + PK/FK(16) + 언어(10) + 시간/메모리(8) $\approx$ 58 B | 0.4 MB |
| `hints` | 2개 | 13,500 행 | 헤더(24) + PK/FK(16) + 주석/정답코드(400) $\approx$ 460 B | 6.2 MB |
| `daily_problems` | 하루 5개 | 150 행 | 헤더(24) + PK/FK(16) + 날짜(4) + 순서(2) $\approx$ 46 B | 0.01 MB |
| **[문제 그룹 합계]** | - | **182,400 행** | - | **`36.3 MB`** |

#### [사용자 도메인] 30일간 누적 데이터 (MAU 300명 활동)
| 테이블 명 | 30일 총 행 수 | 행(Row) 1개당 바이트 계산 | 30일 실제 용량 |
| :--- | :---: | :--- | :---: |
| `users` / `oauth` / `points` | 각 300 행 | 유저 기본정보, OAuth 연동, 랭킹 점수 | 0.1 MB |
| `daily_generated_counts` | 9,000 행 | 300명 $\times$ 30일 생성 카운트 (행당 46 B) | 0.4 MB |
| `problem_solution_submissions` | 18,000 행 | 자연어 풀이(600) + AI피드백(800) + 선정배경(300) $\approx$ 1.8 KB | 32.4 MB |
| `code_submissions` | 18,000 행 | 파이썬 소스코드(800) + 채점 메타정보 $\approx$ 900 B | 16.2 MB |
| `used_hints` / `saved` / `activities` | 약 30,000 행 | 힌트 단계, 북마크, 잔디 기록 (행당 약 50 B) | 1.4 MB |
| **[사용자 그룹 합계]** | **약 75,600 행** | - | **`50.5 MB`** |

> **용량 결론**: 인덱스와 시스템 오버헤드를 포함해도 **한 달 총 누적 용량은 약 160MB ~ 200MB**에 불과함.  
> EC2에 기본 제공되는 **30GB 무료 EBS 볼륨의 1% 미만**이므로, 별도의 고비용 RDS 없이 **EC2 내부 볼륨 마운트 Docker 컨테이너**로 충분히 소화 가능함.

### 5.3. 왜 호스트 직접 설치가 아닌 도커 볼륨 마운트인가?
* **도커 오버헤드 무시 가능**: 이미 백엔드/AI 서버 구동을 위해 Docker 데몬이 돌고 있으므로, DB 컨테이너 추가에 따른 오버헤드는 3~5MB 수준으로 극히 미미함.
* **데이터 영구성 보장**: `-v /home/ubuntu/pgdata:/var/lib/postgresql/data` 바인드 마운트로 컨테이너 라이프사이클과 데이터 저장소가 완벽히 분리됨.

---

## 6. 보안 그룹 (Security Group) 포트 설계

최소 권한 원칙(Principle of Least Privilege)에 따라 필요한 포트만 개방합니다.

### 6.1. 채점 서버 EC2 (Judge Server)
| 포트 | 프로토콜 | 소스 (허용 대상) | 설명 |
| :---: | :---: | :---: | :--- |
| **22** | TCP | 관리자 특정 IP | 인프라 관리자 SSH 접속 |
| **2358** | TCP | **백엔드 EC2 사설 IP** | 백엔드 서버의 채점 REST API 호출 전용 (외부 접근 차단) |

### 6.2. 백엔드 + AI + DB EC2
| 포트 | 프로토콜 | 소스 (허용 대상) | 설명 |
| :---: | :---: | :---: | :--- |
| **22** | TCP | 관리자 특정 IP | 인프라 관리자 SSH 접속 |
| **8080** | TCP | CloudFront IP 대역 | CloudFront 프록시 요청 수신 (메인 웹 트래픽) |
| *(8081)* | TCP | CloudFront IP 대역 | *(선택)* Blue-Green 무중단 배포 도입 시 예비 포트 |

> **내부 통신 보안**:
> * **FastAPI (포트 8000)**: 외부에 노출하지 않고 Spring과 `localhost` 내부 통신.
> * **PostgreSQL (포트 5432)**: 외부에 노출하지 않고 내부 사설망/루프백으로만 통신.

---

## 7. 프론트엔드 및 CDN 배포 (S3 & CloudFront)

### 7.1. 구성 방식
* **S3**: React 정적 빌드 파일(HTML, JS, CSS, Asset) 호스팅.
* **ALB 미사용**: ALB 유지 비용(월 약 $20+) 절감을 위해 CloudFront에서 직접 EC2 8080 포트로 백엔드 API 요청을 오리진 라우팅.
* **CloudFront**: HTTPS 인증서(ACM) 종단, 정적 파일 캐싱, 백엔드 API 프록시.

### 7.2. CloudFront 무료 요금제 트래픽 산정
* [CloudFront 요금 안내](https://aws.amazon.com/ko/cloudfront/pricing/): 매월 **100만 회 요청 + 100GB 데이터 전송** 무료.
* **예상 요청량 산출 (RPS 0.1 기준)**:
  $$\text{월 요청 수} = 0.1 \times 60\text{초} \times 60\text{분} \times 24\text{시간} \times 30\text{일} = \mathbf{259,200\text{ 회}}$$
  $\implies$ **무료 제공량의 약 26%만 사용 (충분한 여유)**
* **예상 전송량 산출**:
  * 텍스트 및 JSON 위주 통신 (무거운 영상/이미지 없음).
  * 넉넉하게 요청당 평균 100KB로 계산 시:
    $$259,200\text{ 회} \times 100\text{ KB} \approx \mathbf{25.9\text{ GB / 월}}$$
  $\implies$ **무료 제공량(100GB)의 약 26%만 사용 (비용 $0 달성)**

---

## 8. IAM 권한 거버넌스 및 감사

### 8.1. Root 계정 공유 금지
* Root 계정 다인 공유 시 작업자 추적 불가, MFA 인증 병목, 프로젝트 종료 후 사적 오용 위험 방지.

### 8.2. IAM 계정 운영 정책
* **인프라 담당자 (2인)**:
  * `AdministratorAccess` 부여 (배포/설정 병목 제거).
  * 결제 관련은 admin 계정에서 접근 불가능 [Billing(결제 관리) 권한](https://docs.aws.amazon.com/ko_kr/awsaccountbilling/latest/aboutv2/control-access-billing.html)은 원천 제외.
* **일반 개발 팀원**:
  * 서버 상태 모니터링을 위한 **CloudWatch 조회 전용 권한** 부여 (필요 시 점진적 권한 확장).
* **감사 로그 추적**:
  * **AWS CloudTrail**을 활성화하여 모든 IAM 사용자의 리소스 생성/삭제/수정 내역을 영구 로깅.

---

## 9. 환경 변수 관리 및 컨테이너 레지스트리

### 9.1. 시크릿(환경 변수) 관리 전략
* 대상 EC2가 2대에 불과하여 AWS Secrets Manager(키당 월 $0.40 + API 호출료) 등 서드파티 도입 비용이 불필요함.
* **EC2 호스트 내부의 `.env` 파일로 관리**:
  * 파일 권한을 `chmod 600 .env`로 잠가 권한 없는 리눅스 계정의 접근 차단.
  * Git 레포지토리(`.gitignore`)에 등록.

### 9.2. 컨테이너 이미지 레지스트리
* **Docker Hub (Public)** 사용:
  * AWS ECR 사용 시 발생하는 스토리지 및 전송 비용 차단.
  * 자체 프라이빗 레지스트리 구축에 소요되는 인프라 공수 제거.
  * 애플리케이션 GitHub 레포지토리가 이미 퍼블릭으로 운영되므로, 도커 이미지 공개에 따른 보안 위협이 없다고 판단함.