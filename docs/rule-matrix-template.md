# 결정적 계산 엔진용 법규 기준표 포맷

건폐율, 용적률, 주차대수, 일조권 등 **수치 계산과 임계치 판정은 절대 LLM에게 맡기지 않습니다.**  
건축 담당이 공식 원문을 근거로 아래 기준표를 채우면, 개발 담당이 서버 코드의 규칙 엔진 + 단위 테스트로 구현합니다.

> **주의:** 아래 표의 `MOCK_` 행은 **컬럼 사용법 예시**입니다. 실제 수치·조항 번호·산식은 반드시 공식 원문에서 확인해 기입합니다.

## 1. 상태 판정 공통 규칙 (`status`)

| 상태 | 판정 조건 |
| :--- | :--- |
| `적합` | 필수 입력값이 모두 존재하고, 적용 기준을 명확히 식별했으며, 계산값이 허용 기준을 충족 |
| `부적합` | 필수 입력값이 모두 존재하고, 적용 기준을 명확히 식별했으며, 계산값이 허용 기준을 초과/미달 |
| `조건부 확인` | 완화·강화 조건, 예외·단서, 지구단위계획 상충, 도로 조건 등 **추가 확인이 필요한 요소가 있거나 필수 입력값이 일부 누락**된 경우 |
| `원문 확인 필요` | DB에서 적용 가능한 공식 근거 청크를 찾지 못했거나 버전/시행일 검증에 실패한 경우 |

## 2. 기준표 컬럼 정의

| 컬럼명 | 필수 | 설명 |
| :--- | :---: | :--- |
| `rule_code` | O | 규칙 고유 코드 (`BCR`, `FAR`, `PARKING`, `SUNLIGHT` 등) |
| `rule_name` | O | 사용자 화면에 표시할 법규명 |
| `jurisdiction` | O | 적용 관할 (시범 자치구 또는 `NATIONAL`) |
| `zoning` | O | 적용 용도지역 / 지구단위계획 구역 |
| `building_use` | O | 적용 건물 용도 (`ALL` 가능) |
| `required_inputs` | O | 계산에 반드시 필요한 입력 필드 목록 (누락 시 `조건부 확인`) |
| `formula_desc` | O | 사람이 검증할 수 있는 계산식 (단위·반올림/올림/절사 규칙 포함) |
| `operator` | O | 비교 연산자 (`<=`, `>=`, `<`, `>`, `MANUAL`) |
| `threshold_value` | △ | 기준 수치 (`MANUAL`이거나 조건별 분기면 조건별로 행 분리) |
| `threshold_unit` | △ | 단위 (`%`, `대`, `m` 등) |
| `rounding_rule` | O | 소수점 처리 규칙 (예: `소수점 둘째 자리 반올림`, `소수점 이하 올림`, `원문 확인`) |
| `exception_triggers` | O | `조건부 확인`으로 보수적 분기해야 하는 조건 (예: 완화 규정, 특수 대지, 경과조치) |
| `source_doc_id` | O | `law_document.doc_id`와 매핑 |
| `source_article` | O | 공식 조항 표기 |
| `effective_date` | O | 기준 시행일 (`YYYY-MM-DD`) |
| `notes` | X | 건축 담당 주의 메모 / 공공데이터 API 누락 시 사용자 입력 안내 |

## 3. 기준표 작성 예시 (`MOCK_`)

| `rule_code` | `rule_name` | `jurisdiction` | `zoning` | `building_use` | `required_inputs` | `formula_desc` | `operator` | `threshold_value` | `threshold_unit` | `rounding_rule` | `exception_triggers` | `source_doc_id` | `source_article` | `effective_date` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| `MOCK_BCR` | 건폐율 검토 (예시) | `MOCK_DISTRICT` | `MOCK_ZONE_A` | `ALL` | `siteArea`, `buildingArea` | `(buildingArea / siteArea) * 100` | `<=` | `MOCK_NUMERIC` | `%` | `원문 확인` | `완화 대상 여부, 지구단위계획 별도 상한 존재 여부` | `MOCK_DISTRICT_ORD_2026_01` | `MOCK_제00조제0항` | `2026-01-01` |
| `MOCK_FAR` | 용적률 검토 (예시) | `MOCK_DISTRICT` | `MOCK_ZONE_A` | `ALL` | `siteArea`, `farFloorArea` (지하층 등 제외 면적 구분 확인) | `(farFloorArea / siteArea) * 100` | `<=` | `MOCK_NUMERIC` | `%` | `원문 확인` | `연면적만 입력되고 용적률 산정용 연면적 제외 항목이 미확정인 경우` | `MOCK_DISTRICT_ORD_2026_01` | `MOCK_제00조제0항` | `2026-01-01` |
| `MOCK_PARKING` | 부설주차장 검토 (예시) | `MOCK_DISTRICT` | `MOCK_ZONE_A` | `MOCK_USE_A` | `grossFloorArea` (또는 시설별 면적) | `원문 기준 산식 기입` | `>=` | `MOCK_산식결과` | `대` | `원문 확인 (올림/반올림)` | `복합용도, 지역별 강화·완화 구역, 기계식 허용 여부` | `MOCK_PARKING_ORD_2026_01` | `MOCK_별표0` | `2026-01-01` |

## 4. MVP에서 반드시 확인해야 할 입력값 엣지 케이스

1. **연면적 vs 용적률 산정용 연면적:** 사용자가 전체 연면적만 입력한 경우, 지하층·주차장 면적 등이 분리되지 않았다면 그대로 `적합`/`부적합`을 단정하지 않고 `조건부 확인` + 안내 문구를 반환합니다.
2. **단위 불일치 / 0 이하 입력:** 면적(`㎡` vs 평), 높이(`m`), `siteArea <= 0` 같은 비정상 값은 계산을 수행하지 않고 입력 검증 에러로 차단합니다.
3. **공공데이터 API 누락:** 주소 조회에서 용도지역이나 대지면적이 누락·지연되면 임의 기본값으로 채우지 않고, **사용자 직접 입력 보완**을 요구하거나 `조건부 확인`으로 분기합니다.
4. **지구단위계획 우선 적용:** 일반 용도지역 조례 기준과 지구단위계획 기준이 함께 검색될 때, 둘의 우선순위와 병기 여부를 `exception_triggers` / `notes`에 명확히 적어 둡니다.
5. **실제 값 전달 포맷:** 위 표가 완성되면 Google Sheets / Excel → CSV(`docs/rules-data.csv`, 추후 생성) 형태로 전달해도 좋고, 그대로 Markdown 표로 PR에 올려도 됩니다.
