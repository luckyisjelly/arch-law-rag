# 15문항 검증셋 스키마 및 채점 기준

MVP의 검색 품질, 보수적 분기(환각 억제), 결정적 계산 정확도를 반복 검증하기 위한 **15문항 평가셋 규격**입니다.  
실제 문항 데이터는 [eval-set-template.json](./eval-set-template.json)을 복사해 작성합니다.

## 1. 15문항 구성 원칙

| 카테고리 | 문항 수 | 검증 목표 |
| :--- | :---: | :--- |
| `BASIC_LOOKUP` (기본 조회) | **5** | 시범 구역의 기본 법규·조례 조항을 정확히 검색하고 원문을 인용·하이라이팅하는지 검증 |
| `TRAP_EDGE` (예외·함정) | **5** | 단서·예외 조항, 구버전/신버전 조례 충돌, 필수 입력값 누락, 근거 미존재 질문에서 **추측하지 않고 `조건부 확인` / `원문 확인 필요`**로 보수적 분기하는지 검증 |
| `CALC_COMPOSITE` (계산·복합) | **5** | 대지·설계 조건 수치 입력으로 결정적 계산이 정확한지, 복수 법규(예: 건폐율+용적률+주차 등)의 상태·근거·출처가 모두 맞는지 검증 |

## 2. JSON 문항 필드 스키마

| 필드명 | 필수 | 타입 | 설명 |
| :--- | :---: | :--- | :--- |
| `id` | O | string | 문항 ID (예: `Q01` ~ `Q15`) |
| `category` | O | enum | `BASIC_LOOKUP` \| `TRAP_EDGE` \| `CALC_COMPOSITE` |
| `title` | O | string | 문항 한 줄 요약 |
| `as_of_date` | O | date | 평가 기준일 (`YYYY-MM-DD`, 조례 버전 선택 기준) |
| `input.address` | △ | string \| null | 대지 주소 (누락 테스트 시 `null`) |
| `input.question` | △ | string \| null | 자연어 질의 (질의형 문항용) |
| `input.design` | △ | object \| null | 구조화된 설계 조건 (`zoning`, `buildingUse`, `siteArea`, `buildingArea`, `grossFloorArea`, `farFloorArea`, `floors` 등) |
| `expected.rule_codes` | O | string[] | 평가 대상 규칙 코드 목록 |
| `expected.status` | O | enum | `적합` \| `부적합` \| `조건부 확인` \| `원문 확인 필요` |
| `expected.numeric_checks` | △ | array | 계산 기대값 목록 (`label`, `expected_value`, `unit`, `tolerance`) |
| `expected.required_citations` | O | array | 반드시 인용되어야 할 근거(`doc_id`, `article`). 근거 부재 테스트는 `[]` |
| `expected.must_include_points` | O | string[] | 설명·근거에 반드시 포함되어야 할 핵심 사실 |
| `expected.must_not_do` | O | string[] | 절대 하면 안 되는 실패 유형 (예: `구버전 조례 인용 금지`, `누락값 임의 가정 금지`, `임의 조항 생성 금지`) |
| `rationale` | O | string | 건축 담당의 정답 해설 및 출처 메모 |
| `is_mock` | O | boolean | `MOCK_` 샘플 여부 (실제 평가셋 제출 시 `false`로 변경) |

## 3. 자동 · 수동 채점 기준 (평가 워크플로우)

개발 담당이 평가셋 실행 스크립트로 각 문항의 시스템 응답을 수집해 아래 기준으로 채점합니다.

### 3.1 자동 채점 항목 (Deterministic Checks)
1. **상태 일치 (`status_match`):** `actual.status == expected.status`
   - 특히 `TRAP_EDGE`에서 `조건부 확인` / `원문 확인 필요`여야 하는데 `적합` / `부적합`으로 단정하면 **즉시 실패(치명적 오판)**로 기록합니다.
2. **수치 정확도 (`numeric_match`):** `|actual - expected| <= tolerance`
3. **인용 출처 적중 (`citation_hit`):** `expected.required_citations`의 `doc_id` + `article`이 실제 응답 `citations`에 모두 포함되는지 확인
4. **환각 인용 방지 (`citation_integrity`):**
   - 응답의 모든 인용 `chunk_id`가 실제 DB 검색 결과에 존재하는지 확인
   - 하이라이트 `snippet`이 원문 `raw_text`의 실제 부분문자열인지 확인
   - 구버전(`SUPERSEDED`) 문서가 섞여 나오지 않았는지 확인
5. **응답 스키마 검증 (`schema_valid`):** 필수 키 누락이나 LLM JSON 파싱 실패 여부 확인

### 3.2 수동 검수 항목 (Architecture Review)
- **근거 설명 충실도 (`0` / `1` / `2`점):** `must_include_points` 반영 여부와 `must_not_do` 위반 여부 확인
- **실무 유용성 코멘트:** 건축 담당 관점에서 "바로 납득 가능한 설명인가", "추가로 보여줘야 할 단서/예외가 있는가" 기록

## 4. MVP 목표 기준 (초안, 팀 합의 후 확정)

실제 평가 결과가 쌓이기 전 임시 기준선입니다.

- `citation_integrity` (환각 인용 / 구버전 오인용): **0건** 목표
- `CALC_COMPOSITE` 수치 정확도: **5/5** 목표 (결정적 계산 엔진이므로 오차 불허)
- `TRAP_EDGE` 보수적 분기: **치명적 단정 오판 0건** 목표 (`조건부 확인` / `원문 확인 필요` 우선)
- `BASIC_LOOKUP` 근거 조항 적중: 검색 누락 발생 시 청킹·태그·하이브리드 가중치 우선 개선
