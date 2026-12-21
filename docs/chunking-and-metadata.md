# 조항 단위 청킹 및 메타데이터 명세

`pgvector` + 키워드 하이브리드 RAG에서 **검색 정확도, 버전 충돌 방지, 원문 하이라이팅**을 보장하기 위한 문서·청크 규격입니다.

## 1. 계층 구조 (Document → Chunk)

하나의 공식 법령·조례·고시 문서를 `law_document`로 등록하고, 실제 검색·인용 단위인 조/항/표 항목을 `law_chunk`로 분할합니다.

### 1.1 `law_document` (문서 메타데이터)

| 필드명 | 필수 | 타입 | 설명 | 예시 (`MOCK_`) |
| :--- | :---: | :--- | :--- | :--- |
| `doc_id` | O | string | 내부 고유 ID (안정적 키, 버전 포함 권장) | `MOCK_DISTRICT_ORD_2026_01` |
| `doc_name` | O | string | 공식 문서명 | `MOCK_시범자치구 도시계획 조례` |
| `doc_type` | O | enum | `ACT`(법률) / `DECREE`(시행령) / `RULE`(시행규칙) / `ORDINANCE`(지자체 조례) / `DUP`(지구단위계획) / `GUIDELINE`(지침) | `ORDINANCE` |
| `jurisdiction` | O | string | 적용 관할 (`NATIONAL` 또는 시/구 코드·명칭) | `MOCK_DISTRICT` |
| `version` | O | string | 개정/고시 버전 식별자 | `MOCK_v2026.01` |
| `notice_date` | △ | date | 고시일/공포일 (`YYYY-MM-DD`, 확인 가능한 경우 필수) | `2026-01-01` |
| `effective_date` | O | date | 시행일 (`YYYY-MM-DD`) | `2026-01-01` |
| `status` | O | enum | `ACTIVE`(현행) / `SUPERSEDED`(개정 전 구버전) / `PENDING`(시행 예정) | `ACTIVE` |
| `superseded_by` | X | string | 대체한 신버전 `doc_id` (구버전일 때 기록) | `null` |
| `source_url` | O | string | 공식 원문 URL (국가법령정보센터, 지자체 고시 게시판 등) | `https://example.invalid/source` |
| `verified_by` | O | string | 원문 확인자 (팀원 식별) | `arch-member` |
| `verified_at` | O | date | 원문 대조일 (`YYYY-MM-DD`) | `2026-01-02` |

### 1.2 `law_chunk` (검색 · 인용 청크)

| 필드명 | 필수 | 타입 | 설명 | 예시 (`MOCK_`) |
| :--- | :---: | :--- | :--- | :--- |
| `chunk_id` | O | string | 고유 ID (`{doc_id}_{조항키}_{순번}`) | `MOCK_DISTRICT_ORD_2026_01_A00_P00` |
| `doc_id` | O | string | 상위 `law_document` 참조 | `MOCK_DISTRICT_ORD_2026_01` |
| `article` | O | string | 조항 표기 (예: 제O조, 제O조제O항, 별표 O) | `MOCK_제00조제0항` |
| `article_title` | △ | string | 조 제목 (있는 경우) | `MOCK_건폐율 제한` |
| `section_path` | O | string | 문서 내 계층 경로 (브레드크럼) | `MOCK_제0장 > MOCK_제00조 > MOCK_제0항` |
| `zoning_tags` | △ | string[] | 적용 용도지역/지구 태그 (필터링용, 없으면 `["ALL"]`) | `["MOCK_ZONE_A"]` |
| `building_use_tags` | △ | string[] | 적용 건물 용도 태그 (필터링용, 없으면 `["ALL"]`) | `["MOCK_USE_A"]` |
| `topic_tags` | O | string[] | 법규 주제 태그 (`BCR`, `FAR`, `PARKING`, `SUNLIGHT`, `HEIGHT`, `SETBACK`, `USE_RESTRICTION` 등) | `["BCR"]` |
| `raw_text` | O | string | **원문 그대로 보존**한 청크 본문 (요약·윤문 금지) | `MOCK_ 원문 텍스트 그대로 보존` |
| `table_markdown` | X | string | 표·별표 청크인 경우 구조화한 Markdown 표 | `\| 구분 \| 기준 \|` |
| `page_ref` | X | string | PDF/고시문 원문 페이지 번호 (있는 경우) | `p.12` |
| `chunk_hash` | O | string | `raw_text` 정규화 SHA-256 (재적재·중복 방지용) | `(서버 생성)` |

> **원문 보존 원칙:** `raw_text`는 띄어쓰기·숫자·단위·단서 조항("다만, ~")을 임의로 수정하거나 LLM으로 재작성하지 않습니다. UI 원문 하이라이팅의 문자 오프셋(`start`, `end`)은 항상 `raw_text` 기준으로 계산·검증합니다.

## 2. 조항 단위 청킹 규칙

1. **기본 단위 = `조` 또는 `항` 단위**
   - 고정 글자수(예: 500자)로 무조건 자르지 않습니다. 법령 문맥상 **"다만, ~의 경우에는 그러하지 아니하다"** 같은 단서·예외 조항이 떨어져 나가면 오판 원인이 됩니다.
   - 하나의 `조`가 짧으면 `조` 전체를 1개 청크로 유지합니다.
   - 하나의 `조`가 길면(권장 상한: 약 1,000~1,200자 초과) **`항` 단위**로 분할하되, 모든 `항` 청크에 `article_title`과 `section_path`를 공통 헤더로 함께 유지합니다.
2. **예외·단서·위임 조항 결합 규칙**
   - 본문 직후에 붙은 `다만, ...` / `단, ...` 단서는 **절대 다음 청크로 분리하지 않고** 같은 청크에 포함합니다.
   - `"시행령 별표 O에 따른다"`처럼 다른 조항/별표를 참조하는 경우, `raw_text`는 그대로 두고 참조 대상 `chunk_id` 또는 별표 청크를 함께 검색할 수 있도록 `related_refs` 메타데이터(선택)에 기록합니다.
3. **표 · 별표 처리 규칙**
   - 지구단위계획이나 조례의 용도지역별 건폐율·용적률·주차 기준표는 행 단위로 잘라 버리면 헤더 맥락이 사라집니다.
   - 가능하면 **작은 표는 표 전체 1개 청크**로 두고, 큰 표는 **열 헤더를 반복 포함한 행 그룹 단위**로 분할합니다.
   - `table_markdown`과 원문 텍스트(`raw_text`)를 함께 저장해 키워드 검색과 의미 검색 모두에서 잘 잡히도록 합니다.
4. **버전 · 고시일 충돌 방지 규칙**
   - 기본 검색 쿼리는 **`status = 'ACTIVE'` AND `effective_date <= 검토기준일`** 필터를 강제합니다.
   - 같은 `jurisdiction` + `doc_type` + `doc_name`에 `ACTIVE` 버전이 2개 이상 존재하면 적재 검증 단계에서 에러를 발생시킵니다.
   - **지구단위계획 vs 일반 조례/상위법 충돌:** 적용 우선순위를 문서 메타데이터(`priority_scope`)나 룰 매트릭스에 명시하고, 근거가 상충하거나 예외 여부가 불명확하면 임의 결정하지 않고 **`조건부 확인`** 상태로 반환합니다.

## 3. 건축 담당 원문 전달 체크리스트

문서를 개발 담당에게 넘길 때 아래 4가지를 함께 보내면 재작업이 크게 줄어듭니다.

- [ ] 공식 원문 파일 또는 URL (`source_url`)
- [ ] 고시일(`notice_date`) · 시행일(`effective_date`) · 개정 버전 여부 (`ACTIVE`인지 확인)
- [ ] 표/별표 중 검토에 실제로 필요한 구역·용도 행 표시
- [ ] "이 조항과 함께 봐야 하는 예외·단서·부칙" 메모 (예: 경과조치, 완화 조건, 지구단위계획 우선 적용 여부)

## 4. 엣지 케이스 대응 (개발 참고)

- **원문 텍스트 인코딩/줄바꿈 노이즈:** PDF 복사 시 단어 중간 줄바꿈·머리글/바닥글이 섞이면 하이라이트 오프셋과 키워드 매칭이 깨집니다. 적재 전 정제 규칙을 두고, 정제 결과는 원본 PDF와 표본 대조합니다.
- **검색 미스(근거 미검출):** 키워드+벡터 하이브리드 검색에서도 신뢰도 임계치 미만이면 LLM이 일반 지식으로 답변하지 못하도록 차단하고 `원문 확인 필요` 상태로 내려보냅니다.
- **LLM 응답 포맷 오류/환각 인용:** 응답의 `citation.chunk_id`가 실제 검색된 청크 목록에 없는 경우(또는 `snippet`이 `raw_text`의 부분문자열이 아닌 경우) 서버 검증기에서 거절/강등 처리합니다.
