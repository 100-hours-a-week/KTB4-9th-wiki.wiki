# ECS 서비스 Scaling 전략

## 스케일링 전략의 목적

1. 평시 고정 비용 최소화
2. 서비스별 부하 특성에 맞는 독립 확장
3. 장애와 배포 중에도 최소 2개의 API Task 유지
4. 예측 가능한 트래픽은 사전 확장하고, 예측하지 못한 트래픽 증가는 지표 기반으로 대응

---

## 1. 스케일링 대상

| 서비스 | 실행 환경 | 외부 노출 | 역할 |
| --- | --- | --- | --- |
| Spring Boot | ECS on Fargate | ALB를 통해 유일하게 외부 공개 | 인증, 문제, 학습, 배틀, AI·채점 요청 조정 |
| FastAPI | ECS on Fargate | 비공개 | Spring Boot가 호출하는 내부 AI API |
| Judge API | ECS on Fargate | 비공개 | 일반 코드 제출 접수, PostgreSQL 저장, Redis enqueue와 상태 조회 |
| Judge Worker | ECS on EC2 ASG | 비공개 | 사용자 코드를 sandbox에서 컴파일·실행하고 결과 저장 |

## 2. 일반 API 트래픽

| 구간 | 평균 | 순간 Peak |
| --- | --- | --- |
| 일반 기간 | 약 31 RPS | 약 58 RPS |
| 채용 시즌 기준 | 약 85 RPS | 약 160 RPS |
| 채용 시즌 최대 | 약 106 RPS | 약 198 RPS |

## 3. Spring Boot Scaling

### 3.1 초기 구성

```
Task size : 1 vCPU / 2 GiB
Minimum   : 2
Maximum   : 5
초기 목표 : 40 RPS/Task
```

`40 RPS/Task`는 부하 테스트로 확인된 최대 처리량이 아니라 초기 용량 계산과 Auto Scaling에 사용할 임시 목표값이다. 실제 v1 이후 부하 테스트에서 40 RPS 상태의 CPU, p95, 오류율과 DB connection이 안정적인지 확인한 뒤 확장하거나 축소하도록 한다

```
필요 Task 수 = 현재 RPS / 40 (최솟값 2)
```

| RPS | 목표 Task 수 | Task당 RPS |
| --- | --- | --- |
| 31 | 2 | 15.5 |
| 58 | 2 | 29.0 |
| 85 | 3 | 28.3 |
| 106 | 3 | 35.3 |
| 160 | 4 | 40.0 |
| 198 | 5 | 39.6 |

### 3.2 스케일링 트리거
https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html

```
주 정책
  Metric             : ALBRequestCountPerTarget(ALB 대상 한 개당 분당 요청 수)
  Target             : 2,400 requests/min/target (대상 한 개당 분당 2,400건)
  Scale-out cooldown - 확장 : 30~60초
  Scale-in cooldown - 축소 : 300초

보조 정책
  Metric             : ECSServiceAverageCPUUtilization (ECS 서비스 평균 CPU 사용률)
  Target             : 60%
```

`2,400 requests/min = 40 RPS × 60초`다. `max=5`는 임계값 이상의 트래픽 발생 시 바로 5개로 고정한다는 뜻이 아니라 Auto Scaling이 선택할 수 있는 상한이다. Target Tracking은 현재 지표와 목표의 비율에 따라 필요한 태스크 수를 계산하므로, 완만한 증가에서는 `2→3→4→5`, 급격한 증가에서는 `2→5`도 가능하다.

기준은 서비스 전체의 Target의 요청 수와 평균 CPU를 기준으로 스케일링을 진행한다

## 4. FastAPI AI Scaling

### 4.1 요청량 가정

사용자 플로우에서 문제당 전체 Spring 요청은 약 20~40회, 실제 FastAPI AI 작업은 약 2~4회다.

```
최소 비율 = 2 / 40 = 5%
중앙 비율 = 3 / 30 = 10%
최대 비율 = 4 / 20 = 20%
```

초기 용량 계획에는 Spring Boot RPS의 10%를 사용한다.

| 구간 | Spring 평균 | Spring Peak | FastAPI 평균 | FastAPI Peak |
| --- | --- | --- | --- | --- |
| 일반 기간 | 31 | 58 | 약 3 | 약 6 |
| 채용 시즌 기준 | 85 | 160 | 약 9 | 약 16 |
| 채용 시즌 최대 | 106 | 198 | 약 11 | 약 20 |

### 4.2 동시 요청 계산

FastAPI를 통한 AI API 응답시간을 평균 5~10초, 기준 8초로 가정한다.

```
ActiveAIRequests ≈ FastAPI RPS × 평균 응답시간
```

| 구간 | FastAPI Peak | 평균 8초 기준 동시 요청 |
| --- | --- | --- |
| 일반 기간 | 약 6 RPS | 약 48개 |
| 채용 시즌 최대 | 약 20 RPS | 약 160개 |

### 4.3 초기 구성과 트리거

```
Minimum : 2 Tasks
Maximum : 초기 4 Tasks
주 지표 : ActiveAIRequestsPerTask (Task 한 개당 현재 처리 중인 AI 요청 수)
보조 지표: CPU 60%, memory, 외부 API latency
```

최대 동시 요청 160개를 4개 Task가 처리하려면 Task당 40개의 활성 요청을 안정적으로 유지해야 한다.

- 추후 부하테스트를 통해 스펙 수정

---

## 5. Judge API Scaling

```
실행 환경 : ECS on Fargate
Minimum   : 2 Tasks
Maximum   : 초기 4 Tasks
주 지표   : JudgeRequestCountPerTask (task 하나당 채점 API 요청 수)
보조 지표 : CPU 60%
Scale-out : 30~60초
Scale-in  : 300초
```

Judge API는 외부 ALB 뒤에 없으므로 애플리케이션에서 CloudWatch EMF 또는 OpenTelemetry로 요청 수를 발행한다.

```
JudgeRequestCountPerTask
  = Sum(JudgeHttpRequests) / RunningTaskCount
```

Target은 제출 생성, PostgreSQL 쓰기, Redis enqueue와 상태 조회를 실제 비율로 부하 테스트에서 결정한다. PostgreSQL 커넥션 풀 또는 Redis의 지연률이 이미 높을 때 Judge API만 늘리면 병목이 심해질 수 있으므로 두 지표는 직접 확장 트리거가 아니라 경보와 과부하 제어에 사용하도록 함

---

## 6. Judge Worker Scaling

### 6.1 부하 테스트 결과

테스트 구성은 Worker `2 vCPU / 4 GiB`, `COUNT=2`이며 제출 하나가 테스트 입력 20개를 한 프로세스에서 실행한다.

| 입력 부하 | 결과 | E2E | Worker 자원 |
| --- | --- | --- | --- |
| 1 RPS | 31/31 성공 | 평균 2.17초, p95 2.46초, 최대 2.60초 | CPU 199.5%, memory 364 MiB |
| 2 RPS | 회차별 70~74/121 생성 성공 | 성공률 58~61% | Worker·DB connection 병목 가능 |

2 RPS 테스트에서 성공한 처리량은 약 1.2 submissions/s다. 운영 안전 목표는 측정값의 80%인 `0.96 submissions/s/Worker`로 설정한다.

이번 테스트는 4 vCPU EC2에서 API, Worker, PostgreSQL과 Redis가 자원을 공유했으므로 Worker 단독 성능과 DB connection 병목이 섞여 있다. 운영 구조로 분리한 뒤 같은 테스트를 다시 실행해야 한다.

### 6.2 평시 On-Demand 구성

```
Worker Service : min=2 / max=10

On-Demand EC2
  수량          : 2대
  Instance type : c7i.large 또는 동급
  사양          : 2 vCPU / 4 GiB
  Worker        : EC2당 Worker Task 1개
  Sandbox COUNT : Worker당 2개
```

Worker가 테스트에서 2 vCPU를 거의 전부 사용했으므로 On-Demand EC2 한 대에 Worker를 1대만 배치

평시 안전 처리량은 다음과 같다.

```
2 Workers × 0.96 submissions/s
= 약 1.9 submissions/s
```

### 6.3 Spot 확장

3번째 Worker부터 Spot EC2를 사용한다.

```
Spot 후보
  c7i.large
  c7a.large
  c6i.large
  c6a.large

공통 스펙
  2 vCPU / 4 GiB
```

On-Demand와 Spot은 별도 ASG와 Capacity Provider로 구성한다.

```
cp-judge-ondemand : base=2, weight=0
cp-judge-spot     : base=0, weight=1
```

| 전체 Worker | On-Demand | Spot | 안전 처리량 추정 |
| --- | --- | --- | --- |
| 2 | 2 | 0 | 약 1.9 RPS |
| 3 | 2 | 1 | 약 2.9 RPS |
| 5 | 2 | 3 | 약 4.8 RPS |
| 8 | 2 | 6 | 약 7.7 RPS |
| 10 | 2 | 8 | 약 9.6 RPS |

Spot을 확보하지 못해도 ECS가 초과 Task를 자동으로 On-Demand에 배치하지 않도록 함

```
cp-judge-ondemand : base=2, weight=1
cp-judge-spot     : base=0, weight=4
```

### 6.4 Worker Scaling 트리거

모든 Worker는 동일한 Redis Streams Consumer Group에서 작업을 소비한다. 새 Worker가 추가되면 미처리 작업을 자동으로 가져가므로 별도 로드밸런서나 라우팅 변경이 필요 없음

```
BacklogPerWorker (Worker 한 개가 처리해야 하는 평균 대기 작업 수)
  = JudgeReadyJobs / max(JudgeActiveWorkers, 1)
```

사용자 채점 결과 응답 시간 기준 20초에서 테스트 결과 queue 대기 예산은 약 17.5초다.

```
이론상 backlog 한계
  = 17.5초 × 0.96 submissions/s
  ≈ 16.8 jobs/Worker

초기 Target
  = 8 jobs/Worker
```

| 가장 오래 기다린 작업 | Step Scaling |
| --- | --- |
| 0~5초 | Backlog Target Tracking에 맡김 |
| 5~10초 | Worker +2 |
| 10~15초 | Worker +50%, 최소 +3 |
| 15초 초과 | max=10까지 빠른 확장 및 경보 |

```
Scale-out cooldown : 30초
Scale-in cooldown  : 600초
```

Worker Task 수가 증가했는데 실행할 EC2가 부족하면 Task가 `PENDING/PROVISIONING` 상태가 되고, Spot Capacity Provider의 managed scaling이 Spot ASG를 확장한다.

### 6.5 Scale-in 조건

아래와 같은 조건을 모두 만족할 때만 Spot Worker를 축소

- `JudgeReadyJobs = 0`
- `JudgePendingJobs = 0`
- 실행 중 sandbox 없음
- 10분 동안 신규 제출률이 기준 이하
- On-Demand Worker 2개 유지

---

## 7. 데일리 배틀과 채점 서버 분리

데일리 배틀 답안은 코드를 컴파일·실행하지 않고 Spring Boot가 MySQL 또는 배틀 Redis에 저장된 정답과 비교한다.

```
데일리 배틀 300~350 RPS
  → Spring Boot·MySQL·배틀 Redis만 영향
  → Judge API 변경 없음
  → Judge Worker 변경 없음
  → Judge PostgreSQL 변경 없음
```

따라서 11:30 배틀 Scheduled Scaling은 Spring Boot에만 적용한다.

```
11:30 KST : Spring min=8, max=10
13:00 KST : 평시 또는 채용 시즌 기준의 인프라로 복귀
```

## 8. 최종 정책 요약

| 서비스 | 평시 | 일반 최대 | 배틀 예약 확장 | 주 트리거 |
| --- | --- | --- | --- | --- |
| Spring Boot | 2 Fargate Tasks | 5 | min 8 / max 10 | ALB 요청/Target 2,400분 + CPU 60% |
| FastAPI | 2 Fargate Tasks | 초기 4 | AI 사용 시에만 | ActiveAIRequestsPerTask |
| Judge API | 2 Fargate Tasks | 초기 4 | 없음 | RequestCountPerTask + CPU 60% |
| Judge Worker | On-Demand EC2 2대 | 전체 max 10 | 배틀에는 없음 | BacklogPerWorker + OldestJobAge |
