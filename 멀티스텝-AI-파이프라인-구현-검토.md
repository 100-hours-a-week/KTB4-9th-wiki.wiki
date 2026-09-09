# 단계 4: 멀티스텝 AI/파이프라인 구현 검토

## 목차
> - [실행 방식](#1-실행-방식)
> - [파이프라인 다이어그램](#2-파이프라인-다이어그램)
> - [사용한 모델·도구·프레임워크](#3-사용한-모델도구프레임워크)
> - [구현 코드 / 의사코드](#4-구현-코드--의사코드)
> - [멀티스텝 구조 도입으로 기대되는 이점](#5-멀티스텝-구조-도입으로-기대되는-이점)
> - [확인 필요 항목](#6-확인-필요-항목)
---

## 1. 실행 방식

Cosmos는 코딩테스트 문제를 자동 생성해 제공하는 서비스입니다. 문제 생성은 단일 LLM 호출로 처리하지 않고, 8개 단계를 순서대로 실행하는 파이프라인으로 구성했습니다.

파이프라인의 시작은 두 가지입니다. 하나는 정해진 시각에 실행되는 배치이고, 다른 하나는 문제 재고가 없을 때 들어오는 온디맨드 요청입니다. 어느 쪽으로 들어오든 이후 흐름은 동일합니다.

먼저 요청받은 난이도와 카테고리로 문제 지문을 생성합니다. 이때 벡터 DB에서 조건이 비슷한 기존 문제를 검색해 few-shot 예시로 프롬프트에 포함시킵니다. 생성 결과는 곧바로 정적 검증을 거칩니다. 필수 필드가 비어 있지 않은지, 공개 예시가 제약 범위 안에 있는지, 요청한 난이도와 생성된 난이도가 일치하는지를 코드로 검사합니다. 이 단계에는 LLM을 사용하지 않습니다.

정적 검증을 통과하면 중복 검사를 수행합니다. 지문을 임베딩으로 변환해 기존 문제와 유사도를 비교합니다. 제목과 표현이 달라도 동일한 알고리즘과 동일한 풀이 구조를 가진 문제는 사용자 입장에서 같은 문제이므로, 문자열 비교로는 걸러낼 수 없기 때문입니다.

신규로 판정되면 검증용 레퍼런스 코드를 생성합니다. 이 코드는 사용자에게 제공하지 않고 검증에만 사용합니다. 생성된 코드를 코드 실행 서비스에 넣어 공개 예시의 입력을 실행하고, 나온 출력이 지문에 적힌 예시 출력과 일치하는지 대조합니다. 이 단계가 파이프라인의 핵심 관문입니다. 여기를 통과했다는 것은 문제가 실제로 풀리고 지문의 예시가 정확하다는 사실이 실행 결과로 확인되었다는 뜻이며, 검증의 근거가 모델의 주장이 아니라 실행 결과가 됩니다.

의미 검증을 통과한 문제에 대해서만 나머지 생성 단계를 진행합니다. 비공개 테스트 케이스, 언어별 힌트 주석과 예시 답안, 자연어 채점에 사용할 핵심 키워드를 차례로 만들고 로컬 저장소의 생성 버퍼에 저장합니다. 비용이 큰 단계를 검증 뒤로 배치한 것은 폐기될 문제에 그 비용을 쓰지 않기 위해서입니다.

비공개 테스트 케이스는 모델이 입력만 생성하고, 기대 출력은 앞 단계에서 검증을 통과한 레퍼런스 코드를 실행해 채웁니다. 모델이 입력과 출력을 함께 생성하면 출력이 틀려도 확인할 방법이 없어, 올바른 풀이를 제출한 사용자가 오답 처리됩니다. 실행으로 채우면 추가 LLM 호출 없이 정답이 보장됩니다.

어느 단계에서든 검사에 걸리면 해당 문제는 폐기하고 사유를 기록합니다. 예외는 의미 검증에서 컴파일 오류나 런타임 오류로 실행 자체가 실패한 경우로, 이때는 레퍼런스 코드만 최대 3회까지 다시 생성합니다. 문제는 정상인데 코드만 잘못 생성되었을 수 있기 때문입니다. 3회를 초과하면 폐기합니다.

## 2. 파이프라인 다이어그램

```mermaid
flowchart TD
    S([시작: 배치 트리거 또는 온디맨드 요청]) --> A

    A["1. generate_problem<br/>문제 지문·제약·공개 예시 생성"] --> B
    B{"2. static_validate<br/>필수 필드·예시 범위·난이도 검사"} -->|통과| C
    C{"3. check_duplicate<br/>기존 문제와 유사도 비교"} -->|신규| D
    D["4. generate_ref_code<br/>검증용 레퍼런스 코드 생성"] --> E
    E{"5. semantic_validate<br/>공개 예시로 실행해 출력 대조"}

    E -->|통과| F["6. generate_testcases<br/>비공개 테스트 케이스 생성"]
    E -->|통과| G["7. generate_solution_code<br/>힌트 주석·언어별 예시 답안 생성"]
    E -->|통과| H["8. generate_nl_solution<br/>자연어 채점용 핵심 키워드 생성"]

    F --> I
    G --> I
    H --> I

    I[("SQLite 생성 버퍼 저장")] --> Z([완료: 응답 반환])

    B -->|검사 불통과| X
    C -->|중복| X
    E -->|지문·제약 모순| X
    E -->|실행 오류<br/>시도 3회 미만| D
    E -->|실행 오류<br/>시도 3회 초과| X

    X["폐기 처리<br/>discard_reason 기록"] --> Y[("SQLite 폐기 로그")]

    classDef llm fill:#E3F2FD,stroke:#1565C0,color:#0D2B4E
    classDef gate fill:#FFF4E5,stroke:#E67E22,color:#5A3609
    classDef store fill:#EFEFEF,stroke:#777,color:#222
    classDef fail fill:#FDECEA,stroke:#C0392B,color:#5A1B14

    class A,D,F,G,H llm
    class B,C,E gate
    class I,Y store
    class X fail
```

파란색은 LLM을 호출하는 단계, 주황색은 검증 단계입니다. 8개 단계 중 5개가 LLM 호출이고 3개는 코드 검사, 벡터 검색, 코드 실행으로 처리합니다.

1번부터 5번까지는 앞 단계의 결과가 뒤 단계의 입력이 되므로 순차 실행합니다. 6·7·8번은 모두 5번을 통과한 문제 정보만 입력으로 받고 서로의 결과를 참조하지 않으므로 병렬로 실행하며, 셋이 모두 완료되면 결과를 합쳐 저장합니다. 


### 단계별 역할

| # | 노드 | 역할 | 사용 도구 | 실패 시 |
| --- | --- | --- | --- | --- |
| 1 | generate_problem | 제목·지문·입출력 형식·제약사항·공개 예시 생성. 벡터 DB에서 few-shot 예시 조회 | Gemini API, ChromaDB | — |
| 2 | static_validate | 필드 누락, 예시 범위 초과, 형식 불일치, 제약 충돌, 난이도 불일치 검사 | 코드 | 폐기 |
| 3 | check_duplicate | 지문 임베딩으로 기존 문제와 유사도 비교 | ChromaDB | 폐기 |
| 4 | generate_ref_code | 검증 전용 레퍼런스 코드 생성 | Gemini API | — |
| 5 | semantic_validate | 공개 예시 입력으로 실행해 출력 대조, 지문·제약 모순 검사 | judge0, Gemini API | 실행 오류는 4번 재시도(최대 3회), 그 외 폐기 |
| 6 | generate_testcases | 비공개 테스트 입력 생성 후 레퍼런스 코드 실행으로 기대 출력 산출 | Gemini API, judge0 | — |
| 7 | generate_solution_code | 언어별 힌트 주석과 예시 답안 생성 | Gemini API | — |
| 8 | generate_nl_solution | 자연어 채점 기준이 될 핵심 키워드 생성 | Gemini API | — |

### 폐기 사유 분류

폐기된 문제는 사유와 함께 기록해 단계별 탈락 원인을 집계합니다.

| discard_reason | 발생 단계 | 내용 |
| --- | --- | --- |
| EMPTY_FIELD | static_validate | 필수 필드가 비어 있음 |
| EXAMPLE_OUT_OF_RANGE | static_validate | 공개 예시 입력이 제약 범위를 벗어남 |
| MISMATCH_TYPE | static_validate | 예시 출력이 출력 형식과 다름 |
| CONSTRAINT_CONFLICT | static_validate | 제약끼리 충돌 |
| MISMATCH_LABEL | static_validate | 요청 난이도와 생성 난이도가 다름 |
| DUPLICATE | check_duplicate | 기존 문제와 유사도 임계값 초과 |
| MAX_ATTEMPT_EXCEEDED | semantic_validate | 레퍼런스 코드 재생성 한도 소진 |
| PROBLEM_CONTRADICTION | semantic_validate | 문제 지문에 모순이 있음 |
| CONSTRAINT_CONTRADICTION | semantic_validate | 문제 제약에 모순이 있음 |

---

## 3. 사용한 모델·도구·프레임워크

| 구분 | 선택 | 담당 역할 |
| --- | --- | --- |
| LLM | Google Gemini Flash 계열 | 지문·코드·테스트케이스·키워드 생성 |
| 오케스트레이션 | LangGraph | 노드 실행 순서와 조건 분기 관리 |
| 벡터 DB | ChromaDB | 중복 검사, few-shot 예시 검색 |
| 코드 실행 | judge0 | 레퍼런스 코드 실행 및 출력 대조 |
| 로컬 저장소 | SQLite | 생성 버퍼, 폐기 로그, 체크포인트 |
| 스케줄러 | cron | 배치 실행 트리거 |

### 모델 등급 배치

| 용도 | 모델 | 단가 (입력 / 출력, USD per 1M) |
| --- | --- | --- |
| 주력 | `gemini-3.8-flash` | $0.75 / $3.75 |
| 저가 게이트 | `gemini-3.1-flash-lite` | $0.25 / $1.50 |
| 상향 옵션 | `gemini-3.1-pro-preview` | $2.00 / $12.00 |

### 선택 이유와 기대 효과

| 도구 | 선택 이유 | 기대 효과 |
| --- | --- | --- |
| **Gemini Flash 계열** | 문제 1건에 LLM 호출이 5회 발생하므로 총비용은 최상위 모델 단가가 아니라 실제로 호출되는 저·중급 구간 단가에 좌우된다. 따라서 단일 모델의 성능보다 주력·저가·상향 세 등급이 한 공급사 안에서 연속 제공되는지가 중요하다. 다른 공급사는 저가 구간이 더 저렴하더라도 중급 단가가 Flash보다 높아, 호출의 대부분을 차지하는 주력 노드에서 총비용이 역전된다. Flash 3.8·3.7·3.6이 동일 단가라 버전 교체 시 비용을 재산정할 필요가 없다. | 노드 단위로 모델 등급을 나눌 수 있다. 판정 성격이 강한 노드는 저가 모델에, 지문·코드 생성 노드는 주력 모델에 배치하고, 탈락률이 높은 노드만 선택적으로 상향한다. 단계별 탈락률과 단가를 함께 측정하면 상향의 효과를 수치로 비교할 수 있다. 입력 컨텍스트가 1M 토큰이라 few-shot 예시를 여러 건 넣어도 여유가 있다. |
| **LangGraph** | 파이프라인이 일직선이 아니다. 의미 검증 실패 시 4번 노드로 되돌아가는 순환 구조가 있고, 각 검증 단계마다 폐기로 빠지는 분기가 있다. 조건 분기를 함수 안에 직접 작성하면 단계가 늘어날수록 전체 흐름을 코드에서 읽어내기 어려워진다. LangGraph는 노드와 조건부 엣지로 흐름을 선언하므로 위 다이어그램과 코드 구조가 그대로 대응된다. 상태 스키마로 단계 간 전달값을 명시할 수 있다. | 체크포인트로 중간 상태를 저장해 뒤쪽 단계에서 실패했을 때 처음부터 다시 생성하지 않고 재개할 수 있다. 단계별 실행 기록이 남아 어느 노드에서 얼마나 탈락하는지 집계할 수 있고, 이 수치가 프롬프트 개선의 근거가 된다. |
| **ChromaDB** | 중복 검사를 문자열 일치로는 할 수 없다. 제목과 표현이 달라도 같은 알고리즘·같은 풀이 구조면 사용자에게는 같은 문제이므로, 지문을 임베딩으로 변환해 유사도로 판정해야 한다. 별도 서버 없이 로컬에서 실행되고 파이썬에서 바로 사용할 수 있어 MVP 단계에서 인프라 부담이 없다. | 중복 문제가 DB에 쌓이는 것을 생성 시점에 차단한다. 개인화된 새로운 문제 제공이 서비스의 차별점이므로 중복 비율은 직접적인 품질 지표다. 같은 컬렉션을 few-shot 예시 검색에도 사용해 도구 하나로 두 용도를 해결한다. |
| **judge0** | 생성된 문제가 실제로 풀리는지, 지문의 공개 예시가 맞는지는 코드를 실행해야만 확인할 수 있다. 모델에게 검산을 시키면 틀린 답을 맞다고 판단하는 경우를 걸러내지 못한다. judge0는 여러 언어의 실행 환경을 격리된 형태로 제공하므로 생성된 코드를 서버에서 직접 실행하는 데 따르는 보안 문제를 피할 수 있다. | 검증의 근거가 모델의 판단이 아닌 실행 결과가 된다. 이 관문을 통과한 문제는 정답 코드가 존재하고 공개 예시가 정확하다는 것이 보장된다. 비공개 테스트 케이스의 기대 출력도 같은 방식으로 채워 정답 오류를 원천 차단한다. 이후 사용자 제출 코드 채점에도 동일한 실행 환경을 재사용할 수 있다. |
| **SQLite** | 파이프라인 도중 생기는 데이터에는 최종 문제 DB에 들어가지 않을 것이 섞여 있다. 검증 통과 전 생성 결과, 폐기 로그, 그래프 체크포인트가 그렇다. 문제 DB 소유권은 백엔드에 있어 AI 계층이 중간 상태를 쓸 수 없고, 별도 DB 서버를 띄우는 것은 MVP 단계에서 과하다. 파일 하나로 동작하고 별도 프로세스가 필요 없다. | 폐기 사유별 집계가 가능해져 어떤 카테고리와 난이도에서 탈락이 많은지 확인할 수 있다. 프롬프트 개선 방향이 데이터로 정해진다. 서비스 DB와 완전히 분리되어 AI 계층의 실험이 서비스 데이터에 영향을 주지 않는다. |
| **cron** | 문제를 요청 시점에 실시간 생성하지 않고 배치로 미리 만들어 재고를 쌓는 방식이다. 8단계에 재시도까지 포함하면 문제 하나의 생성 시간이 사용자가 화면에서 기다릴 수 있는 수준을 넘는다. 정해진 시각에 반복 실행하는 트리거가 필요한데, cron은 별도 프레임워크 없이 운영체제 수준에서 제공되며 실행 주기를 한 줄로 표현할 수 있다. | 사용자 요청과 생성 작업이 시간적으로 분리된다. 사용자는 이미 만들어진 문제를 즉시 받고, 생성 실패나 재시도가 대기 시간에 영향을 주지 않는다. 생성 부하가 특정 시간대에 몰려 API 사용량을 예측하고 예산 안에서 관리하기 쉬워진다. |

---

## 4. 구현 코드 / 의사코드

### 4-1. ENUM

```python
class Difficulty(str, Enum):
    LV1 = "LV1"
    LV2 = "LV2"
    LV3 = "LV3"
    LV4 = "LV4"
    LV5 = "LV5"
    
class Language(str, Enum):
    PYTHON = "python"
    JAVA = "java"
    JAVASCRIPT = "javascript"
    CPP = "cpp"

class ConstraintScope(str, Enum):
    INPUT = "input"
    OUTPUT = "output"

class ConstraintDataType(str, Enum):
    INT = "int"
    LONG = "long"
    DOUBLE = "double"
    STRING = "str"
    CHAR = "char"
    BOOLEAN = "bool"

class DiscardReason(str, Enum):
    EMPTY_FIELD = "empty_field"
    EXAMPLE_OUT_OF_RANGE = "example_out_of_range"
    MISMATCH_TYPE = "mismatch_type"
    CONSTRAINT_CONFLICT = "constraint_conflict"
    MISMATCH_LABEL = "mismatch_label"
    DUPLICATE = "duplicate"
    MAX_ATTEMPT_EXCEEDED = "max_attempt_exceeded"
    PROBLEM_CONTRADICTION = "problem_contradiction"
    CONSTRAINT_CONTRADICTION = "constraint_contradiction"
   
```

### 4-2. Sub Model

```python
class Example(BaseModel):
    """problem_examples. 문제당 최대 3개 (display_order 1~3)"""
    input: str
    output: str
    explanation: Optional[str] = None 


class InputConstraint(BaseModel):
    """problems.constraints (JSON, 화면 표시용)"""
    target: str                       
    scope: ConstraintScope
    data_type: ConstraintDataType
    min_value: Optional[str] = None     
    max_value: Optional[str] = None
    data_count: Optional[int] = None
    special_conditions: list[str] = Field(default_factory=list)


class ExecutionLimit(BaseModel):
    """running_limits. 문제·언어별 한 행"""
    language: Language
    time_limit_ms: int
    memory_limit_kb: int


class TestCase(BaseModel):
    """test_cases. 문제당 최대 100개 (display_order 1~100)"""
    input: str
    expected_output: str


class HintComment(BaseModel):
    language: Language
    content: Optional[str] = None


class HintSolutionCode(BaseModel):
    language: Language
    content: Optional[str] = None
    
class LLMConfig(BaseModel):
		model_name: Optional[str] = None
		model_version: Optional[str] = None
		prompt_version: Optional[str] = None
		temperature: Optional[float] = None
		top_k: Optional[int] = 3
```

### 4-3. GraphState

```python
# LLMConfig용 reducer
def merge_node_models(
    left: Dict[str, LLMConfig],
    right: Dict[str, LLMConfig],
) -> Dict[str, LLMConfig]:
    """리듀서가 없으면 노드마다 node_models 전체가 덮어써진다."""
    return {**left, **right}

# 폐기 이유 넣는 공통 헬퍼
def discard(reason: DiscardReason, detail: str) -> dict:
    return {
        "is_discarded": True,
        "discard_reason": reason,
        "discard_detail": detail,
    }

class GraphState(BaseModel):
    # ---- input
    requested_difficulty: Difficulty
    requested_category: str

    # ---- problem
    difficulty: Optional[Difficulty] = None
    category: Optional[str] = None
    category_select_reason: Optional[str] = None
    problem_title: Optional[str] = None
    problem_description: Optional[str] = None
    input_format: Optional[str] = None
    output_format: Optional[str] = None
    problem_examples: list[Example] = Field(default_factory=list)
    input_constraints: list[InputConstraint] = Field(default_factory=list)
    execution_limits: list[ExecutionLimit] = Field(default_factory=list)

    # ---- testcase 
    hidden_test_cases: list[TestCase] = Field(default_factory=list)

    # ---- hint
    hint_comments: list[HintComment] = Field(default_factory=list)
    hint_solution_codes: list[HintSolutionCode] = Field(default_factory=list)
    
    # ---- nl keywords
    solution_keywords: list[str] = Field(default_factory=list)
    
    # ---- 정적 검증
    is_statically_validated: bool = False

    # ---- 중복 검사
    is_duplicated: bool = False
    algorithm_core: Optional[str] = None # 중복 비교용 알고리즘 핵심 요약
    
    # ---- 검증용 예시 코드
    reference_code: Optional[str] = None
    reference_language:Optional[str] = None
        
    # ---- 의미 검증
    is_semantically_valid: bool = False
    semantic_validation_attempt: int = 0
    semantic_validation_max_attempt: int = 3
    
    # ---- 폐기 이유
    is_discarded: bool = False
    discard_reason: Optional[DiscardReason] = None
    discard_detail: Optional[str] = None
    
    # ---- 분석용
    node_models: Annotated[
            Dict[str, LLMConfig], merge_node_models
        ] = Field(default_factory=dict)  # key는 노드 이름
        
```

### 4-4. 노드 구현

**generate_problem : 문제 지문 생성**

```python
GENERATE_PROBLEM_PROMPT = """당신은 코딩 테스트 문제 출제자다.

[요청]
난이도: {difficulty}
카테고리: {category}

[참고 문제]  (형식만 참고. 내용 복제 금지)
{few_shot}

[규칙]
- 요청한 난이도와 카테고리에 맞는 새 문제를 만든다.
- 예시는 1~3개. 모든 예시는 제약 조건을 반드시 만족해야 한다.
- 제약은 입력(input)과 출력(output)을 각각 명시한다.
- 실행 제한은 {languages} 각 언어에 대해 지정한다.
- category_select_reason에는 이 카테고리로 판단한 근거를 한 문장으로 적는다.

[출력]
아래 JSON만 출력한다. 설명, 코드펜스 금지.
{{"difficulty": "LV3", "category": "...", "category_select_reason": "...",
  "problem_title": "...", "problem_description": "...",
  "input_format": "...", "output_format": "...",
  "problem_examples": [{{"input": "...", "output": "...", "explanation": "..."}}],
  "input_constraints": [{{"target": "N", "scope": "input", "data_type": "int",
    "min_value": "1", "max_value": "100000", "data_count": 1,
    "special_conditions": ["서로 다른 수"]}}],
  "execution_limits": [{{"language": "python", "time_limit_ms": 2000,
    "memory_limit_kb": 262144}}]}}
"""
```
```python
async def generate_problem(state: GraphState) -> dict:
    cfg = LLMConfig(model_name=..., prompt_version="generate_problem/v1", top_k=3)

    # 1. few shot 문제 조회 (난이도·카테고리 조건)
    few_shot = await fetch_few_shot(
        difficulty=state.requested_difficulty,
        category=state.requested_category,
        k=cfg.top_k,
   
    # 2. build prompt
    prompt = GENERATE_PROBLEM_PROMPT.format(
        difficulty=state.requested_difficulty.value,
        category=state.requested_category,
        few_shot=render_few_shot(few_shot),
        languages=", ".join(lang.value for lang in Language),
    )

    # 3. llm 호출
    data = parse_json(await call_llm(prompt, cfg))

    return {
        "difficulty": Difficulty(data["difficulty"]),
        "category": data["category"],
        "category_select_reason": data["category_select_reason"],
        "problem_title": data["problem_title"],
        "problem_description": data["problem_description"],
        "input_format": data["input_format"],
        "output_format": data["output_format"],
        "problem_examples": [Example(**e) for e in data["problem_examples"]],
        "input_constraints": [InputConstraint(**c) for c in data["input_constraints"]],
        "execution_limits": [ExecutionLimit(**l) for l in data["execution_limits"]],
        "node_models": {"generate_problem": cfg},
    }
```

**static_validate : 정적 검증**

```python
async def static_validate(state: GraphState) -> dict:
    # 1. 필드 누락 : 출력 포맷이 비어있다.
    required = {
        "난이도": state.difficulty,
        "카테고리": state.category,
        "문제 제목": state.problem_title,
        "문제 지문": state.problem_description,
        "입력 포맷": state.input_format,
        "출력 포맷": state.output_format,
        "예시": state.problem_examples,
        "제약": state.input_constraints,
        "실행 제한": state.execution_limits,
    }
    for name, value in required.items():
        if not value:
            return discard(DiscardReason.EMPTY_FIELD, f"{name}이(가) 비었음")

    # 언어별 실행 제한이 모두 있는지도 함께 본다.
    if {l.language for l in state.execution_limits} != set(Language):
        return discard(DiscardReason.EMPTY_FIELD, "일부 언어의 실행 제한이 없음")

    # 2. 라벨 불일치 : 유저가 요청한건 Lv5 인데 생성된 건 Lv3
    if state.difficulty != state.requested_difficulty:
        return discard(
            DiscardReason.MISMATCH_LABEL,
            f"요청 {state.requested_difficulty.value} / "
            f"생성 {state.difficulty.value}",
        )

    input_constraints = [c for c in state.input_constraints
                         if c.scope == ConstraintScope.INPUT]

    # 3. 예시 범위 초과 : 입력 예시가 제약을 벗어난다
    for idx, example in enumerate(state.problem_examples, start=1):
        for constraint in input_constraints:
            values = parse_values(example.input, constraint)  # 입력 포맷 기준 파싱

            if constraint.data_count is not None and len(values) != constraint.data_count:
                return discard(
                    DiscardReason.EXAMPLE_OUT_OF_RANGE,
                    f"예시 {idx}: {constraint.target} 개수가 제약과 다름",
                )
            if out_of_range(values, constraint.min_value, constraint.max_value):
                return discard(
                    DiscardReason.EXAMPLE_OUT_OF_RANGE,
                    f"예시 {idx}: {constraint.target}이(가) 제약 범위를 벗어남",
                )

    # 4. 형식 불일치 : 예시 출력이 출력 포맷과 다르다
    for idx, example in enumerate(state.problem_examples, start=1):
        for constraint in state.input_constraints:
            if constraint.scope != ConstraintScope.OUTPUT:
                continue
            if not matches_type(example.output, constraint.data_type):
                return discard(
                    DiscardReason.MISMATCH_TYPE,
                    f"예시 {idx}: 출력 타입이 {constraint.data_type}이(가) 아님",
                )
        if not matches_shape(example.output, state.output_format):
            return discard(
                DiscardReason.MISMATCH_TYPE,
                f"예시 {idx}: 예시 출력이 출력 포맷과 다름",
            )

    # 5. 제약 충돌 : 서로 다른 수 N개인데 N 최대값이 값 범위보다 크다
    for constraint in input_constraints:
        if "서로 다른" not in " ".join(constraint.special_conditions):
            continue
        if constraint.data_count is None or constraint.min_value is None:
            continue
        distinct_capacity = int(constraint.max_value) - int(constraint.min_value) + 1
        if constraint.data_count > distinct_capacity:
            return discard(
                DiscardReason.CONSTRAINT_CONFLICT,
                f"{constraint.target}: 서로 다른 값 {constraint.data_count}개를 "
                f"{distinct_capacity}개 범위에서 만들 수 없음",
            )

    return {
        "is_statically_validated": True,
    }
	
```

**check_duplicate : 중복 검사**

```python
def check_duplicate(state: GraphState) -> dict:
    # 중복 검사 - RAG

    # 중복 시
    return {"is_duplicate": True}

    return {"is_duplicate": False}
```

**generate_ref_code : 검증용 코드 생성**

```python
GENERATE_REF_CODE_PROMPT = """당신은 알고리즘 문제 풀이자다.

[문제]
{problem}

[규칙]
- {language}로 푼다. 표준 입출력만 쓴다.
- 외부 라이브러리를 쓰지 않는다.
- 실행 제한 {time_limit_ms}ms / {memory_limit_kb}KB 안에 들어와야 한다.
- 주석, 설명, 코드펜스 없이 소스 코드만 출력한다.
"""
```
```python
async def generate_ref_code(state: GraphState) -> dict:
    cfg = LLMConfig(model_name=..., prompt_version="ref_code/v1", temperature=0.2)
    limit = next(l for l in state.execution_limits if l.language == REFERENCE_LANGUAGE)

    # build prompt (category, category_select_reason은 넣지 않는다)
    prompt = GENERATE_REF_CODE_PROMPT.format(
        problem=render_problem(state, include_category=False),
        language=REFERENCE_LANGUAGE.value,
        time_limit_ms=limit.time_limit_ms,
        memory_limit_kb=limit.memory_limit_kb,
    )

    # llm invoke
    reference_code = strip_code_fence(await call_llm(prompt, cfg))

    return {
        "reference_code": reference_code,
        "reference_language": REFERENCE_LANGUAGE,
        "node_models": {"generate_ref_code": cfg},
    }
```

**semantic_validate : 의미 검증**

```python
SEMANTIC_VALIDATE_PROMPT = """당신은 코딩 테스트 문제 검수자다.

[문제]
{problem}

[검수 항목]
1. 지문 모순 - 지문과 예시가 어긋나거나, 지문만으로 답이 하나로 정해지지 않는가
2. 제약 모순 - 제약끼리 충돌하거나, 제약을 만족하는 입력이 존재하지 않는가

[출력]
{{"problem_contradiction": false, "constraint_contradiction": false, "detail": ""}}
"""
```
```python
async def semantic_validate(state: GraphState) -> dict:
    reference_code = state.reference_code
    attempt = state.semantic_validation_attempt

    # 재시도 초과
    if attempt >= state.semantic_validation_max_attempt:
        return discard(
            DiscardReason.MAX_ATTEMPT_EXCEEDED,
            "의미 검증 재시도 횟수를 초과했습니다.",
        )

    limit = next(l for l in state.execution_limits
                 if l.language == state.reference_language)

    # judge0 를 이용해 입출력 확인
    for idx, example in enumerate(state.problem_examples, start=1):
        result = await judge0_run(
            source=reference_code,
            language=state.reference_language,
            stdin=example.input,
            time_limit_ms=limit.time_limit_ms,
            memory_limit_kb=limit.memory_limit_kb,
        )

        # 컴파일 에러, 런타임 에러, 타임아웃 -> 검증용 코드를 다시 만든다
        if result.status in (Status.COMPILE_ERROR, Status.RUNTIME_ERROR, Status.TIMEOUT):
            return {"semantic_validation_attempt": attempt + 1}

        # 예시 불일치 -> 덮어쓰지 않고 재시도, 초과하면 폐기된다
        if normalize(result.stdout) != normalize(example.output):
            return {"semantic_validation_attempt": attempt + 1}

    # prompt build (검수 단계에서는 카테고리를 함께 보여준다)
    cfg = LLMConfig(model_name=..., prompt_version="semantic_validate/v1", temperature=0.0)
    prompt = SEMANTIC_VALIDATE_PROMPT.format(
        problem=render_problem(state, include_category=True)
    )

    # llm invoke
    verdict = parse_json(await call_llm(prompt, cfg))

    # 지문 모순
    if verdict["problem_contradiction"]:
        return {
            "node_models": {"semantic_validate": cfg},
            **discard(
                DiscardReason.PROBLEM_CONTRADICTION,
                verdict.get("detail") or "문제 지문에 모순이 있습니다.",
            ),
        }

    # 제약 모순
    if verdict["constraint_contradiction"]:
        return {
            "node_models": {"semantic_validate": cfg},
            **discard(
                DiscardReason.CONSTRAINT_CONTRADICTION,
                verdict.get("detail") or "문제 제약에 모순이 있습니다.",
            ),
        }

    return {
        "is_semantically_valid": True,
        "node_models": {"semantic_validate": cfg},
    }
```

**generate_testcases : 테스트 케이스 생성**

```python
GENERATE_TESTCASE_PROMPT = """당신은 코딩 테스트 히든 테스트케이스 설계자다.

[문제]
{problem}

[규칙]
- 입력만 {count}개 만든다. 출력은 만들지 않는다.
- 제약을 반드시 지킨다. 입력 포맷을 그대로 따른다.
- 최소값, 최대값, 경계, 중복, 정렬된 입력, 역순 입력을 반드시 포함한다.
- 나머지는 무작위로 흩어지게 만든다.

[출력]
{{"inputs": ["...", "..."]}}
"""
```
```python
async def generate_testcases(state: GraphState) -> dict:
    cfg = LLMConfig(model_name=..., prompt_version="testcase/v1", temperature=0.8)
    limit = next(l for l in state.execution_limits
                 if l.language == state.reference_language)

    # build prompt
    prompt = GENERATE_TESTCASE_PROMPT.format(
        problem=render_problem(state, include_category=True),
        count=100,
    )

    # llm invoke
    inputs = parse_json(await call_llm(prompt, cfg))["inputs"]

    # 기대 출력은 reference_code 실행으로 채운다
    hidden_test_cases = []
    for raw_input in inputs[:100]:
        result = await judge0_run(
            source=state.reference_code,
            language=state.reference_language,
            stdin=raw_input,
            time_limit_ms=limit.time_limit_ms,
            memory_limit_kb=limit.memory_limit_kb,
        )
        if result.status is not Status.OK:
            continue  # 실행 실패한 입력은 버린다
        hidden_test_cases.append(
            TestCase(input=raw_input, expected_output=normalize(result.stdout))
        )

    return {
        "hidden_test_cases": hidden_test_cases,
        "node_models": {"generate_testcases": cfg},
    }
```

**generate_solution_code : 힌트 주석, 코드 생성**

```python
GENERATE_SOLUTION_CODE_PROMPT = """당신은 코딩 테스트 해설자다.

[문제]
{problem}

[규칙]
- {language}로 정답 코드를 쓴다. 표준 입출력만 쓴다.
- 코드에는 각 단계가 무엇을 하는지 주석을 단다.
- 힌트 주석(hint_comment)은 코드를 보지 않고도 읽을 수 있는 풀이 순서 설명이다.
  정답 코드를 그대로 옮기지 말고, 무엇을 어떤 순서로 하면 되는지만 쓴다.

[출력]
{{"hint_comment": "...", "solution_code": "..."}}
"""
```
```python
async def generate_solution_code(state: GraphState) -> dict:
    cfg = LLMConfig(model_name=..., prompt_version="solution_code/v1", temperature=0.2)

    hint_comments = []
    hint_solution_codes = []

    for language in Language:
        # build prompt
        prompt = GENERATE_SOLUTION_CODE_PROMPT.format(
            problem=render_problem(state, include_category=True),
            language=language.value,
        )

        # invoke llm
        data = parse_json(await call_llm(prompt, cfg))

        hint_comments.append(
            HintComment(language=language, content=data["hint_comment"])
        )
        hint_solution_codes.append(
            HintSolutionCode(language=language, content=data["solution_code"])
        )

    return {
        "hint_comments": hint_comments,
        "hint_solution_codes": hint_solution_codes,
        "node_models": {"generate_solution_code": cfg},
    }
```

**generate_nl_solution : 자연어 풀이 핵심 키워드 생성**

```python
GENERATE_NL_SOLUTION_PROMPT = """당신은 코딩 테스트 채점 기준 설계자다.

[문제]
{problem}

[규칙]
- 이 문제를 말로 설명해 풀 때 반드시 나와야 하는 핵심 키워드를 5~10개 뽑는다.
- 알고리즘 이름, 자료구조, 핵심 아이디어, 시간복잡도를 포함한다.
- 문제 지문에 그대로 나오는 단어는 키워드가 아니다.

[출력]
{{"solution_keywords": ["...", "..."]}}
"""
```
```python
async def generate_nl_solution(state: GraphState) -> dict:
    cfg = LLMConfig(model_name=..., prompt_version="nl_solution/v1", temperature=0.3)

    # build prompt
    prompt = GENERATE_NL_SOLUTION_PROMPT.format(
        problem=render_problem(state, include_category=True)
    )

    # llm invoke
    solution_keywords = parse_json(await call_llm(prompt, cfg))["solution_keywords"]

    return {
        "solution_keywords": solution_keywords,
        "node_models": {"generate_nl_solution": cfg},
    }
```

### 4-5. 자연어 풀이 채점

```python
class RequestBody(BaseModel):
    category: Optional[str] = None
    categorySelectReason: Optional[str] = None
    problemTitle: Optional[str] = None
    problemContent: Optional[str] = None
    inputFormat: Optional[str] = None
    outputFormat: Optional[str] = None
    problemExamples: list[Example] = Field(default_factory=list)
    inputConstraints: list[InputConstraint] = Field(default_factory=list)
    executionLimits: list[ExecutionLimit] = Field(default_factory=list)
    solutionKeywords: list[str] = Field(default_factory=list)
    naturalSolution: str
```
```python
class ResponseBody(BaseModel):
    success: bool = True
    message: str = "자연어 풀이 채점이 완료되었습니다."
    score: int
    llmFeedback: str
```

```python
EVALUATE_NL_SOLUTION_PROMPT = """당신은 코딩 테스트 자연어 풀이 채점자다.

[문제]
{problem}

[정답 카테고리]
{category} ({category_select_reason})

[핵심 키워드]
{solution_keywords}

[유저 풀이]
{natural_solution}

[채점 기준]
- 접근 방식이 맞는가 (60점)
- 핵심 키워드가 얼마나 포함되었는가 (30점)
- 설명이 실행 가능한 순서로 이어지는가 (10점)
- 단어만 나열하고 근거가 없으면 키워드 점수를 주지 않는다.
- 0~100 사이 정수로 채점한다.

[출력]
{{"score": 100, "feedback": "두 문장 이내"}}
"""
```
```python
@app.post("/api/llm/evaluation")
async def evaluate_nl_solution(request: RequestBody) -> ResponseBody:
    cfg = LLMConfig(model_name=..., prompt_version="evaluate/v1", temperature=0.0)

    # build prompt
    prompt = EVALUATE_NL_SOLUTION_PROMPT.format(
        problem=render_problem_from_request(request),
        category=request.category,
        category_select_reason=request.categorySelectReason,
        solution_keywords=", ".join(request.solutionKeywords),
        natural_solution=request.naturalSolution,
    )

    # invoke llm
    data = parse_json(await call_llm(prompt, cfg))

    return ResponseBody(
        score=int(data["score"]),
        llmFeedback=data["feedback"],
    )
	
```

---

## 5. 멀티스텝 구조 도입으로 기대되는 이점

### 실패 원인을 단계 단위로 특정할 수 있음

단일 호출로 문제 전체를 생성하면 품질이 낮을 때 지문이 문제인지, 테스트 케이스가 문제인지, 정답 코드가 문제인지 구분할 수 없습니다. 단계를 나누면 각 노드의 탈락률과 폐기 사유가 개별 수치로 남습니다. 정적 검증 탈락이 많으면 출력 형식 지시가 부족한 것이고, 의미 검증 탈락이 많으면 문제 자체의 논리가 불완전한 것이므로 개선 대상이 달라집니다.

### 재생성 범위를 최소화해 비용을 절감함

단일 호출에서는 결과의 일부만 잘못되어도 전체를 다시 생성해야 합니다. 단계를 분리했기 때문에 실행 오류가 났을 때 레퍼런스 코드만 다시 만들고, 비용이 큰 후반 단계(테스트 케이스, 언어별 예시 답안 4종, 키워드)는 검증을 통과한 문제에만 적용합니다. 폐기될 문제에 그 비용을 쓰지 않습니다.

### 실행 기반 검증을 파이프라인 안에 넣을 수 있음

코드를 실행해 정답을 확인하는 작업은 단일 LLM 호출 안에서 할 수 없습니다. 생성과 검증을 별도 노드로 분리했기 때문에 외부 실행 환경과 벡터 검색을 흐름 중간에 삽입할 수 있고, 그 결과 검증의 근거가 모델의 자체 판단이 아니라 실행 결과와 유사도 수치가 됩니다.

### 단계별 요구사항이 명확해져 출력 품질이 올라감

하나의 프롬프트에 지문·제약·테스트 케이스·정답 코드를 동시에 요구하면 각 항목의 지시가 짧아지고 항목 간 일관성이 떨어집니다. 단계를 나누면 각 호출이 하나의 산출물에만 집중하고, 앞 단계에서 검증된 결과를 입력으로 받으므로 뒤 단계의 오류 가능성이 줄어듭니다.

### 서비스 요구와의 관련성

| 서비스 요구 | 대응 설계 |
| --- | --- |
| 개인화된 새로운 문제 제공 | 중복 검사가 생성 시점에 중복을 차단한다. 저장 이후에 검사하면 이미 사용자에게 노출된 뒤에 발견된다 |
| 잘못된 문제가 사용자에게 도달하지 않아야 함 | 정적 검증과 의미 검증 두 관문, 그리고 실행으로 채운 테스트 케이스 정답. 답이 틀린 문제가 나가면 사용자가 맞는 풀이를 내고도 오답 처리되어 학습 서비스의 신뢰를 직접 훼손한다 |
| 응답 시간 안에 문제를 제공해야 함 | 배치로 사전 생성해 재고로 관리하고, 사용자 요청 시점에는 DB 조회만 수행한다 |
| 예산 제약 안에서 운영되어야 함 | 검증을 앞쪽에, 비용이 큰 생성을 뒤쪽에 배치했다. 폐기 로그로 어느 조건에서 폐기가 많은지 확인해 호출량을 줄일 지점을 찾는다 |

---

## 6. 확인 필요 항목

| 항목 | 내용 |
| --- | --- |
| 노드별 모델 배치 | `node_models` 필드는 있으나 어느 노드에 어느 등급을 쓸지 미확정. 초기 측정 후 결정 |
| 채점의 카테고리 비교 | 채점 입력에 카테고리가 포함되어 있지 않아 현재는 키워드 기반 채점만 가능 |
| 채점 요청 필수 여부 | `problem_title`과 `problem_content`가 Optional. 지문 없이 채점이 성립하는지 확인 필요 |
| language enum 표기 | 내부 코드는 소문자, 외부 응답 명세는 대문자. 추후 통일 |