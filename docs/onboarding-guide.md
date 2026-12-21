# 팀원 시작 가이드 (클론 및 협업 사용 설명서)

`arch-law-rag` 저장소에 처음 합류하는 **개발 담당**과 **건축 담당**이 각자 바로 작업을 시작할 수 있도록 정리한 사용 설명서입니다.

- **저장소:** https://github.com/luckyisjelly/arch-law-rag
- **초대 수락:** https://github.com/luckyisjelly/arch-law-rag/invitations (최초 1회 **Accept invitation** 클릭)

---

## 1. 저장소 클론(내 PC로 가져오기)

### 방법 A: 터미널(Git CLI) — 개발 담당 권장
```bash
git clone https://github.com/luckyisjelly/arch-law-rag.git
cd arch-law-rag
```

클론 후 본인 커밋 작성자 정보를 설정합니다 (전역 설정이 아직 없을 경우):
```bash
git config user.name "본인 이름 또는 GitHub 아이디"
git config user.email "본인 이메일 또는 GitHub noreply 이메일"
```

### 방법 B: GitHub Desktop — CLI가 익숙하지 않은 경우
1. [GitHub Desktop](https://desktop.github.com/) 설치 및 GitHub 계정 로그인
2. `File` → `Clone Repository...` → `luckyisjelly/arch-law-rag` 선택
3. 원하는 로컬 폴더에 클론 완료

### 방법 C: GitHub 웹 화면만 사용 — 건축 담당 간편 작업
- 별도 설치 없이 브라우저에서 바로 `docs/` 폴더의 문서를 수정하거나 파일을 업로드할 수 있습니다.
- 수정 후 아래 **"Commit changes..."**에서 **`Create a new branch`**를 선택해 PR을 올리면 안전합니다.

---

## 2. 역할별 시작 순서

### 건축 담당 (Architecture Domain)

복잡한 코드 작업 없이 **공식 법령·조례 원문과 정답 기준**을 아래 순서대로 채워 주시면 됩니다.

1. **범위 확정 (`docs/README.md`)**
   - `MVP 시범 범위 확정표`의 `미정` 항목을 개발 담당과 합의해 채웁니다.
   - 예: 시범 자치구 1곳, 용도지역 1~2개, 대표 건물 용도 1~2개, 핵심 법규 5~7개, 기준 시행일.
2. **원문 수집 및 전달 체크리스트 (`docs/chunking-and-metadata.md`)**
   - 각 법령·조례·지구단위계획의 **공식 URL, 고시일, 시행일, 개정 버전(현행 여부)**을 함께 정리합니다.
   - 별표/표 중 실제로 검토에 필요한 행과 `"다만, ~"` 같은 단서·예외 조항을 메모해 둡니다.
3. **법규 수치 기준표 작성 (`docs/rule-matrix-template.md`)**
   - 건폐율·용적률·주차대수·일조권 등 각 규칙의 **필수 입력값, 산식, 기준 수치, 소수점 처리 규칙, 예외 조건**을 기입합니다.
   - Google Sheets / Excel로 작성한 뒤 CSV로 저장해 `docs/`에 올려도 괜찮습니다.
4. **15문항 검증셋 작성 (`docs/eval-set-template.json` → `docs/eval-set.json`)**
   - 템플릿 파일을 **복사**해 `docs/eval-set.json`으로 저장하고, `MOCK_` 샘플 3건을 참고해 총 15문항을 작성합니다.
     - 기본 조회 `5`문항 (`BASIC_LOOKUP`)
     - 예외·함정 `5`문항 (`TRAP_EDGE` — 누락값, 구버전 충돌, 근거 미존재 등)
     - 계산·복합 `5`문항 (`CALC_COMPOSITE`)
   - JSON 편집이 어려우면 표/문서(노션·구글시트)로 전달해도 개발 담당이 변환합니다.

**건축 담당 핵심 주의 3가지**
- 실제 값과 `MOCK_` 예시 값을 섞지 마세요. (실제 문항은 `"is_mock": false`)
- 숫자와 조항 번호는 반드시 **국가법령정보센터·관할 지자체 공식 원문** 기준으로 기입하세요.
- `"다만, ~의 경우에는 그러하지 아니하다"` 같은 단서·예외를 본문에서 분리하지 마세요.

---

### 개발 담당 (Software Engineering)

1. **초기 세팅 (진행 예정)**
   - `backend/` — Spring Boot 프로젝트, 결정적 계산 엔진, JUnit 단위 테스트
   - `docker-compose.yml` — PostgreSQL + `pgvector` 로컬 개발 DB
   - `frontend/` — 검토 입력 폼, 요약 카드, 상태 배지, 계산 근거 펼치기, 원문 하이라이팅 UI
2. **작업 시작 전 동기화**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/작업명
   ```
3. **건축 담당 데이터 수령 시 검증 포인트**
   - `law_document`의 `ACTIVE` 버전 중복 여부 및 `effective_date` 누락 확인
   - 원문 `raw_text`가 PDF 줄바꿈·머리글 노이즈 없이 보존되었는지 표본 대조
   - 15문항 검증셋 JSON 파싱 검증 및 `is_mock: false` 여부 확인
   - 공공데이터 API 연동 시 공식 문서(엔드포인트·응답 필드) 확정 전까지 `MOCK_` 어댑터로 분리

---

## 3. 간단한 2인 팀 Git 협업 규칙

MVP 단계이므로 복잡한 브랜치 전략 없이 가볍게 운영합니다.

- **브랜치 이름:**
  - 기능 개발: `feat/bcr-calculator`, `feat/hybrid-search`
  - 문서/데이터: `docs/pilot-scope`, `docs/eval-set-v1`
  - 버그 수정: `fix/highlight-offset`
  - 설정/환경: `chore/docker-pgvector`
- **커밋 메시지 접두사:**
  - `feat:` 새 기능 / `fix:` 버그 수정 / `docs:` 문서·데이터 / `test:` 테스트 / `chore:` 설정
- **작업 마무리 흐름:**
  ```bash
  git add <수정한-파일>
  git commit -m "docs: update pilot district scope"
  git push -u origin <브랜치명>
  ```
  이후 GitHub에서 **Pull Request(PR)**를 열어 서로 확인한 뒤 `main`에 머지합니다. (단순 오타나 초기 셋업 문서는 팀 합의 하에 `main`에 직접 반영 가능)

### 절대 커밋하면 안 되는 파일
- API 키, DB 비밀번호, 공공데이터 인증키가 들어간 `.env` / `application-local.yml`
- 로컬 DB 볼륨(`pgdata/`), 빌드 산출물(`build/`, `target/`, `node_modules/`)
- 위 항목들은 [.gitignore](../.gitignore)에 이미 등록되어 있으며, 커밋 전 `git status`로 한 번 더 확인합니다.

---

## 4. 자주 묻는 문제 (FAQ)

| 증상 | 해결 방법 |
| :--- | :--- |
| `git push` 시 `Permission denied` / `403` | [초대 링크](https://github.com/luckyisjelly/arch-law-rag/invitations)에서 초대를 수락했는지, 올바른 GitHub 계정으로 로그인되어 있는지 확인하세요. |
| 로컬 파일과 원격 `main` 충돌 | `git pull origin main` 실행 후 충돌 표시(`<<<<<<<`) 부분을 확인·정리하거나 상대 팀원에게 공유해 함께 해결하세요. |
| `eval-set.json` 형식이 깨짐 | 마지막 항목 뒤의 불필요한 쉼표(`,`), 따옴표 누락을 확인하거나 그대로 PR에 올려 개발 담당에게 검수를 요청하세요. |
| 한글이 터미널에서 깨져 보임 | PowerShell에서 파일 읽기/검증 시 `-Encoding UTF8` 옵션을 사용하세요. |
