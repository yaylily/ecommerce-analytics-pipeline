# 아키텍처와 데이터 흐름

Olist 원천을 PostgreSQL의 분석 모델로 변환하고, SQL과 대사한 pandas 분석을
보고서·차트 및 Streamlit 대시보드로 전달한다. 거래 분석은 주문상품 단위를,
배송·리뷰 분석은 주문 단위를 사용한다. 데이터 의미와 예외 처리의 기준은
[모델·지표 계약](model-metric-contracts.md)에 둔다.

전체 개요는 [README의 데이터 흐름](../README.md#데이터-흐름), 실행 명령은
[전체 재현 순서](../README.md#전체-재현-순서)를 참고한다.
아래 그림은 데이터 의존성과 주요 처리 순서를 나타낸다. dbt 모델의 실행 순서는
`ref()` 의존성으로 결정되며, 독립적인 경로 사이에 고정된 실행 순서는 없다.

## 1. 원천 확인과 PostgreSQL 적재

```mermaid
flowchart TD
    CONTRACT["원천 파일·열 계약"] --> SCAN["CSV 구조·값 검사"]
    CSV["원천 CSV 9개"] --> SCAN
    SCAN --> STORED["manifest · 프로파일 보고서 저장"]
    CONTRACT --> PREFLIGHT["적재 전 검사 · 재계산한 결과와 저장 결과 비교"]
    CSV --> PREFLIGHT
    STORED --> PREFLIGHT
    PREFLIGHT --> BEGIN["Transaction 시작 · raw 테이블 구조 검사"]
    BEGIN --> COPY["TRUNCATE → 원본 CSV를 COPY하며 checksum 확인"]
    COPY --> COUNT["테이블별 행 수 대사 → commit"]
```

프로파일 생성 시 기존 원천 계약에 따라 CSV를 검사해 manifest와 보고서를 저장한다.
적재 전에는 같은 계약으로 검사를 다시 수행해 저장 결과와 대조한다.
검사를 통과하면 loader가 원본 CSV를 읽어 raw 테이블에 적재한다.

- [profile_source.py](../scripts/profile_source.py): 구조·값 분포, key, 관계,
  날짜 순서와 금액 차이를 조사한다. `check`는 현재 입력으로 계산한 결과가 저장된
  프로파일 산출물과 일치하는지 확인한다.
- [olist-source-contract.json](../config/olist-source-contract.json): 원천 파일·열 계약.
- [load_raw.py](../scripts/load_raw.py): `prepare_snapshot()`에서 사전 점검 후,
  `load_snapshot()`이 테이블 9개를 하나의 transaction에서 full refresh한다.
  Transaction 안에서 오류가 발생하면 TRUNCATE와 적재 변경을 함께 rollback한다.
- [compose.yaml](../compose.yaml): 로컬 PostgreSQL 실행 환경.

Raw는 원천을 nullable `text`로 보존한다. 빈 문자열의 NULL 해석과 숫자·날짜 변환은
staging에서 수행한다. 파일 checksum은 입력 바이트의 동일성을, DB row count는
적재 건수를 확인한다. 두 검사만으로 개별 값의 업무적 정확성까지 보장하지는 않는다.

## 2. 공통 staging 계층

Raw 9개에 대응하는 [staging 모델](../models/staging/olist)을 만든다.
`source()`로 raw를 읽고, `NULLIF(column, '')`와 명시적 cast로 타입을 정리한다.
각 원천의 행 단위를 유지하며 임의의 trim·행 삭제·중복 제거를 하지 않는다.

SQL의 cast가 실제 타입 변환을 수행한다. Model contract는 출력 열·타입을 확인하며,
data test는 행 수 보존, key, 필수값, domain, 범위와 관계를 검사한다.
숫자로 변환할 수 없는 값은 cast에서 실패하고, NULL 허용 여부는 열별 계약에 따른다.

계층 접두사는 역할을 나타낸다. `stg`는 정리된 원천, `int`는 중간 계산,
`dim`은 설명 정보, `fct`는 거래 상세, `mart`는 분석 목적에 맞춘 결과다.
정확한 grain은 이름이 아니라 각 모델의 계약과 key로 판단한다.

## 3. dbt 모델의 세 경로

### 거래 분석: 주문상품 상세에서 월별 mart로

```mermaid
flowchart TD
    P["stg_products"] --> DP["dim_products"]
    T["stg_category_translation"] --> DP
    S["stg_sellers"] --> DS["dim_sellers"]
    I["stg_order_items"] --> F["fct_order_items"]
    O["stg_orders"] --> F
    DP --> F
    DS --> F
    F --> C["mart_category_trade_monthly"]
    DP --> C
    F --> M["mart_seller_trade_monthly"]
    DS --> M
```

- [dim_products.sql](../models/marts/olist/dim_products.sql): 상품당 1행.
  원문 카테고리 누락과 번역 미연결을 구분한다.
- [dim_sellers.sql](../models/marts/olist/dim_sellers.sql): 판매자당 1행.
- [fct_order_items.sql](../models/marts/olist/fct_order_items.sql):
  `(order_id, order_item_id)`당 1행. 주문상품에 주문·상품·판매자 정보를 LEFT JOIN하고,
  모든 주문 상태와 원천 상품 금액·배송비를 보존한다.
- [카테고리 mart](../models/marts/olist/mart_category_trade_monthly.sql)와
  [판매자 mart](../models/marts/olist/mart_seller_trade_monthly.sql): 배송 완료 상품행만
  선택해 각각 구매월×카테고리, 구매월×판매자로 집계한다.

카테고리 누락·번역 미연결 그룹도 금액 대사에 포함한다. 금액·상품행 수는 가산
지표지만 distinct 주문·상품 수는 그룹 간 비가산 지표다. 한 주문이 여러 판매자나
카테고리에 속할 수 있으므로 그룹별 주문 수의 합을 전체 distinct 주문 수와 비교하지 않는다.

### 배송·리뷰 분석: 주문 단위 선집계와 분석 대상 선택

```mermaid
flowchart LR
    O["stg_orders"] --> D["int_order_delivery_timing"]
    R["stg_reviews"] --> S["int_order_review_summary"]
    D --> M["mart_delivery_review_orders"]
    S --> M
```

- [int_order_delivery_timing.sql](../models/intermediate/olist/int_order_delivery_timing.sql):
  주문당 1행. 예정일 대비 실제 배송일의 달력 날짜 차이, 지연 여부와 시간 역전 flag를 만든다.
- [int_order_review_summary.sql](../models/intermediate/olist/int_order_review_summary.sql):
  리뷰를 `GROUP BY order_id`로 모아 주문별 건수·점수 합·평균·최소·최대를 만든다.
- [mart_delivery_review_orders.sql](../models/marts/olist/mart_delivery_review_orders.sql):
  두 모델을 주문 key로 INNER JOIN하고 배송 완료·날짜 비교 가능·리뷰 보유 조건을 적용한다.
  결과는 대상 주문당 1행이며, 제외 건수는 inclusion funnel 검증으로 추적한다.

복수 리뷰를 먼저 모아 주문을 동일 가중한다. 기본 분석은 시간 역전 flag를 보존하며,
이를 제외한 비교는 심화 분석에서 별도로 수행한다. 리뷰가 있는 배송 완료 주문의
관찰 관계이며 배송 지연의 인과 효과로 해석하지 않는다.

### 금액 대사: 상품 측과 결제 측의 독립 검증 경로

```mermaid
flowchart LR
    I["stg_order_items"] --> IS["int_order_item_amount_summary"]
    P["stg_payments"] --> PS["int_order_payment_summary"]
    O["stg_orders: 전체 주문"] --> A["audit_order_amount_reconciliation"]
    IS --> A
    PS --> A
```

[상품 금액](../models/intermediate/olist/int_order_item_amount_summary.sql)과
[결제 금액](../models/intermediate/olist/int_order_payment_summary.sql)을 각각 주문별로
집계한 뒤, [audit 모델](../models/intermediate/olist/audit_order_amount_reconciliation.sql)에서
전체 주문에 LEFT JOIN한다. 한쪽만 존재하는 주문과 양쪽 금액 차이를 보존한다.

Audit는 주문당 1행인 검증 모델이며 거래 fact나 대시보드의 직접 입력이 아니다.
결제 금액을 상품행에 임의로 배분하지 않는다. `stg_customers`는 주문과의 관계 검사에
사용하고, `stg_geolocation`은 준비하되 최종 분석 모델에 직접 조인하지 않는다.

## 4. pandas 분석과 결과 전달

```mermaid
flowchart TD
    TM["카테고리·판매자 mart: 각각 읽기"] --> TA["거래 분석 함수"]
    DM["배송·리뷰 mart"] --> BASE["배송 기본 분석 · 지연 여부"]
    DM --> DEEP["배송 심화 분석 · 지연 구간과 구매월"]
    TA --> REPORT["Markdown 보고서 · PNG 차트"]
    BASE --> REPORT
    DEEP --> REPORT
    TA --> EX["Exporter · 분석 함수를 재실행해 집계·검산"]
    DEEP --> EX
    EX --> BUNDLE["집계 CSV 6개 + manifest.json"]
    BUNDLE --> LIB["lib.py: 입력 파일 검증"]
    LIB --> VIEW["views.py: 필터 · KPI · 표·차트"]
```

분석 함수의 공통 흐름은 `DB snapshot 읽기 → 입력 검증 → 집계 → SQL 대사 →
고정 snapshot 검사`다. Python 집계와 SQL 기준값은 각 분석의 같은 read-only snapshot에서
확보한 입력을 기준으로 비교한다.

- [analyze_category_seller_trade.py](../scripts/analyze_category_seller_trade.py):
  거래 mart 두 개를 직접 조인하지 않고 개별 검증·집계한다. 분석 기간과 고정 Top 5,
  판매자 집중도 정의는 [거래 분석 계약](category-seller-analysis-contract.md)을 따른다.
- [analyze_delivery_reviews.py](../scripts/analyze_delivery_reviews.py): 지연 여부별 비교.
- [analyze_delivery_review_deepening.py](../scripts/analyze_delivery_review_deepening.py):
  지연 강도·구매월·시간 역전 제외 비교. [심화 분석 계약](delivery-review-deepening-contract.md)을 따른다.

### Exporter: 화면용 파일의 생성 경계

[export_dashboard_data.py](../scripts/export_dashboard_data.py)의 `load_verified_results()`는
거래·배송 심화 분석의 load·validate·summarize·reconcile 함수를 다시 호출한다.
보고서 숫자를 파싱하거나 PNG를 화면 입력으로 사용하지 않는다.
`public_rows()`가 식별자 없는 공개 집계를 선택하고, `build_bundle()`이 검증한 묶음을 저장한다.
`check_bundle()`은 다시 생성한 결과와 저장 파일의 byte-identical 여부를 확인한다.

| 집계 파일 | 한 행의 단위·내용 |
| --- | --- |
| `trade_monthly_overview.csv` | 구매월별 거래 개요 |
| `category_mix.csv` | 구매월×고정 Top 5 또는 Other |
| `seller_concentration.csv` | 구매월별 익명 판매자 집중도 |
| `delivery_timing_summary.csv` | 전체 분석 대상의 배송 구간 |
| `delivery_monthly.csv` | 승인 기간의 구매월별 배송·리뷰 집계 |
| `delivery_sensitivity.csv` | 시간 역전 포함·제외 집단 |

[manifest.json](../dashboard/data/manifest.json)은 파일별 checksum·byte 수·행 수·키 범위와
schema version을 기록한다. 정확한 열·필터 계약은 [대시보드 계약](analysis-dashboard-contract.md)을 따른다.

### Streamlit: 저장된 집계를 탐색하는 실행 경계

[app.py](../dashboard/app.py)가 [lib.py](../dashboard/lib.py)의 `load_dashboard_data()`를 호출해
파일 checksum·schema·key·값 범위·파일 간 합계를 검증한다. 실패하면 화면 계산을 중단한다.
통과하면 [views.py](../dashboard/views.py)가 거래 구성과 배송·리뷰 탭을 표시한다.

기간 변경 시 금액·건수를 합하고, 지연률·리뷰 평균은 분자·분모로 다시 계산한다.
활동 판매자 수는 마지막 선택 월의 값이다. 전체 배송 구간과 시간 역전 포함·제외 집계에는
월 key가 없어 기간 필터를 적용하지 않는다. 월별 파일을 사용하는 영역만 기간을 재집계한다.

대시보드 runtime은 저장된 CSV·manifest만 읽으며 PostgreSQL·원천 CSV·credential에
접근하지 않는다. 원천 변경을 반영하려면 raw 적재, dbt 변환·검증과 exporter 갱신이
필요하다. 화면 새로고침은 전체 파이프라인 실행을 대신하지 않는다.

## 5. 단계별 검증 경계

| 경계 | 검증 대상 | 구현·근거 |
| --- | --- | --- |
| CSV → raw | 계약·checksum·행 수, 재실행과 rollback | [loader 테스트](../tests/test_load_raw.py), [통합 테스트](../tests/test_load_raw_integration.py), [적재 보고서](../reports/raw-load-reconciliation.md) |
| raw → staging | 타입·key·필수값·domain·관계·행 수 | [staging YAML](../models/staging/olist/_olist__models.yml), [검증 보고서](../reports/dbt-staging-validation.md) |
| staging → 모델·mart | grain·행 증폭·행별 값·합계·제외 건수 | [dbt SQL 테스트](../dbt_tests/), [배송 주문 포함·제외 건수 대사 SQL](../dbt_tests/assert_delivery_review_funnel_reconciles.sql), [intermediate 보고서](../reports/intermediate-audit-validation.md), [거래 mart 보고서](../reports/trade-marts-validation.md), [배송 mart 보고서](../reports/delivery-review-mart-validation.md) |
| mart → pandas | 입력 계약·집계 단위·SQL 대사·산출물 재현 | [거래 분석 테스트](../tests/test_analyze_category_seller_trade.py), [배송 심화 테스트](../tests/test_analyze_delivery_review_deepening.py) |
| 집계 파일 → 화면 | 묶음 무결성·필터·분모·KPI·화면 렌더링 | [exporter 테스트](../tests/test_export_dashboard_data.py), [loader·계산 테스트](../tests/test_dashboard_lib.py), [AppTest](../tests/test_dashboard_app.py), [대시보드 보고서](../reports/dashboard-validation.md) |

전체 합계의 일치만으로 행별 정확성을 판단하지 않는다. Key와 행별 비교, 합계 대사,
잘못된 조인·손상된 입력을 넣는 합성 테스트를 함께 사용한다. 검증 결과는 고정 Olist
snapshot과 선언한 계약에 대한 근거이며, 원천에 없는 업무 사실이나 인과 효과를 증명하지 않는다.
