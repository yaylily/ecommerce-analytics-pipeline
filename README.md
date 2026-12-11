# Olist 거래 구성과 배송·리뷰 분석

배송 예정일을 넘긴 주문의 리뷰는 어떻게 달라지고, 상품 거래액은 어느 카테고리와
판매자에 집중될까요? 브라질 이커머스 Olist의 공개 데이터로 두 질문을 분석했습니다.

## 한눈에 보기

- **배송과 리뷰.** 배송이 완료되고 예정일과 실제 배송일을 비교할 수 있으며 리뷰가 있는
  주문 95,824건에서, 지연 주문의 평균 리뷰는 2.27점으로 비지연 주문(4.29점)보다
  **2.02점 낮았습니다.** 복수 리뷰는 주문별로 먼저 평균을 내어 모든 주문에 같은 비중을
  주었습니다. 이 차이는 두 집단에서 관찰된 값입니다. [배송·리뷰 분석 결과](reports/delivery-review-analysis.md)
- **거래 집중도.** 2017년 2월부터 2018년 7월까지 배송 완료 주문상품의 거래액 중
  상위 5개 카테고리가 **39.9%**를 차지했습니다. 각 달의 상위 10개 판매자가 그달 전체
  상품 거래액에서 차지한 비중은 13.3~26.6%였습니다. [카테고리·판매자 분석 결과](reports/category-seller-analysis.md)

![배송 예정일 대비 도착 구간별 주문 평균 리뷰 점수. 1~3일 지연은 3.29점, 4~7일 지연은 2.11점](reports/figures/delivery-review-delay-severity.png)

막대는 구간별 주문 평균 리뷰 점수, 마름모는 중앙값입니다. [배송 지연 구간별 주문 수와 점수 분포](reports/delivery-review-deepening-analysis.md)

## 현재 상태

PostgreSQL·dbt로 분석 테이블을 구축하고 pandas 집계를 SQL 기준값과 대조했습니다.
거래 구성과 배송·리뷰 지표는 로컬 Streamlit 대시보드에서 탐색할 수 있습니다.
[대시보드 실행 방법](#대시보드만-실행하기) · [검증 결과](reports/dashboard-validation.md)

## 데이터 흐름

```mermaid
flowchart TD
    CSV["Olist 원천 CSV 9개"] --> LOAD["Python: 사전 점검 · transaction 적재"]
    CONTRACT["원천 파일·열 계약"] -.-> LOAD
    PROFILE["저장된 프로파일 산출물"] -.-> LOAD
    LOAD --> RAW["PostgreSQL raw: text 테이블 9개"]
    RAW --> STG["dbt staging: 타입 변환 · 계약·품질 검사"]
    STG --> AUDIT["상품·결제 주문별 선집계 → 금액 대사"]
    STG --> FACT["상품·판매자 dimension + 주문상품 fact"]
    STG --> ORDER["주문별 배송 계산 + 리뷰 선집계"]
    FACT --> TRADE["거래 mart: 구매월 × 카테고리 / 판매자"]
    ORDER --> DELIVERY["배송·리뷰 mart: 대상 주문당 1행"]
    TRADE --> TA["pandas 거래 분석"]
    DELIVERY --> BASE["pandas 배송 기본 분석"]
    DELIVERY --> DEEP["pandas 배송 심화 분석"]
    TA --> REPORT["분석 보고서 · 차트"]
    BASE --> REPORT
    DEEP --> REPORT
    TA --> EXPORT["Exporter · 집계와 SQL 검산"]
    DEEP --> EXPORT
    EXPORT --> BUNDLE["식별자 없는 집계 CSV 6개 + manifest"]
    BUNDLE --> APP["Streamlit: 파일 검증 → 필터 → KPI·차트"]
```

점선은 적재 전 검사에 사용하는 기준입니다.
거래 경로는 주문상품 단위를 유지하고, 배송·리뷰 경로는 주문 단위로 선집계합니다.
금액 대사는 별도 검증 경로입니다. Exporter는 보고서·차트를 읽지 않고 기존 분석
함수로 DB 집계를 다시 검증하며, 대시보드 실행 시에는 저장된 집계 파일만 읽습니다.

- [아키텍처와 데이터 흐름](docs/architecture.md)
- [카테고리·판매자 거래 분석 결과](reports/category-seller-analysis.md)
- [배송·리뷰 심화 분석 결과](reports/delivery-review-deepening-analysis.md)
- [Dashboard 구현·검증 결과](reports/dashboard-validation.md)
- [모델·지표 계약](docs/model-metric-contracts.md)
- [전체 재현 순서](#전체-재현-순서)

<details>
<summary>단계별 구현·검증 기록과 상세 보고서</summary>

<br>

Olist 원천 CSV 9개에서 파일 checksum·행 수·헤더, NULL, 후보키 다중도,
관계의 미연결 행과 fan-out을 집계하고 상품·결제 직접 조인의 금액 증폭을
재현했습니다. 후보키 가설, 관계 다중도와 직접 조인 증폭의 의미와 한계를
검토했으며, 원천 행이나 식별자 샘플은 결과에 포함하지 않습니다.

이후 핵심 열의 타입 변환 가능성, 주문 상태·결제 수단·리뷰 점수 분포, 날짜·시간
선후 관계와 주문 단위 상품 측·결제 측 금액 차이를 추가로 집계했습니다. 이 결과는
상태별 결측·시간 역전과 금액 대사의 의미와 한계까지 검토했습니다. 이 관찰을 근거로
모델·지표·품질 정책을 승인했지만, 고정 snapshot의 관찰값 자체를 일반적인 업무상
진리로 확대하지 않습니다.

- 구조 결과: [`reports/source-profile.md`](reports/source-profile.md)
- 값 품질 결과: [`reports/source-value-profile.md`](reports/source-value-profile.md)
- raw 적재 결과: [`reports/raw-load-reconciliation.md`](reports/raw-load-reconciliation.md)
- dbt staging 결과: [`reports/dbt-staging-validation.md`](reports/dbt-staging-validation.md)
- intermediate·audit 결과: [`reports/intermediate-audit-validation.md`](reports/intermediate-audit-validation.md)
- 거래 dimension·fact 결과: [`reports/transaction-fact-validation.md`](reports/transaction-fact-validation.md)
- 카테고리·판매자 거래 mart 결과: [`reports/trade-marts-validation.md`](reports/trade-marts-validation.md)
- 배송 지연·리뷰 mart 결과: [`reports/delivery-review-mart-validation.md`](reports/delivery-review-mart-validation.md)
- 배송 지연·리뷰 pandas 분석 결과: [`reports/delivery-review-analysis.md`](reports/delivery-review-analysis.md)
- 배송·리뷰 심화 분석 결과: [`reports/delivery-review-deepening-analysis.md`](reports/delivery-review-deepening-analysis.md)
- 카테고리·판매자 분석 기간 감사: [`reports/category-seller-coverage-audit.md`](reports/category-seller-coverage-audit.md)
- 카테고리·판매자 pandas 분석 결과: [`reports/category-seller-analysis.md`](reports/category-seller-analysis.md)
- dashboard 구현·검증 결과: [`reports/dashboard-validation.md`](reports/dashboard-validation.md)
- 모델·지표 계약: [`docs/model-metric-contracts.md`](docs/model-metric-contracts.md)
- 카테고리·판매자 분석 계약: [`docs/category-seller-analysis-contract.md`](docs/category-seller-analysis-contract.md)
- dashboard 계약: [`docs/analysis-dashboard-contract.md`](docs/analysis-dashboard-contract.md)

거래 fact·mart, 배송·리뷰, 데이터 품질 정책은 작성자가 의미와 영향을 검토한 뒤
[`docs/model-metric-contracts.md`](docs/model-metric-contracts.md)와 D-007~D-009로
승인하고 구현·검증했습니다. 승인 기록과 구현 상태는 각각 decision log와 이
단계별 검증 보고서로 구분합니다.

PostgreSQL 15의 `raw` schema에 원천 9개를 nullable `text`로 적재하고, 승인된 파일
checksum과 총 1,550,922행을 전수 대사했습니다. 합성 PostgreSQL 통합 테스트에서 CSV
BOM·줄바꿈·빈 field 처리, 재실행 시 비누적과 중간 실패 시 전체 rollback도 확인했습니다.

raw 9개와 1:1로 대응하는 dbt staging table을 만들고, 정확히 빈 문자열만 NULL로
해석했습니다. 계약한 숫자·timestamp 변환을 전체 행에 적용한 뒤 행 수 보존, key,
domain, 범위와 core relationship을 검사한 55개 data test가 모두 통과했습니다.

주문상품·결제·리뷰를 주문 단위로 먼저 집계하고, 전체 주문 기준 금액 대사와 배송
timing·chronology flag를 구현했습니다. 원천 count·금액·점수 합과 주문 key를 대사하고,
상품×결제와 복수 리뷰의 직접 조인 중복을 합성 fixture로 재현한 뒤 선집계 구조에서
해결됨을 확인했습니다. 결과의 의미와 한계를 검토했으며, 차이를 오류로 단정하거나
허용 tolerance를 임의로 만들지 않았습니다.

상품과 판매자 dimension, 전체 상태를 보존하는 주문상품 fact를 구현했습니다. 원문
카테고리 누락과 번역 누락을 구분하고, 원천 주문상품의 복합 key·행 수·금액을 fact와
행별·전체 합계로 대사했습니다. missing category는 승인한 `__missing_source__` 내부
key와 충돌 방지 test로 보존합니다.

배송 완료 주문상품을 구매월×카테고리와 구매월×판매자 단위로 집계한 두 거래 mart를
구현했습니다. 가산 금액·주문상품 행 수는 delivered fact 전체와, 그룹별 연결 주문 수는
월×주문×카테고리 또는 판매자 조합 수와 각각 대사했습니다. missing·unmapped 카테고리도
제거하지 않았습니다.

배송 완료이면서 실제·예정 배송일을 비교할 수 있고 리뷰가 있는 주문을 1건당 1행으로
만든 배송·리뷰 mart를 구현했습니다. 복수 리뷰를 주문별로 선집계해 주문을 동일 가중하고,
달력 날짜 기준 지연 상태와 chronology flag를 보존했습니다. Delivered 96,478건에서 날짜
비교 불가 8건과 리뷰가 없는 비교 가능 주문 646건을 대사해 최종 95,824건을 확인했습니다.
pandas 분석·차트와 비개발자용 최종 결과물의 입력으로 사용했습니다.

검증된 배송·리뷰 mart 한 개만 pandas로 읽어 SQL 기준 집계와 주문 수·리뷰 수·점수
합계·그룹별 평균을 같은 read-only snapshot에서 대사했습니다. 최종 95,824건 중 지연은
6.66%였고, 주문 동일가중 평균 리뷰 점수는 지연 2.27점과 비지연 4.29점으로 2.02점
낮게 관찰됐습니다. 이 값은 인과 효과가 아닌 final cohort 내부의 기술통계입니다.
재현 가능한 분석 스크립트 1개, 핵심 차트 2개와 비개발자용 결과 보고서 1개를
생성하고 고정 snapshot 수치와 산출물 재현을 검사했습니다.

선택 확장으로 원천 coverage 경계를 감사해 2017년 2월~2018년 7월을 주 분석 기간으로
승인하고, 검증된 category·seller mart를 pandas로 각각 읽어 월별 가산 지표를 다시
대사했습니다. 두 mart를 직접 join하지 않고 고정 Top 5 카테고리 구성과 월별 판매자
Top 1·Top 10·상위 10% 집중도를 계산했습니다. 고정 Top 5는 기간 상품 거래액의
39.9%를 차지했고, 판매자 Top 10 월별 비중은 13.3%~26.6%였습니다. 누락·번역 미연결
category를 `Other`와 mapping 상태 대사에 보존하고 판매자 식별자·위치 상세는 공개
산출물에서 제외했습니다. 분석 스크립트 1개, 차트 3개와 결과 보고서 1개를 생성했고,
SQL 기준 집계·합성 fixture·산출물 재현을 검사하고 결과 의미와 공개 경계를
검토했습니다.

배송 지연 주문을 예정일 대비 1~3일·4~7일·8~14일·15일 이상으로 나누고, 구매월별
지연률과 지연·비지연 주문의 평균 리뷰 점수 차이가 특정 시점에만 나타나는지
확인했습니다. 전체 95,824건과 시간 순서 역전 제외 94,458건을 함께 비교했지만,
관찰 관계를 인과 효과로 확대하지 않았습니다.

선택 확장 dashboard는 기존 두 분석의 검산을 다시 실행한 뒤 식별자가 없는 CSV 6개와
manifest를 생성합니다. app은 DB·원천 CSV·credential에 연결하지 않고 이 고정 집계만
읽으며, 시작·종료 월과 표시 그룹을 바꿔도 승인된 분모에서 KPI를 다시 계산합니다.
checksum·schema·key·합계가 다르면 화면을 열지 않고, exporter build→check, 전체 dbt
265개 node와 PostgreSQL 연동 Python 테스트 88개를 통과했습니다.

`shipping_limit_date`의 이상치 처리와 금액 차이 허용 범위는 모델·지표 계약의
`[UNRESOLVED]` 항목이며, 해당 값과 차이를 보존합니다.

</details>

## 해결하려는 문제

Olist에서 주문 한 건에는 여러 주문상품·결제·리뷰가 연결될 수 있습니다. 이
테이블들을 그대로 조인하면 주문 수와 금액이 중복 집계될 수 있습니다.

이 프로젝트는 다음 순서로 이 문제를 해결합니다.

1. 각 원천과 모델에서 한 행이 무엇을 의미하는지 정의
2. 1:N 관계와 중복 가능성을 실제 데이터로 확인
3. 목표 단위로 먼저 집계한 뒤 테이블 결합
4. 원천·중간 모델·최종 분석 테이블의 건수와 금액 검산
5. 잘못된 데이터와 조인을 자동 테스트로 탐지

## 핵심 질문

1. 카테고리·판매자별 거래 특성을 반복 분석할 수 있도록 fan-out 없이 재사용 가능한
   월별 mart를 어떻게 설계할 것인가?
2. 약속한 배송일을 넘긴 주문과 리뷰 점수 사이에는 어떤 관계가 있는가?

구체적인 지표 공식, 포함할 주문 상태, 기준 날짜와 review 처리 방식은 승인된
model/metric contract를 따릅니다. 관찰 데이터의 관계를 인과 효과로 표현하지 않습니다.

## 분석 전달 범위

PostgreSQL과 dbt로 검산된 mart를 만든 뒤 pandas는 dbt 변환을 다시 구현하지 않고
최종 mart의 검증·집계·시각화에만 사용했습니다. core에서는 배송 지연·리뷰 분석
스크립트 1개, 차트 2개와 결과 보고서 1개를 만들었습니다.

승인된 선택 확장에서는 category·seller mart의 coverage를 먼저 감사한 뒤 고정 Top 5
카테고리 구성과 익명 판매자군 집중도를 분석했습니다. 별도 스크립트 1개, 차트 3개와
결과 보고서 1개를 만들고 SQL 기준 집계와 pandas 결과를 대사했습니다.

검증된 집계만 읽는 Streamlit app은 거래 구성과 배송·리뷰 두 탭을 제공합니다. 거래
기간, 고정 Top 5+Other와 익명 판매자 집중도 계열을 선택할 수 있고, 배송 구간 전체
요약과 선택 기간의 지연률·리뷰 평균 차이를 함께 확인할 수 있습니다. 기간 KPI는 월별
평균의 평균이 아니라 주문 수와 점수 합에서 다시 계산하며, 기존 분석에 없는 지표를
새로 정의하지 않습니다.

![고정 Top 5 카테고리와 Other의 월별 구성](reports/figures/category-seller-category-mix.png)

![판매자 Top 1·Top 10·상위 10% 월별 집중도](reports/figures/category-seller-concentration.png)

![배송 지연 여부별 주문 평균 리뷰 점수](reports/figures/delivery-review-average-score.png)

## 기술 구성

- Core: SQL · PostgreSQL · dbt Core (`dbt-postgres`)
- Analysis: Python · pandas · matplotlib · Streamlit
- Support: Docker Compose · Git

Docker는 로컬 PostgreSQL을 재현하기 위한 보조 도구이며, 클라우드·실시간 처리와
복잡한 오케스트레이션은 이 프로젝트의 목표가 아닙니다.

## 대시보드만 실행하기

저장소에 포함된 검증 집계로 화면을 실행할 수 있습니다. Python 3.11 이상이 필요하며,
아래 명령은 Bash/Zsh 기준으로 저장소 루트에서 실행합니다.
원천 CSV·PostgreSQL·Docker·`.env`가 필요하지 않습니다.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r dashboard/requirements.txt
.venv/bin/streamlit run dashboard/app.py
```

브라우저에서 `http://localhost:8501`을 엽니다. 화면은 커밋된 집계 snapshot을 읽으며,
원천부터 집계를 다시 만들고 검증하려면 아래 전체 재현 순서를 따릅니다.

## 전체 재현 순서

요구 환경은 Python 3.11 이상(검증 환경 3.13.2), Docker와 Docker Compose v2입니다.
Olist 원천 9개를 내려받아 `data/raw/`에 두는 방법과 각 단계의 상세 설명은
[`data/README.md`](data/README.md)를 따릅니다.

아래 명령은 Bash/Zsh 기준입니다.

```bash
cp .env.example .env
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip install -r dashboard/requirements.txt

set -a
source .env
set +a

.venv/bin/python scripts/profile_source.py check \
  --data-dir data/raw \
  --contract config/olist-source-contract.json \
  --output-dir reports

docker compose up -d --wait
.venv/bin/python scripts/load_raw.py load --data-dir data/raw
.venv/bin/python scripts/load_raw.py check --data-dir data/raw

.venv/bin/dbt debug --profiles-dir .
.venv/bin/dbt build --profiles-dir . --threads 1

.venv/bin/python scripts/analyze_delivery_reviews.py check
.venv/bin/python scripts/analyze_category_seller_trade.py check
.venv/bin/python scripts/analyze_delivery_review_deepening.py check
.venv/bin/python scripts/export_dashboard_data.py check

RUN_POSTGRES_TESTS=1 PYTHONDONTWRITEBYTECODE=1 \
  .venv/bin/python -m unittest discover -s tests -v
```

최종 기대 결과는 dbt 20개 모델과 245개 data test, 총 265개 node 통과 및 Python
test 88개 통과입니다. PNG byte 비교는 같은 고정 Python·의존성·font rendering
환경에서의 재현을 확인합니다. Clean clone에서는 승인 산출물을 먼저 덮어쓰지 않도록
`check`를 실행합니다. 의도적으로 보고서·차트를 갱신할 때만 검토 후 `build`를
사용합니다. Dashboard는 별도 터미널에서 아래처럼 실행하며 runtime에는 DB나 `.env`가
필요하지 않습니다.

```bash
.venv/bin/streamlit run dashboard/app.py
```

작업을 마친 뒤 DB를 중지할 때는 named volume을 보존하는
`docker compose down`을 사용합니다.

## 다루지 않는 것

원천에 필요한 데이터가 없으므로 다음 지표를 만들지 않습니다.

- 소비자 방문 → 장바구니 → 구매 퍼널
- 광고비, ROAS와 CAC
- 재고, 품절과 재고 회전
- 원가, 이익과 순매출

`order_items.price`의 합은 회사 매출이나 이익이 아니라 상품 거래액 성격의
값으로 제한해 사용합니다.

## 데이터

- [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- License: CC BY-NC-SA 4.0
- Coverage: 2016–2018년 익명화된 주문 데이터

원본 CSV, 리뷰 원문과 행 단위 식별자는 저장소에 커밋하지 않습니다. 데이터
준비 경계는 [`data/README.md`](data/README.md)를 따릅니다.

## 개발 방식

생성형 AI는 구현 대안 탐색, 코드·테스트와 문서 초안 작성에 활용합니다. 분석
질문, 모델의 한 행 의미, 지표와 조인 정책은 작성자가 결정하며, 채택한 변경은
데이터 테스트와 원천-최종 테이블 검산으로 확인합니다.

- [Project charter](docs/project-charter.md)
- [Decision log](docs/decisions.md)
- [Repository working agreement](AGENTS.md)
