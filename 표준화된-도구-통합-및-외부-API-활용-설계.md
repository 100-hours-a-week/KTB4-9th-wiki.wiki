## 목차
> - [결론 요약](#1-결론-요약)
> - [외부 상호작용 지점](#2-외부-상호작용-지점)
> - [AI 서비스 아키텍처](#3-AI-서비스-아키텍처)
> - [MCP 미도입 근거](#4-MCP-미도입-근거)
> - [예산과 비용 설계](#5-예산과-비용-설계)
> - [노드별 모델 선정](#6-노드별-모델-선정)
> - [자체 모델 구축 vs API](#7-자체-모델-구축-vs-API)


## 1. 결론 요약

항목 | 결정
-- | --
통합 프로토콜 | MCP 미도입. 외부 연동은 REST API로 통일
MVP LLM | Google Gemini API (배치·실시간 모두)
호출 티어 | 실시간은 Standard 고정. 배치는 예산 실측 후 Standard / Flex 결정
파이프라인 | 배치와 온디맨드가 동일한 LangGraph 그래프를 공유. 진입점만 다름
온디맨드 경로 | 8단계를 전부 실행. 타임아웃이 발생하지 않는다는 전제
배치 트리거 | cron이 배치 컨테이너를 직접 실행
재고 확인 | 배치 러너가 LangGraph 진입 전에 Spring 재고를 조회하고 부족분을 산출
벡터 저장소 | ChromaDB를 별도 컨테이너(서버 모드)로 운영
모델 선정 | 노드별로 분리 배정. 검증·코드 생성에 상위 모델
예산 | 프로젝트 전 기간 총 ₩360,000. API 호출과 GPU 서빙을 모두 포함
MVP 이후 | 배치 지점만 Qwen3-14B 자체 서빙으로 이관, 실시간은 API 유지

## 2. 외부 상호작용 지점

### 2-1. 외부 호출 대상

대상 | 프로토콜 | 소유 | 호출 목적
-- | -- | -- | --
Google Gemini API | HTTPS / REST | 외부 (Google) | 문제 생성, 코드 생성, 의미 검증, 자연어 채점
Gemini Embedding API | HTTPS / REST | 외부 (Google) | 색인·검색용 임베딩 생성
judge0 | HTTP / REST | 자체 호스팅 (별도 서버) | 제출 코드 실행, 히든 테스트케이스 채점, 검증용 코드 실행
ChromaDB | HTTP / REST | 자체 호스팅 (별도 컨테이너) | few-shot 검색, 중복 검사, 색인
Spring 저장 API | HTTP / REST | 사내 백엔드 | 확정 문제 저장, 재고 조회

### 2-2. 파이프라인 노드별 외부 호출

노드 | LLM | 임베딩 | ChromaDB | judge0 | 실패 비용
-- | -- | -- | -- | -- | --
① 문제 생성 | 1회 | — | 조회 (few-shot) | — | 중
② 정적 검증 | — | — | — | — | 낮음
③ 중복 검사 | — | 1회 | 조회 (유사도) | — | 중
④ 검증용 코드 생성 | 1회 | — | — | — | 높음
⑤ 의미 검증 | N회 | — | — | 실행 | 높음
⑥ 테스트케이스 생성 | 1회 | — | — | — | 중
⑦ 정답 코드 생성 | 1회 | — | — | 실행 | 중
⑧ 자연어 답안 생성 | 1회 | — | — | — | 낮음
확정 후 색인 | — | 2회 | 저장 | — | 낮음
확정 후 전송 | — | — | — | — | 중

### 2-3. 별도 경로 - 자연어 풀이 채점 (실시간)

항목 | 값
-- | --
호출 | LLM 1회
지연 요구 | 높음. 유저가 화면에서 기다리는 경로
입력 | 핵심 키워드 목록 + 유저 답안
티어 | Standard 고정. 할인 티어 적용 대상 아님


## 3. AI 서비스 아키텍처

### 3-1. 구성
```mermaid
flowchart TB
    IN1["Spring 요청<br/>온디맨드 생성 · 자연어 채점"]
    IN2["cron 트리거<br/>재고 보충 · 데일리 · 배틀"]

    subgraph AI["AI 서비스"]
        subgraph ENTRY["진입점"]
            API["FastAPI 라우터"]
            RUNNER["배치 러너"]
        end

        STOCK["재고 확인<br/>배치 전용 선행 단계"]
        PIPE["LangGraph 파이프라인"]
        GRADE["자연어 채점 모듈"]
        CLIENTS["외부 호출 계층<br/>LLM · Embedding · Vector · Judge0 · Spring"]
        SQLite[("SQLite<br/>generation_buffer<br/>discard_log · checkpoint")]
    end

    
    Chroma["ChromaDB 컨테이너<br/>problems_full · problems_core"]
    Gemini["Google Gemini API"]
    Judge0["judge0"]
    Spring["Spring 저장 API"]

    IN1 --> API
    IN2 --> RUNNER
    RUNNER --> STOCK
    STOCK --> PIPE
    API --> PIPE
    API --> GRADE
    PIPE --> CLIENTS
    GRADE --> CLIENTS
    STOCK --> CLIENTS
    PIPE --> SQLite

    CLIENTS --> Gemini
    CLIENTS --> Chroma
    CLIENTS --> Judge0
    CLIENTS --> Spring

    classDef entry fill:#E3F2FD,stroke:#1565C0,color:#0D2B4E
    classDef core fill:#F3E5F5,stroke:#7B1FA2,color:#3D0A4B
    classDef store fill:#EFEFEF,stroke:#757575,color:#212121
    classDef ext fill:#E8F5E9,stroke:#2E7D32,color:#14401A

    class API,RUNNER,IN1,IN2 entry
    class PIPE,GRADE,CLIENTS,STOCK core
    class SQLite,Chroma store
    class Gemini,Judge0,Spring ext

    style AI fill:#FAFAFA,stroke:#BDBDBD,color:#424242
    style ENTRY fill:#FFFFFF,stroke:#90A4AE,color:#37474F
```

### 3-2. 파이프라인 공유 구조

진입점 | 트리거 | 선행 단계 | 용도
-- | -- | -- | --
FastAPI 라우터 | Spring의 HTTP 요청 | 없음 | 온디맨드 생성, 자연어 채점
배치 러너 | 시각 스케줄 | 재고 확인 | 재고 보충, 데일리·배틀 문제

**프로세스를 분리하는 이유**

이유 | 설명
-- | --
실패 격리 | 배치가 죽어도 실시간 서빙에 영향이 없다
자원 경쟁 방지 | 배치가 대량 호출을 돌릴 때 실시간 요청이 밀리지 않는다
중복 실행 방지 | FastAPI 워커가 여러 개일 때 스케줄러를 워커 안에 두면 같은 배치가 워커 수만큼 돈다

### 3-4. 문제 생성 파이프라인
```mermaid
flowchart TD
    START(["진입<br/>난이도 · 카테고리"]) --> N1

    N1["① 문제 생성<br/>LLM · Chroma 조회"]
    N2["② 정적 검증<br/>규칙 기반"]
    N3{"③ 중복 검사<br/>임베딩 · Chroma 조회"}
    N4["④ 검증용 코드 생성<br/>LLM"]
    N5{"⑤ 의미 검증<br/>judge0 실행 · LLM"}
    FORK[" "]
    N6["⑥ 테스트케이스 생성<br/>LLM"]
    N7["⑦ 정답 코드 생성<br/>LLM · judge0 실행"]
    N8["⑧ 자연어 답안 생성<br/>LLM"]
    JOIN[" "]
    IDX["확정 후 색인<br/>임베딩 · Chroma 저장"]
    BUF[("SQLite<br/>generation_buffer")]
    SP(["Spring 저장 API"])
    X["폐기"]
    LOG[("SQLite<br/>discard_log")]

    N1 --> N2
    N2 -->|통과| N3
    N3 -->|신규| N4
    N4 --> N5
    N5 -->|통과| FORK
    FORK --> N6
    FORK --> N7
    FORK --> N8
    N6 --> JOIN
    N7 --> JOIN
    N8 --> JOIN
    JOIN --> IDX
    IDX --> BUF
    BUF --> SP

    N2 -->|실패| X
    N3 -->|중복| X
    N5 -->|3회 실패| X
    X --> LOG

    classDef llm fill:#E3F2FD,stroke:#1565C0,color:#0D2B4E
    classDef gate fill:#F3E5F5,stroke:#7B1FA2,color:#3D0A4B
    classDef store fill:#EFEFEF,stroke:#757575,color:#212121
    classDef fail fill:#FDECEA,stroke:#C0392B,color:#5A1B14
    classDef plain fill:#FFFFFF,stroke:#9E9E9E,color:#212121
    classDef junction fill:#616161,stroke:#616161,color:#616161

    class N1,N4,N6,N7,N8,IDX llm
    class N3,N5 gate
    class N2,START,SP plain
    class BUF,LOG store
    class X fail
    class FORK,JOIN junction
```

## 4. MCP 미도입 근거

### 4-1. MCP가 해결하는 문제
MCP는 AI 애플리케이션과 외부 시스템을 연결하는 오픈 표준 프로토콜 

Tools(호출해 행동을 수행하는 함수), Resources(읽을 수 있는 데이터), Prompts(재사용 템플릿) 세 유형을 정의

핵심 가치는 도구 디스커버리의 표준화

모델이 런타임에 사용 가능한 도구 목록을 조회, 그중 무엇을 쓸지 스스로 고르는 상황에서 값어치가 생김

### 4-2. COSMOS에 적합하지 않은 이유

근거 | 설명
-- | --
호출 순서가 고정 | 파이프라인 8단계가 LangGraph 그래프로 확정되어 있다. 어떤 도구를 언제 부를지 컴파일 타임에 정해진다
도구가 적고 전부 자체 소유 | 외부 대상이 다섯이며 judge0·ChromaDB·Spring은 팀이 스펙을 통제한다
홉 추가가 직접 손해 | MCP 서버를 두면 모든 호출에 중계 구간이 하나 늘어난다. 배치는 처리량이, 온디맨드는 지연이 목표라 양쪽 모두 역행한다
장애 지점 증가 | MCP 서버 자체가 단일 장애점이 된다
권한 모델이 이미 단순 | 호출 주체가 FastAPI와 배치 러너 둘뿐이다


## 5. 예산과 비용 설계

### 5-1. 예산 제약

항목 | 값
-- | --
총 예산 | ₩360,000
적용 범위 | Gemini API + Embedding + GPU 서빙 전부
기간 | 2026-09-14 ~ 2026-11-17 (64일, 약 2.1개월)
일 평균 상한 | 약 ₩5,600
환율 기준 | ₩1,400 / USD → 약 $257

### 5-2. 예산 배분 - 초안


항목 | 비율 | 배분액 | USD 환산
-- | -- | -- | --
배치 문제 생성 (LLM) | 50% | ₩180,000 | 약 $129
GPU 서빙 실험·벤치마크 | 20% | ₩72,000 | 약 $51
실시간 자연어 채점 (LLM) | 15% | ₩54,000 | 약 $39
임베딩 (색인·중복 검사) | 5% | ₩18,000 | 약 $13
예비 | 10% | ₩36,000 | 약 $26

### 5-3. 모델 단가표

모델 | 입력 | 출력 (thinking 포함) | 캐시 입력
-- | -- | -- | --
gemini-2.5-flash-lite | $0.10 | $0.40 | $0.01
gemini-3.1-flash-lite | $0.25 | $1.50 | $0.025
gemini-3.5-flash-lite | $0.30 | $2.50 | $0.03
gemini-3-flash-preview | $0.50 | $3.00 | $0.05
gemini-3.7-flash | $0.75 | $3.75 | $0.075
gemini-3.5-flash | $1.50 | $9.00 | $0.15
gemini-2.5-pro | $1.25 | $10.00 | $0.125
gemini-3.1-pro-preview | $2.00 | $12.00 | $0.20
gemini-embedding-2 | $0.20 (텍스트 입력) | — | —

### 5-4. 예산 역산

<pre><code>기간 내 생성 가능 건수 = 배치 배정 예산($129) ÷ 저장 1건당 비용
</code></pre>

저장 1건당 비용 | 기간 내 생성 가능 건수
-- | --
$0.01 | 약 12,900건
$0.02 | 약 6,450건
$0.03 | 약 4,300건
$0.05 | 약 2,580건
$0.08 | 약 1,610건

같은 문제를 여러 유저가 풀 수 있어 생성량이 유저 수에 비례하지 않고, 
카테고리 × 난이도 조합별 재고 풀 크기와 회전율만 맞추면 됨

항목 | 값
-- | --
카테고리 수 | 15
난이도 수 | 5 (LV1~LV5)
조합 수 | 75
하루 생성 가능 수 | 3
필요 초기 생성량 | 225

### 5-5. 티어 선택

티어 | 단가 | MVP 적용
-- | -- | --
Standard | 기준가 | 실시간 채점·온디맨드 생성에 고정 적용
Flex | 50% | 배치 경로에 한해 검토 대상
Batch API | 50% | 미적용
컨텍스트 캐싱 | 캐시 입력 90% 절감 | 프롬프트 고정 부분 측정 후 판단

## 6. 노드별 모델 선정

### 6-1. 모델 배정

노드 | 모델 | 근거
-- | -- | --
① 문제 생성 | gemini-3.5-flash-lite | 출력이 길어 단가 영향이 크다. 구조화 출력 준수율 A/B 확인 필요
④ 검증용 코드 생성 | gemini-3.7-flash | 통과율을 직접 좌우. 여기서 아끼면 재생성 비용으로 되돌아온다
⑤ 의미 검증 1차 | gemini-2.5-flash-lite | 명백한 모순을 싸게 걸러낸다
⑤ 의미 검증 2차 | gemini-3.7-flash | 1차가 애매 판정한 건만
⑥ 테스트케이스 생성 | gemini-3.5-flash-lite | 경계값 설계 능력이 필요하나 재시도 배수가 없다
⑦ 정답 코드 생성 | gemini-3.7-flash | 유저 채점의 기준
⑧ 자연어 답안 생성 | gemini-2.5-flash-lite | 키워드 목록 추출. 출력 짧고 실수 비용 낮음
임베딩 | gemini-embedding-2 | 단계 5에서 확정
자연어 채점 (실시간) | gemini-3.1-flash-lite | 짧은 판정. 유저가 기다리는 경로라 응답이 빨라야 한다


## 7. 자체 모델 구축 vs API

### 7-1. 선정 모델과 하드웨어 요구

항목 | 값
-- | --
모델 | Qwen3-14B
양자화 포맷 | [결정 필요]
가중치 메모리 | [포맷 확정 후]
KV 캐시 + 오버헤드 | 2~6GB (컨텍스트 길이 의존)
실사용 VRAM | [포맷 확정 후]

**양자화 포맷 후보**

포맷 | 용도 | 확인할 것
-- | -- | --
bitsandbytes nf4 | 파인튜닝 (Unsloth) | vLLM 서빙 시 처리량 저하 폭
AWQ INT4 | 서빙 표준 | 변환 소요 시간, 품질 손실
GPTQ INT4 | 서빙 표준 | 위와 동일

**T4 vs L4**

구분 | T4 | L4
-- | -- | --
아키텍처 | Turing (sm75, 2018) | Ada Lovelace (2023)
VRAM | 16GB | 24GB
bf16 | 미지원 | 지원
FlashAttention-2 | 미지원 | 지원
FP8 | 미지원 | 지원


- 문제 생성 시 few-shot 예시 3건이라 입력이 짧지 않음
- T4는 KV 캐시 압박

### 7-2. 플랫폼 별 단가


플랫폼 | GPU | 스펙 | $/hr | 비고
-- | -- | -- | -- | --
RunPod Pods | RTX A5000 24GB | 9 vCPU / 25GB | $0.27 | 24GB 최저가
GCP Spot | L4 (g2-standard-4) | 4 vCPU / 16GB | 약 $0.33 | 30초 통지 후 선점
RunPod Pods | L4 24GB | 12 vCPU / 50GB | $0.49 | RunPod은 T4 미제공
RunPod Pods | A40 48GB | 9 vCPU / 50GB | $0.49 | L4와 동가에 VRAM 2배
AWS EC2 | T4 (g4dn.xlarge) | 4 vCPU / 16GB | $0.526 | us-east-1
RunPod Serverless | L4 / A5000 / 3090 | — | $0.69 | scale-to-zero
GCP | L4 (g2-standard-4) | 4 vCPU / 16GB | 약 $0.71 | us-central1
AWS EC2 | L4 (g6.xlarge) | 4 vCPU / 16GB | $0.805 | us-east-1
Modal | T4 16GB | GPU만 | $0.59 | CPU·메모리 별도
Modal | L4 24GB | GPU만 | $0.80 | CPU·메모리 별도

**참고**

주의 | 내용
-- | --
RunPod T4 미제공 | 현재 Pods 목록에 없다. RunPod에서는 A5000(24GB, $0.27)이 더 싸면서 빠르다
Modal 표시가 | CPU 코어당 $0.047/hr, 메모리 GiB당 $0.008/hr 별도. 4코어 16GiB 기준 L4 실효 약 $1.12/hr
A40 48GB | L4 24GB와 동가($0.49). Qwen3-14B에는 과하나 모델 확대 시 선택지

### 7-3. GPU 예산 소진 속도

```
필요 GPU 시간 = (저장 건수 × 저장 1건당 출력 토큰) ÷ 처리량(tok/s) ÷ 3600
GPU 비용 = 필요 GPU 시간 × 시간당 단가
```


플랫폼 | $/hr | $51로 가용한 시간
-- | -- | --
RunPod A5000 | $0.27 | 약 189시간
RunPod L4 | $0.49 | 약 104시간
AWS g4dn.xlarge (T4) | $0.53 | 약 96시간
GCP g2-standard-4 (L4) | $0.71 | 약 72시간
AWS g6.xlarge (L4) | $0.81 | 약 63시간
Modal L4 (실효) | $1.12 | 약 46시간



