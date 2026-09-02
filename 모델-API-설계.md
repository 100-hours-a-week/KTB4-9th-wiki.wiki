## 링크
[Google sheet](https://docs.google.com/spreadsheets/d/10mKy6Q6Cn4fMzw23rG-GJiqkw4P3lnJofJFvD2adid4/edit?gid=1910450454#gid=1910450454)


[Notion](https://important-fisher-28d.notion.site/1-API-3cd06f0542338092881fdd8d883e3b3f?source=copy_link)

## 주요 기능 
1. 일반 문제 생성
2. 데일리 문제 생성
3. 배틀 문제 생성
4. 자연어 문제 풀이 채점


## 시퀀스 다이어그램
1. 일반 문제 생성
```mermaid
sequenceDiagram
    autonumber
    actor U as 유저
    participant FE as React
    participant BE as SpringBoot
    participant DB as DB
    participant AI as FastAPI
    participant LLM as Anthropic API
 
    U->>FE: 난이도/카테고리 선택 후 문제 요청
    FE->>BE: 문제 요청 (난이도, 카테고리)
    BE->>DB: 풀지 않은 문제 조회 (난이도, 카테고리)
 
    alt 조건에 맞는 미출제 문제가 있음
        DB-->>BE: 문제 1건
        BE-->>FE: 문제 응답
        FE-->>U: 문제 표시
    else 재고 없음
        BE->>AI: POST /api/llm/problem (난이도, 카테고리)
        AI->>LLM: 문제 생성 프롬프트
        LLM-->>AI: 생성 결과
        AI->>AI: 검증 파이프라인 (레퍼런스 솔루션/제약조건 등)
        alt 생성 성공
            AI-->>BE: 200 문제 payload
            BE-->>FE: 문제 응답
            FE-->>U: 문제 표시
            Note over BE,DB: 응답 이후 저장
            BE->>DB: 생성된 문제 저장
        else 생성 실패 / 타임아웃
            AI-->>BE: 500 INTERNAL_SERVER_ERROR
            BE-->>FE: 에러 응답
            FE-->>U: 에러 안내 + 재시도 유도
        end
    end
```


2. 자연어 문제 풀이 채점
```mermaid
sequenceDiagram
    autonumber
    actor U as 유저
    participant FE as React
    participant BE as SpringBoot
    participant DB as DB
    participant AI as FastAPI
    participant LLM as Anthropic API
 
    U->>FE: 자연어로 접근 방식 작성 후 제출
    FE->>BE: 풀이 제출 (문제 식별자, 풀이 텍스트)
    BE->>DB: 문제 원문 조회
    DB-->>BE: 문제 원문
    BE->>AI: POST /api/llm/evaluation (문제 원문 전체 + 유저 풀이)
    AI->>LLM: 채점 프롬프트
    LLM-->>AI: 점수 + 피드백
 
    alt 채점 성공
        AI-->>BE: 200 (score, feedback)
        BE-->>FE: 채점 결과 응답
        FE-->>U: 점수 + AI 피드백 표시
        Note over BE,DB: 응답 이후 저장
        BE->>DB: 채점 결과 저장
    else 채점 실패 / 타임아웃
        AI-->>BE: 500 INTERNAL_SERVER_ERROR
        BE-->>FE: 에러 응답
        FE-->>U: 에러 안내 + 재시도 유도
    end
```


3. 데일리 문제 생성
```mermaid
sequenceDiagram
    autonumber
    participant SCH as FastAPI Scheduler
    participant AI as FastAPI
    participant LLM as Anthropic API
    participant BE as SpringBoot
    participant DB as DB
    actor U as 유저
    participant FE as React

    rect rgb(240, 244, 250)
        Note over SCH,DB: 정기 배치 - FastAPI가 생성하여 Spring에 저장 요청
        SCH->>AI: 데일리 문제 생성 트리거 (하루 1회)
        loop 5건
            AI->>LLM: 문제 생성 프롬프트 (Lv1~Lv2)
            LLM-->>AI: 생성 결과
            AI->>AI: 검증 파이프라인
        end
        AI->>BE: POST /api/problem/daily (데일리 문제 5건 배열)
        BE->>DB: 당일 데일리 문제로 저장 (전 유저 공통)
        DB-->>BE: 저장 완료
        BE-->>AI: 200
    end

    rect rgb(245, 245, 245)
        Note over U,LLM: 유저 조회 시점
        U->>FE: 데일리 탭 진입
        FE->>BE: 오늘의 데일리 문제 요청
        BE->>DB: 당일 데일리 문제 조회

        alt 조회 성공
            DB-->>BE: 문제 5건
            BE-->>FE: 문제 목록 응답
            FE-->>U: 데일리 문제 표시
        else 조회 실패 (배치 미실행/부족)
            BE->>AI: POST /api/llm/problem/daily (부족 수량)
            AI->>LLM: 문제 생성 프롬프트 (Lv1~Lv2)
            LLM-->>AI: 생성 결과
            AI->>AI: 검증 파이프라인
            alt 생성 성공
                AI-->>BE: 200 데일리 문제
                BE-->>FE: 문제 목록 응답
                FE-->>U: 데일리 문제 표시
                Note over BE,DB: 응답 이후 저장
                BE->>DB: 데일리 문제 저장
            else 생성 실패 / 타임아웃
                AI-->>BE: 500 INTERNAL_SERVER_ERROR
                BE-->>FE: 에러 응답
                FE-->>U: 에러 안내 + 재시도 유도
            end
        end
    end
```

4. 배틀 문제 생성
```mermaid
sequenceDiagram
    autonumber
    participant SCH as FastAPI Scheduler
    participant AI as FastAPI
    participant LLM as Anthropic API
    participant BE as SpringBoot
    participant DB as DB
    actor U as 유저
    participant FE as React

    rect rgb(240, 244, 250)
        Note over SCH,DB: 정기 배치 - 배틀 시작 이전 하루 1건 사전 생성
        SCH->>AI: 배틀 문제 생성 트리거
        AI->>LLM: 문제 생성 프롬프트 (눈으로 풀 수 있는 난이도)
        LLM-->>AI: 문제 + 테스트케이스 3건 (input/output)
        AI->>AI: 검증 파이프라인
        AI->>BE: POST /api/problem/battle (배틀 문제 1건 + 정답 output)
        BE->>DB: 배틀 문제 저장 (정답 포함)
        DB-->>BE: 저장 완료
        BE-->>AI: 200
    end

    rect rgb(245, 245, 245)
        Note over U,LLM: 12:00 ~ 12:10 배틀 진행
        U->>FE: 배틀 참가
        FE->>BE: 오늘의 배틀 문제 요청
        BE->>DB: 배틀 문제 조회

        alt 조회 성공
            DB-->>BE: 문제 + 정답
        else 조회 실패 (배치 미실행)
            BE->>AI: POST /api/llm/problem/battle
            AI->>LLM: 문제 생성 프롬프트
            LLM-->>AI: 문제 + 테스트케이스 3건
            AI->>AI: 검증 파이프라인
            AI-->>BE: 200 문제 + 정답 output
            Note over BE,DB: 응답 이후 저장
            BE->>DB: 배틀 문제 저장
        end

        BE-->>FE: 문제 + 테스트케이스 input 응답 (정답 제외)
        FE-->>U: 문제 표시
        U->>FE: 테스트케이스 3건 output 입력 후 제출
        FE->>BE: 제출 답안
        BE->>BE: 저장된 정답과 대조 채점
        BE->>DB: 제출 결과 저장
        BE-->>FE: 채점 결과 응답
        FE-->>U: 결과 표시
    end
```

5. 문제 재고 보충 배치
```mermaid
sequenceDiagram
    autonumber
    participant SCH as FastAPI Scheduler
    participant AI as FastAPI
    participant BE as SpringBoot
    participant DB as DB
    participant LLM as Anthropic API
 
    Note over SCH: 정해진 시각마다 실행
    SCH->>AI: 재고 점검 트리거
    AI->>BE: GET /api/problem/new
    BE->>DB: 난이도/카테고리별 미출제 문제 개수 집계
    DB-->>BE: 조합별 개수
    BE-->>AI: 200 조합별 미출제 문제 개수
    AI->>AI: 설정된 목표 재고량과 비교하여 부족 조합 산출
 
    alt 부족한 조합 있음
        loop 부족 조합별 필요 수량만큼
            AI->>LLM: 문제 생성 프롬프트 (난이도, 카테고리)
            LLM-->>AI: 생성 결과
            AI->>AI: 검증 파이프라인
            AI->>AI: 로컬 버퍼에 적재
        end
        AI->>BE: POST /api/problem (생성 문제 N건 배열)
        BE->>DB: 문제 일괄 저장
        DB-->>BE: 저장 완료
        BE-->>AI: 200
    else 재고 충분
        AI->>AI: 생성 없이 종료
    end
```