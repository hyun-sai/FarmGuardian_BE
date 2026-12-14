<div align="center">

# 🌱 팜가디언 (FarmGuardian)

### 귀농인과 초보 농업인을 위한 농작물 방제 판단 지원 서비스

**이 약, 지금 내 밭에 뿌려도 될까?** 구역·병해충·약제를 고르면 4가지 체크로 바로 알려줍니다.

[![한국연구재단 이사장상](https://img.shields.io/badge/🏆_한국연구재단-이사장상-1E5AA8?style=for-the-badge)](https://www.kado.net/news/articleView.html?idxno=2086903)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

<br>

<img src="docs/images/award.jpg" height="300" alt="한국연구재단 이사장상 수상" />
&nbsp;
<img src="docs/images/team-stage.jpg" height="300" alt="최종 발표회 팀 사진" />

<sub>2026 앵커×COSS 공유대학 융합 해커톤 최종 발표회 (2026 CO-SHOW, 광주 김대중컨벤션센터)</sub>

</div>

<br>

## 🏆 수상

**2026 앵커×COSS 공유대학 융합 해커톤: 한국연구재단 이사장상**

- **팀:** 파랑새 & 뭉즈 (강원LRS공유대학 × 상명대학교 연합팀)
- **일시·장소:** 2026년 11월 18~20일, 광주 김대중컨벤션센터
- 교육부 주최 「2026 제3회 코쇼(CO-SHOW)」 행사 중 하나로, 전국 67개 대학, 106개 사업단, 1,000여 명이 참여
- 기술력과 현장 활용 가능성을 인정받음

📰 [강원도민일보: 강원LRS공유대학 연합팀 2곳, 한국연구재단이사장상 수상 (2026.11.24)](https://www.kado.net/news/articleView.html?idxno=2086903)
<br>
📰 [강원대학교: 강원LRS공유대학 2개 팀, 「앵커×COSS 공유대학 융합 해커톤」 한국연구재단이사장상 수상 (2026.11.24)](https://www.kangwon.ac.kr/ko/bbs/439/detail.do?pstSn=3294)

<p align="center"><img src="docs/images/final-stage.jpg" width="600" alt="최종 발표회 무대" /></p>

<br>

## 💬 왜 만들었나

농약은 작물·병해충마다 **등록된 약인지, 수확 며칠 전까지 써도 되는지, 몇 번까지 써도 되는지**가 다 다릅니다. 같은 계열 약을 계속 쓰면 내성이 생겨 효과도 떨어집니다. 오래 농사지은 사람은 경험으로 알지만, 귀농인과 초보 농업인은 라벨과 기준표를 일일이 찾아봐야 합니다.

팜가디언은 이 확인을 한 번에 해 줍니다.

<br>

## ✅ 4가지 체크

| | 체크 | 확인하는 것 |
|:-:|---|---|
| ① | **등록** | 이 작물·병해충에 등록된 약인가 |
| ② | **시기** | 오늘 뿌리면 언제부터 수확할 수 있나 (수확 전 사용 일수) |
| ③ | **횟수** | 이번 작기에 몇 번 썼고, 이번에 쓰면 몇 번 남나 |
| ④ | **작용기작** | 같은 계열 약을 연속으로 써서 내성 위험이 있나 |

결과는 **가능 / 주의 / 불가 / 확인 필요** 4가지로 보여 주고, 체크마다 근거를 함께 보여 줍니다. 조건에 맞는 다른 계열의 대체 약도 알려 줍니다.

<br>

## ✨ 주요 기능

| | 기능 | 설명 |
|:-:|---|---|
| 🗺️ | **내 밭 등록** | 주소로 팜맵 필지를 찾아 밭을 만들고, 방향·비율로 구역을 나눔 (PostGIS 도형 분할) |
| 🐛 | **병해충 찾기** | 증상 부위와 사진 카드로 병해충 후보를 고름 |
| ⚖️ | **방제 판정** | 4가지 체크로 사용 가능 여부와 근거, 대체 약 표시 |
| 📝 | **살포 기록** | 기록 저장·조회·취소. 기록이 다음 판정의 횟수·작용기작 계산에 반영 |
| 🌦️ | **날씨** | 구역 위치의 기상청 단기예보 |
| 📷 | **포장지 인식** | 농약 포장지 사진에서 제품 정보를 읽음 (OCR) |
| 📦 | **창고** | 가지고 있는 약 관리 |

<br>

## 🗃️ 약제·병해충 데이터

판정의 근거가 되는 참고 데이터를 정리해 JSON 12개로 만들었습니다 (기준일 2026-10-05).

| 데이터 | 규모 |
|---|---|
| 작물 | 8종 |
| 병해충 | 287종 (사진 435장, 다른 이름 31개, 발생 시기 78건) |
| 약제 사용 기준 | 11,374건 (수확 전 사용 일수, 최대 사용 횟수) |
| 유효 성분 | 226종 |
| 작용기작 계열 | 72개, 연속 사용 규칙 6개 |
| 바이러스 매개충 | 19건 |

<br>

## 👥 팀: 파랑새 & 뭉즈

<table>
<tr>
<td align="center"><a href="https://github.com/somgam6373"><img src="https://github.com/somgam6373.png" width="90" /><br><b>이준혁</b></a><br><sub>백엔드 기반, 판정, 살포 기록</sub></td>
<td align="center"><a href="https://github.com/gityhb"><img src="https://github.com/gityhb.png" width="90" /><br><b>윤혜빈</b></a><br><sub>팜맵 연동, 밭·구역</sub></td>
<td align="center"><a href="https://github.com/hyun-sai"><img src="https://github.com/hyun-sai.png" width="90" /><br><b>최현성</b></a><br><sub>DB: 약제·병해충 데이터 구축</sub></td>
</tr>
</table>

<sub>강원LRS공유대학 × 상명대학교 연합팀. 백엔드 팀원만 적었습니다.</sub>

<br>

---

# 🛠 개발 문서

## 브랜치 전략

```
main   시연·제출 기준. 항상 실행되는 상태
 └─ test   통합 브랜치. 기능을 여기에 모아 확인한다
     └─ feat/<이니셜>-<주제>   기능 작업 (예: feat/hb-parcels)
```

- 기능 작업은 `test`에서 `feat/...` 브랜치를 따서 하고, 끝나면 `test`로 PR을 만든다. 상대가 한 번 보고 머지한다.
- `test`에서 `pytest`와 `ruff check .`가 통과하면 `main`으로 머지한다.
- 버그 수정은 `fix/...`로 같은 방식으로 한다.
- `main`, `test`에는 직접 푸시하지 않는다.

## 실행

필요한 것: Python 3.13, PostgreSQL 17 + PostGIS (로컬에 직접 설치한다. docker는 쓰지 않는다)

```
python -m venv .venv
.venv\Scripts\activate              # macOS·Linux는 source .venv/bin/activate
pip install -r requirements-dev.txt
copy .env.example .env              # macOS·Linux는 cp. 아래 값을 채운다
```

`.env` 값
- `DATABASE_URL`, `TEST_DATABASE_URL`: 개발 DB와 테스트 DB. 테스트 DB 이름은 `_test`로 끝나야 한다 (없으면 DB 테스트는 skip된다).
- `CORS_ORIGINS`: 프론트 주소. 쉼표로 여러 개 (기본 `http://localhost:3000`).
- `FARMMAP_API_KEY`(공공데이터포털 팜맵), `VWORLD_API_KEY`(브이월드): 인증키. 커밋하지 않는다.
- `ANTHROPIC_API_KEY`(포장지 OCR): 선택. 없어도 앱은 뜨고 `/ocr/pesticide-labels`만 502다. 서버에서만 쓴다.

DB 만들기 (두 DB 모두, 빈 DB에서 한 번)

```
psql -d farmguardian -f schema.sql
psql -d farmguardian_test -f schema.sql
python -m app.seed_demo --dev-user    # 개발용 사용자 dev (id 1). 프론트가 X-User-Id로 쓴다
```

- DB는 먼저 만들어 둔다 (`createdb` 또는 DB 도구). 한글 Windows는 `psql` 전에 `set PGCLIENTENCODING=UTF8`을 한다.
- `schema.sql`을 바꾸면 마이그레이션 도구가 없으므로 테이블을 지우고 다시 적용한다.

서버·테스트·린트

```
uvicorn app.main:app --reload     # http://localhost:8000 (API 문서는 /docs)
pytest                            # 실제 PostGIS 테스트 DB가 필요하다
ruff check .
```

## 체험 계정 (시연용)

아이디 `test1`, 비밀번호 `test1`. 밭 2개, 구역 6개, 살포 기록, 창고가 들어 있고, 탈퇴와 밭 삭제는 막혀 있다.

```
python -m app.seed_demo --demo    # 처음 상태로 되돌린다. 이 계정의 기존 데이터는 지워진다
```

## 배포 (Vercel)

레포를 Vercel 프로젝트로 가져오면 `app/main.py`를 자동으로 찾는다. 지역(서울)은 `vercel.json`, Python 버전은 `.python-version`에 있다.

- 환경변수: `DATABASE_URL`, `CORS_ORIGINS`(프론트 배포 주소), `FARMMAP_API_KEY`, `VWORLD_API_KEY`, `ANTHROPIC_API_KEY`
- `DATABASE_URL`은 Supabase transaction 풀러(6543 포트) 주소를 `postgresql+psycopg://`로 시작하게 넣는다. Vercel에서는 연결을 재사용하지 않고 prepared statement를 끈다 (`app/core/db.py`).

## API 테스트 페이지

지금 구현된 API를 브라우저에서 눌러 보는 개발용 페이지다. 서버가 `/openapi.json`으로 알려 주는 구현 여부를 보고, 아직 없는 API는 「아직 구현 안 됨」으로 표시한다.

```
uvicorn app.main:app --reload     # API (8000)
cd docs\dev
python -m http.server 3000        # 페이지 (CORS가 3000을 허용한다)
```

`http://localhost:3000/api_playground.html`을 연다. `file://`로 열면 CORS 때문에 호출되지 않는다.

## 문서

`docs/dev/`에 있다.
- `팜가디언_API_명세.md`: 프론트와 맺는 API 계약. 바뀌면 안 된다.
- `팜가디언_아키텍처.md`, `팜가디언_판정_규칙.md`, `팜가디언_역할분담_일정.md`, `팜가디언_PRD_수정_제안.md`
- `날짜-주제-design.md`, `날짜-주제-plan.md`: 기능별 설계와 구현 계획
- `farmguardian_backlog_BE.xlsx`, `farmguardian_backlog_FE.xlsx`: 작업 백로그
