## 목차
> - [참고 링크](#링크)
> - [담당 범위](#담당-범위)
> - [주요 기능](#주요-기능)
> - [시퀀스 다이어그램](#시퀀스-다이어그램)
> - [공통 규약](#공통-규약)
> - [엔드포인트 목록](#엔드포인트-목록)
> - [일반 문제 생성](#1-일반-문제-생성)
> - [자연어 문제 풀이 채점](#2-자연어-문제-풀이-채점)
> - [데일리 문제 생성](#3-데일리-문제-생성)
> - [배틀 문제 생성](#4-배틀-문제-생성)


## 링크

- [Google sheet](https://docs.google.com/spreadsheets/d/10mKy6Q6Cn4fMzw23rG-GJiqkw4P3lnJofJFvD2adid4/edit?gid=1910450454#gid=1910450454)
- [Notion](https://important-fisher-28d.notion.site/1-API-3cd06f0542338092881fdd8d883e3b3f?source=copy_link)
- Swagger: `{BaseURL}/docs`


---

## 담당 범위

| 영역 | 담당 | 담당하지 않음 |
| --- | --- | --- |
| React | 문제 표시, 풀이 입력, 결과 화면 | 문제 생성, 채점 |
| SpringBoot | 인증, 문제 DB 저장·조회, 재고 판단, AI 호출 | 모델 추론 |
| FastAPI (AI) | 프롬프트 구성, LLM 호출, 응답 검증, 스키마 정규화 | 문제 DB 소유, 사용자 인증 |

- 문제 DB의 소유권과 저장 책임은 SpringBoot에 있습니다. AI 계층은 생성 결과를 응답으로 돌려줄 뿐 직접 저장하지 않습니다.

---

## 주요 기능

- 알고리즘 문제 생성
   -  일반 문제 생성
   -  데일리 문제 생성
   -  배틀 문제 생성
- 자연어 문제 풀이 채점

---

## 시퀀스 다이어그램

### 1. 일반 문제 생성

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

### 2. 자연어 문제 풀이 채점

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

---

## 공통 규약
 
### BaseURL
 
| 환경 | BaseURL |
| --- | --- |
| 로컬 | `http://localhost:8000` |
| 개발 | 미정 |
| 운영 | 미정 |
 
### Header
 
```
Content-Type: application/json
```
 
### 상태 코드
 
| 코드 | 의미 | 발생 상황 |
| --- | --- | --- |
| 200 | OK | 정상 처리 |
| 400 | BAD_REQUEST | 값이 허용 범위를 벗어남 |
| 422 | UNPROCESSABLE_ENTITY | 필수 필드 누락, 스키마 불일치 |
| 500 | INTERNAL_SERVER_ERROR | 모델 응답 파싱 실패, 검증 실패 |
| 503 | SERVICE_UNAVAILABLE | 모델 서버 응답 없음 |
| 504 | GATEWAY_TIMEOUT | 생성 제한 시간 초과 |
 
### 공통 응답 필드
 
모든 엔드포인트의 응답 최상위에 아래 필드가 공통으로 포함됩니다.
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| success | bool | O | 성공 여부 |
| message | str | O | 사람이 읽는 결과 메시지 |
| errorCode | str(enum) | △ | 실패 시에만 존재 |
 
### errorCode
 
| errorCode | HTTP | 분류 | 재시도 | 설명 |
| --- | --- | --- | --- | --- |
| INVALID_REQUEST_FORMAT | 400 | 요청 오류 | X | JSON 파싱 실패, 스키마 불일치 |
| INVALID_DIFFICULTY | 400 | 요청 오류 | X | 난이도가 LV1~LV5가 아님 |
| INVALID_CATEGORY | 400 | 요청 오류 | X | 지원하지 않는 카테고리 태그 |
| UNSUPPORTED_LANGUAGE | 400 | 요청 오류 | X | 지원하지 않는 언어 요청 |
| MISSING_REQUIRED_FIELD | 422 | 요청 오류 | X | 필수 필드 누락 |
| MODEL_UNAVAILABLE | 503 | 일시적 실패 | O | 모델 서버 응답 없음 |
| GENERATION_TIMEOUT | 504 | 일시적 실패 | O | 생성 제한 시간 초과 |
| MODEL_OUTPUT_PARSE_ERROR | 500 | 생성 실패 | 조건부 | 모델 출력이 유효한 JSON이 아님 |
| VALIDATION_FAILED | 500 | 생성 실패 | 조건부 | 검증 파이프라인 게이트 탈락 |
| RETRY_LIMIT_EXCEEDED | 500 | 생성 실패 | X | 내부 재생성 한도 소진 |
| INTERNAL_ERROR | 500 | 서버 오류 | O | 분류되지 않은 예외 |
 
### category enum
 
| 한글 | ENUM |
| --- | --- |
| 랜덤 | RANDOM |
| Array | ARRAY |
| String | STRING |
| DP | DP |
| Graph | GRAPH |
| Tree | TREE |
| Stack/Queue | STACK_QUEUE |
| Binary Search | BINARY_SEARCH |
| Greedy | GREEDY |
| Backtracking | BACKTRACKING |
| Two Pointer | TWO_POINTER |
| Hash | HASH_TABLE |
| Heap | HEAP |
| Sorting | SORTING |
| 구현 | IMPLEMENTATION |
| 완전탐색 | BRUTE_FORCE |
| 수학 | MATH |
 
### difficulty enum
 
| 난이도 | ENUM |
| --- | --- |
| 1 | LV1 |
| 2 | LV2 |
| 3 | LV3 |
| 4 | LV4 |
| 5 | LV5 |
 
 
### problem
 
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| problemTitle | str | O | 최대 30자 | 문제 제목 |
| problemDescription | str | O | 최대 2000자 | 문제 지문 |
| inputFormat | str | O | 최대 500자 | 입력 형식 설명 |
| outputFormat | str | O | 최대 500자 | 출력 형식 설명 |
| requestedDifficulty | str(enum) | O | LV1~LV5 | 요청받은 난이도 |
| difficulty | str(enum) | O | LV1~LV5 | 실제 생성된 난이도 |
| requestedCategory | str | O | 1개 | 요청받은 카테고리 |
| category | str | O | 1개 | 실제 생성된 카테고리 |
| categorySelectReason | str | O | 1개 | 카테고리 선정 이유 |
| solutionKeywords | array\<str\> | O | 1~10개 | 자연어 답안 핵심 키워드 |
| problemExamples | array\<object\> | O | 1~3개 | 공개 입출력 예시 |
| inputConstraints | array\<object\> | O | 1~10개 | 제한 사항 |
| executionLimits | array\<object\> | O | 4개 고정 | 언어별 실행 제약 |
| hiddenTestCases | array\<object\> | O | 최대 100개 | 채점용 비공개 테스트 케이스 |
| hintComments | array\<object\> | O | 4개 고정 | 언어별 주석 힌트 |
| hintSolutionCodes | array\<object\> | O | 4개 고정 | 언어별 예시 답안 |
 
 
**problemExamples[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| input | str | O | 입력 예시 (개행 포함) |
| output | str | O | 출력 예시 |
| description | str | △ | 예시 설명. 한 줄, 최대 200자 |
 
**inputConstraints[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| target | str | O | 제약 대상 식별자. `N`, `arr`, `output` 등 |
| scope | str(enum) | O | `INPUT` / `OUTPUT` |
| dataType | str(enum) | O | `INT` / `LONG` / `DOUBLE` / `STRING` / `CHAR` / `BOOLEAN` |
| minValue | float | △ | 최솟값. 문자열 타입이면 null |
| maxValue | float | △ | 최댓값. 문자열 타입이면 null |
| dataCount | int | O | 데이터 개수. 배열이면 최대 원소 수 |
| specialConditions | array\<str\> | X | 추가 조건. 최대 5개 |
 
**executionLimits[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| language | str(enum) | O | `PYTHON` / `JAVASCRIPT` / `JAVA` / `CPP` |
| timeLimitMs | int | O | 시간 제한(ms) |
| memoryLimitKb | int | O | 메모리 제한(KB) |
 
**hiddenTestCases[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| input | str | O | 입력 |
| output | str | O | 기대 출력 |
 
**hintComments[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| language | str(enum) | O | 4개 언어 중 하나 |
| content | str | O | 주석 힌트 본문 |
 
**hintSolutionCodes[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| language | str(enum) | O | 4개 언어 중 하나 |
| content | str | O | 예시 답안 소스 |
 
---
 
## 엔드포인트 목록
 
| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/llm/problem` | 일반 문제 생성 (온디맨드) |
| POST | `/api/llm/evaluation` | 자연어 문제 풀이 채점 |
| POST | `/api/llm/problem/daily` | 데일리 문제 생성 |
| POST | `/api/llm/problem/battle` | 배틀 문제 생성 |
 
모든 엔드포인트는 SpringBoot에서 FastAPI로 호출합니다.
 
---
 
## 1. 일반 문제 생성
 
`POST /api/llm/problem`
 
DB에 조건에 맞는 미출제 문제가 없을 때 SpringBoot가 호출합니다.
 
### Request Body
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| difficulty | str(enum) | O | 문제 난이도. LV1~LV5 |
| category | str(enum) | O | 요청용 category enum |
 
```json
{
  "difficulty": "LV1",
  "category": "DP"
}
```
 
### Response Body
 
공통 응답 필드에 아래가 추가됩니다.
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| problem | object | O | 생성 문제. [problem 객체](#problem) 참조 |
 
<details>
<summary>200 응답 예시</summary>

```json
{
  "success": true,
  "message": "문제가 성공적으로 생성되었습니다.",
  "problem": {
    "problemTitle": "합이 M인 쌍의 개수",
    "problemDescription": "N개의 정수로 이루어진 배열이 주어집니다. 서로 다른 두 인덱스 i, j (i < j)를 선택하여 두 원소의 합이 M이 되는 (i, j) 쌍의 개수를 구하세요.",
    "inputFormat": "첫째 줄에 정수 N과 M이 공백으로 구분되어 주어진다.\n둘째 줄에 N개의 정수가 공백으로 구분되어 주어진다.",
    "outputFormat": "합이 M이 되는 쌍의 개수를 정수로 출력한다.",
    "requestedDifficulty": "LV2",
    "difficulty": "LV2",
    "requestedCategory": "DP",
    "category": "DP",
    "categorySelectReason": "카테고리 선택 이유",
    "solutionKeywords": [
      "해시맵",
      "여집합 탐색",
      "인덱스 쌍",
      "중복 카운팅 방지",
      "정렬 후 투 포인터"
    ],
    "problemExamples": [
      {
        "input": "5 6\n1 2 3 4 5",
        "output": "2",
        "description": "(1, 5)와 (2, 4) 두 쌍의 합이 6이므로 정답은 2입니다."
      },
      {
        "input": "3 10\n1 2 3",
        "output": "0",
        "description": "어떤 두 수를 골라도 합이 10이 되지 않으므로 정답은 0입니다."
      },
      {
        "input": "4 4\n2 2 2 2",
        "output": "6",
        "description": "값이 모두 같아도 인덱스가 다르면 서로 다른 쌍이므로 4개 중 2개를 고르는 6가지입니다."
      }
    ],
    "inputConstraints": [
      {
        "target": "arr",
        "scope": "INPUT",
        "dataType": "INT",
        "minValue": -100000,
        "maxValue": 100000,
        "dataCount": 100000,
        "specialConditions": [
          "배열에 중복된 값이 존재할 수 있다.",
          "인덱스가 다르면 값이 같아도 서로 다른 쌍으로 센다."
        ]
      },
      {
        "target": "output",
        "scope": "OUTPUT",
        "dataType": "LONG",
        "minValue": 0,
        "maxValue": 4999950000,
        "dataCount": 1,
        "specialConditions": [
          "최대 쌍의 개수가 32비트 정수 범위를 초과할 수 있다."
        ]
      }
    ],
    "executionLimits": [
      { "language": "PYTHON", "timeLimitMs": 4000, "memoryLimitKb": 512000 },
      { "language": "JAVASCRIPT", "timeLimitMs": 3000, "memoryLimitKb": 512000 },
      { "language": "JAVA", "timeLimitMs": 2000, "memoryLimitKb": 512000 },
      { "language": "CPP", "timeLimitMs": 1000, "memoryLimitKb": 256000 }
    ],
    "hiddenTestCases": [
      { "input": "2 3\n1 2", "output": "1" },
      { "input": "6 0\n-3 -2 -1 1 2 3", "output": "3" },
      { "input": "5 100000\n100000 100000 100000 100000 100000", "output": "0" }
    ],
    "hintComments": [
      {
        "language": "PYTHON",
        "content": "# [접근 방법]\n# 1. 지금까지 등장한 값의 개수를 담을 dict를 준비한다.\n# 2. 배열을 순회하며 현재 값 x에 대해 M - x가 dict에 몇 개 있는지 더한다.\n# 3. 조회가 끝난 뒤 x를 dict에 추가하면 같은 원소를 두 번 세는 일이 없다."
      },
      {
        "language": "JAVASCRIPT",
        "content": "// [접근 방법]\n// 1. 값별 등장 횟수를 담을 Map을 준비한다.\n// 2. 배열을 순회하며 M - x가 Map에 몇 개 있는지 누적한다.\n// 3. 누적 후 x를 Map에 넣어 자기 자신과 짝지어지는 경우를 막는다."
      },
      {
        "language": "JAVA",
        "content": "// [접근 방법]\n// 1. HashMap<Integer, Integer>로 값별 등장 횟수를 관리한다.\n// 2. 배열을 순회하며 M - x의 등장 횟수를 answer에 더한다.\n// 3. 정답이 int 범위를 넘을 수 있으므로 long으로 누적한다."
      },
      {
        "language": "CPP",
        "content": "// [접근 방법]\n// 1. unordered_map<int, int>로 값별 등장 횟수를 관리한다.\n// 2. 배열을 순회하며 M - x의 등장 횟수를 answer에 더한다.\n// 3. answer는 long long으로 선언해 오버플로를 피한다."
      }
    ],
    "hintSolutionCodes": [
      {
        "language": "PYTHON",
        "content": "import sys\nfrom collections import defaultdict\n\ndef main():\n    data = sys.stdin.read().split()\n    n, m = int(data[0]), int(data[1])\n    arr = list(map(int, data[2:2 + n]))\n\n    seen = defaultdict(int)\n    answer = 0\n    for x in arr:\n        answer += seen[m - x]\n        seen[x] += 1\n    print(answer)\n\nmain()"
      },
      {
        "language": "JAVASCRIPT",
        "content": "const data = require('fs').readFileSync(0, 'utf8').split(/\\s+/);\nconst n = Number(data[0]);\nconst m = Number(data[1]);\n\nconst seen = new Map();\nlet answer = 0n;\nfor (let i = 0; i < n; i++) {\n  const x = Number(data[2 + i]);\n  answer += BigInt(seen.get(m - x) ?? 0);\n  seen.set(x, (seen.get(x) ?? 0) + 1);\n}\nconsole.log(answer.toString());"
      },
      {
        "language": "JAVA",
        "content": "import java.io.*;\nimport java.util.*;\n\npublic class Main {\n    public static void main(String[] args) throws IOException {\n        StreamTokenizer st = new StreamTokenizer(new BufferedInputStream(System.in));\n        st.nextToken(); int n = (int) st.nval;\n        st.nextToken(); int m = (int) st.nval;\n\n        Map<Integer, Integer> seen = new HashMap<>();\n        long answer = 0;\n        for (int i = 0; i < n; i++) {\n            st.nextToken();\n            int x = (int) st.nval;\n            answer += seen.getOrDefault(m - x, 0);\n            seen.merge(x, 1, Integer::sum);\n        }\n        System.out.println(answer);\n    }\n}"
      },
      {
        "language": "CPP",
        "content": "#include <bits/stdc++.h>\nusing namespace std;\n\nint main() {\n    ios::sync_with_stdio(false);\n    cin.tie(nullptr);\n\n    int n, m;\n    cin >> n >> m;\n\n    unordered_map<int, int> seen;\n    seen.reserve(n * 2);\n    long long answer = 0;\n    for (int i = 0; i < n; i++) {\n        int x;\n        cin >> x;\n        auto it = seen.find(m - x);\n        if (it != seen.end()) answer += it->second;\n        seen[x]++;\n    }\n    cout << answer << '\\n';\n    return 0;\n}"
      }
    ]
  }
}
```
 
</details>

### 에러 응답
 
| HTTP | errorCode |
| --- | --- |
| 400 | INVALID_DIFFICULTY, INVALID_CATEGORY, INVALID_REQUEST_FORMAT |
| 422 | MISSING_REQUIRED_FIELD |
| 500 | MODEL_OUTPUT_PARSE_ERROR, VALIDATION_FAILED, RETRY_LIMIT_EXCEEDED, INTERNAL_ERROR |
| 503 | MODEL_UNAVAILABLE |
| 504 | GENERATION_TIMEOUT |
 
```json
{
  "success": false,
  "errorCode": "INVALID_DIFFICULTY",
  "message": "difficulty는 LV1, LV2, LV3, LV4, LV5 중 하나여야 합니다. 요청값: LV7"
}
```
 
```json
{
  "success": false,
  "errorCode": "MISSING_REQUIRED_FIELD",
  "message": "category는 필수 파라미터입니다."
}
```
 
```json
{
  "success": false,
  "errorCode": "MODEL_UNAVAILABLE",
  "message": "AI 모델 서버와의 통신 중 오류가 발생했습니다."
}
```
 
---
 
## 2. 자연어 문제 풀이 채점
 
`POST /api/llm/evaluation`
 
유저가 작성한 접근 방식 설명을 채점합니다. 코드 실행 채점이 아니라 자연어 풀이에 대한 평가입니다.
 
### Request Body
 
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| title | str | O | 최대 30자 | 문제 제목 |
| description | str | O | 최대 2000자 | 문제 지문 |
| answerCategory | str | O | 1개 | 문제의 정답 카테고리 |
| userCategory | str | O | 1개 | 유저가 선택한 카테고리 |
| keywords | array\<str\> | O | 1~10개 | 자연어 답안 핵심 키워드 |
| inputConstraints | array\<object\> | O | 1~10개 | 제한 사항 |
| executionLimits | array\<object\> | O | 4개 고정 | 언어별 실행 제약 |
| naturalSolution | str | O | 2~1000자 | 유저의 자연어 풀이. 공백(탭·줄바꿈·스페이스)만 제출한 경우 제외 |
 
```json
{
  "title": "배낭 문제",
  "description": "문제 지문",
  "answerCategory": "DP",
  "userCategory": "DP",
  "keywords": ["키워드1", "키워드2"],
  "inputConstraints": [{ "제한사항": "제한사항" }],
  "executionLimits": [],
  "naturalSolution": "유저 자연어 풀이"
}
```
 
### Response Body
 
공통 응답 필드에 아래가 추가됩니다.
 
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| score | int | O | 0~100 | 접근 방식에 대한 점수 |
| llmFeedback | str | O | 최대 200자 | 유저의 자연어 풀이에 대한 피드백 |
 
```json
{
  "success": true,
  "message": "자연어 풀이 채점이 완료되었습니다.",
  "score": 100,
  "llmFeedback": "카테고리 선정이 올바르고 핵심 키워드가 모두 포함되었습니다."
}
```
 
### 에러 응답
 
| HTTP | errorCode |
| --- | --- |
| 400 | INVALID_CATEGORY, INVALID_REQUEST_FORMAT |
| 422 | MISSING_REQUIRED_FIELD |
| 500 | MODEL_OUTPUT_PARSE_ERROR, INTERNAL_ERROR |
| 503 | MODEL_UNAVAILABLE |
| 504 | GENERATION_TIMEOUT |
 
```json
{
  "success": false,
  "errorCode": "INVALID_CATEGORY",
  "message": "지원하지 않는 카테고리입니다."
}
```
 
```json
{
  "success": false,
  "errorCode": "MISSING_REQUIRED_FIELD",
  "message": "naturalSolution은 필수 파라미터입니다."
}
```
 
---
 
## 3. 데일리 문제 생성
 
`POST /api/llm/problem/daily`
 
전체 유저 공통으로 제공되는 데일리 문제 5개를 생성합니다. 배치로 사전 생성하며, 실행 주기와 트리거 주체는 백엔드 위키를 참조합니다.
 
### Request Body
 
없습니다. 생성 개수(5개), 카테고리(랜덤), 난이도(LV1~LV2 랜덤)가 서버에 고정되어 있어 요청 파라미터가 필요하지 않습니다.
 
### Response Body
 
공통 응답 필드에 아래가 추가됩니다.
 
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| problems | array\<object\> | O | 5개 | 데일리 문제 5개. 각 원소는 [problem 객체](#problem) |
 
`problems[]`의 각 원소는 일반 문제 생성의 `problem`과 동일한 구조입니다. 단, `difficulty`는 `LV1`, `LV2` 중 하나로 제한됩니다.
 
```json
{
  "success": true,
  "message": "문제가 성공적으로 생성되었습니다.",
  "problems": [
    { "problemTitle": "합이 M인 쌍의 개수", "difficulty": "LV2", "...": "problem 객체와 동일" }
  ]
}
```
 
### 에러 응답
 
| HTTP | errorCode |
| --- | --- |
| 500 | MODEL_OUTPUT_PARSE_ERROR, VALIDATION_FAILED, RETRY_LIMIT_EXCEEDED, INTERNAL_ERROR |
| 503 | MODEL_UNAVAILABLE |
| 504 | GENERATION_TIMEOUT |
 
```json
{
  "success": false,
  "errorCode": "MODEL_OUTPUT_PARSE_ERROR",
  "message": "AI 응답 데이터를 처리하는 중 오류가 발생했습니다."
}
```
 
---
 
## 4. 배틀 문제 생성
 
`POST /api/llm/problem/battle`
 
배틀 모드용 문제 1개와 테스트케이스 3개를 생성합니다. 배틀은 짧은 시간 안에 손으로 풀 수 있는 난이도를 대상으로 하므로, 일반 문제보다 응답 구조가 단순합니다.
 
### Request Body
 
없습니다.
 
### Response Body
 
공통 응답 필드에 아래가 추가됩니다.
 
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| difficulty | str(enum) | O | LV1~LV5 | 문제 난이도 |
| category | str(enum) | O | 응답용 category enum | 문제 분야 |
| problemTitle | str | O | 최대 30자 | 문제 제목 |
| problemDescription | str | O | 최대 1000자 | 문제 본문 |
| testcases | array\<object\> | O | 3개 | 테스트 케이스 |
 
**testcases[]**
 
| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| input | str | O | 문제 입력값 |
| output | str | O | 문제 출력값(정답) |
 
```json
{
  "success": true,
  "message": "배틀 문제 생성이 완료되었습니다",
  "difficulty": "LV1",
  "category": "MATH",
  "problemTitle": "소수 판별",
  "problemDescription": "정수 N이 주어질 때, N이 소수이면 YES, 아니면 NO를 출력하시오",
  "testcases": [
    { "input": "7", "output": "YES" },
    { "input": "12", "output": "NO" },
    { "input": "2", "output": "YES" }
  ]
}
```
 
### 에러 응답
 
| HTTP | errorCode |
| --- | --- |
| 500 | MODEL_OUTPUT_PARSE_ERROR, VALIDATION_FAILED, RETRY_LIMIT_EXCEEDED, INTERNAL_ERROR |
| 503 | MODEL_UNAVAILABLE |
| 504 | GENERATION_TIMEOUT |
 
```json
{
  "success": false,
  "errorCode": "MODEL_UNAVAILABLE",
  "message": "AI 모델 서버와의 통신 중 오류가 발생했습니다."
}
```
 