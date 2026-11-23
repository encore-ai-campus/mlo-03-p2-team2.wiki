# 프로젝트 상세

2026-11-23 기준입니다. 관점별 분석 결과는 기존 보고서를 기준으로 정리했습니다. 공용 Bronze·Silver 스냅샷과 공용 Gold 생성 코드가 `main`에 반영됐습니다. 관점별 입력 경로 전환과 팀 공용 AI-Ready 학습셋 제작은 후속 단계입니다. [관점별 결과 기준](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/be744f2) · [공용 Bronze·Silver PR #11](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/11) · [Gold 생성 코드 반영](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/be9f8f1)

## 원천과 AS-IS

| 원천 · 팀 공용 스냅샷 | 실제 데이터에서 확인한 문제 | 분석에 미치는 영향 |
| --- | --- | --- |
| 식품위생 점검 · 318,627행 × 17열 | `Violations`에 코드·설명·메모가 섞여 있습니다. 03번 보고서에서 원문 공란을 90,022건 확인했습니다. 면허번호 공란 19건, `0` 840건, `9999999` 1건도 확인했습니다. | 원문 공란은 위반 미발생과 구분해야 합니다. 면허번호 예외는 사업장 연결에 영향을 줍니다. 2018-07-01 전후로 점검 절차가 달라 위반 코드 비교에는 버전이 필요합니다. |
| 사업체 인허가 · 1,212,132행 × 37열 | 동일 면허번호로 발급·갱신 이력이 여러 건이고, 유효기간이 비거나 역전된 기록이 있습니다. 04번에서 시작일 공란 2,719건, 만료일 공란 170건, 기간 역전 2,963건을 확인했습니다. | 면허번호만 합치면 점검 행이 늘어날 수 있습니다. 점검일이 기록된 기간 안에 있는지 확인하고 후보 수를 남겨야 합니다. |
| 커뮤니티 지역 경계 · 77개 Feature | 주소와 지역 경계가 별도이고 점검에는 좌표 공란·경계 밖 위치가 있습니다. 05번 로컬 검증용 점검 파일의 행 수는 공용본과 같지만 SHA-256이 달랐습니다. | 지역 배정에는 좌표계와 경계 버전이 필요합니다. 입력 해시가 다른 결과는 배치별로 구분해야 합니다. |

[시카고시 식품위생 점검](https://data.cityofchicago.org/d/4ijn-s7e5) · [사업체 인허가](https://data.cityofchicago.org/d/r5kz-chrr) · [지역 경계](https://data.cityofchicago.org/d/igwz-8jzy) · [공용 원천 매니페스트](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/metadata/source_catalog/verification/download_manifest.csv) · [03 검증](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/03_repeat_inspection.md) · [04 검증](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/04_license.md) · [05 입력 스냅샷](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/05_geospatial/README.md)

### 데이터 간 차이와 표준화

| 연결 대상 | 차이 때문에 생기는 문제 | 표준화와 검증 |
| --- | --- | --- |
| 점검 ↔ 인허가 식별자 | `License #`와 `LICENSE NUMBER`는 공통 면허번호를 담지만 컬럼명이 다릅니다. `Inspection ID`는 점검 키, `LICENSE ID`는 이력 키입니다. 점검의 `0`이나 `9999999`를 그대로 쓰면 사업장에 잘못 연결할 수 있습니다. | 면허번호는 문자열 `license_number_key`로 맞추고 예외를 `null`로 남깁니다. 점검 키와 인허가 이력 키는 각각 유지합니다. |
| 점검일 ↔ 인허가 유효기간 | 점검 `11/18/2026`은 사건이 일어난 날이고 인허가 `07/16/2025`~`07/15/2027`은 이력의 기간입니다. 면허번호만으로 붙이면 여러 발급·갱신 이력이 같은 점검에 연결돼 집계가 커질 수 있습니다. | 날짜를 `date32`로 변환하고 양끝을 포함한 기간 조건을 적용합니다. 기간 공란·역전은 후보 계산에서 제외하며, 0개·1개·복수 후보의 상태를 남깁니다. |
| 점검 결과 ↔ 인허가 상태 | `Results='Fail'`은 점검 결과이고 `LICENSE STATUS='AAI'`는 인허가 상태입니다. 두 컬럼 모두 코드처럼 정리할 수 있지만 업무 의미와 집계 분모가 다릅니다. | 점검은 `result_cd='FAIL'`, 인허가는 `recorded_status_cd='AAI'`로 각각 표준화합니다. 평가 완료 건수와 불합격률은 점검 결과만으로 집계합니다. |
| 점검 위치 ↔ 커뮤니티 경계 | 점검은 `Longitude`·`Latitude`라는 점을 저장하고 GeoJSON은 `area_numbe`로 식별하는 `MultiPolygon`을 저장합니다. 위치에 지역 번호가 직접 들어 있지 않아 숫자나 컬럼명만으로 조인할 수 없습니다. | 위치를 `[경도, 위도]`로 맞추고 합의한 경계 버전과 공간 교차를 검사합니다. 좌표 공란, 경계 밖, 여러 경계에 걸린 점검의 사유를 구분합니다. |
| 점검 헤더 ↔ 위반 상세 | 점검은 `Inspection ID`당 한 행인데 `Violations`는 한 셀에 여러 조각을 담을 수 있습니다. 위반 조각을 그대로 붙여 점검 건수를 세면 위반이 여러 개 있는 점검이 중복 계산됩니다. | 원천 순번과 조각 번호로 위반을 추적하고 코드 버전을 보존합니다. 점검 수준 지표에 결합할 때는 점검 키별로 필요한 값을 먼저 집계합니다. |
| 공용 점검본 ↔ 관점별 검증본 | 05번 검증본과 공용본은 모두 318,627행이지만 SHA-256이 다릅니다. 행 수가 같아도 상호·위반 원문·좌표 등의 값이나 순서가 같다고 판단할 수 없습니다. | 원천 매니페스트에서 해시를 확인하고, 같은 입력끼리 키·값·행 수를 대조합니다. 다른 스냅샷의 결과는 출처를 명시합니다. |

[04 컬럼 표준화](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/04_license/02_silver/README.md) · [05 공간 배정과 경계 버전](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/05_geospatial/model.md) · [02 위반 상세와 품질 대사](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/02_violation/README.md)

공용 Silver를 관점별 코드에 연결할 때도 호환 조건이 필요합니다. 예를 들어 공용 점검 `inspection_key`는 `large_string`, 기존 04번의 키는 `string`이라 초기 검증이 실패했습니다. 임시 입력에서 기존 04번 규격으로 맞춘 뒤 Gold 검사 23개를 통과했고 Fact 2개와 차원 3개의 값이 일치했습니다. 02번은 공용 Bronze의 원천 해시를 기존 코드가 읽는 `origin_sha256`에도 전달해 대조했습니다. [관점별 호환성 비교](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be9f8f1/docs/domains/06_integration.md#관점별-비교-실행)

## WBS

2026-11-20 금요일에 기록된 커밋과 PR을 작업 단위로 정리했습니다. 시간은 KST이며 오른쪽의 시간은 작업 시간 추정이 아니라 커밋 또는 병합 시각입니다.

| ID | 범위 | 수행한 작업 | 금요일 기록과 결과 |
| --- | --- | --- | --- |
| 1.0 | 공용 기반 | 원천 프로파일링, Bronze 적재, Silver 표준안, 원천 SHA-256과 단계 폴더 확정 | 09:49~10:42 [Bronze 적재](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/243ad0d) · [원천 조사](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/f88e685) · [Silver 표준안](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/a33fadf). 16:45 [공용 원천과 폴더](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/69d1105) |
| 1.1 | 01 점검 성과 | 점검 성과 단계별 처리와 성과 집계, 팀 경로 맞춤 | 16:41 [파이프라인](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/0e1cd9b), 17:44 [경로 정합](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/7080986), 17:46 [공용 브랜치 통합 기록](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/25c0e39) |
| 1.2 | 02 위반 유형 | 위반 원문 구조화, 정상·격리 대사, 스타 스키마와 분석 마트, 스냅샷 | 12:49~15:05 [Silver 표준화](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/810caa0) · [품질 대사](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/ebfd77a) · [Gold](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/ced92b1). 17:59 [PR #4](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/4) · 18:18 [PR #5](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/5) |
| 1.3 | 03 반복·재검사 | 같은 면허의 이력 연결, 재검사 기간 처리, 반복 위반·재검사 마트와 보고서 | 12:03~16:52 [기본 파이프라인](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/e1c24b3) · [30일 제한](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/5593942) · [공용 데이터 연결](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/35d2b8c). 17:19 [PR #2](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/2) |
| 1.4 | 04 인허가 | 표준화와 기간 매칭, 단계별 검증, Parquet 및 체크섬을 단계 폴더에 반영 | 12:41 [파이프라인 정리](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/4ca8b19), 16:52 [Parquet 반영](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/5e5e779), 16:58 [PR #1](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/1) |
| 1.5 | 05 지역 분석 | 지역 배정·기간별 집계, 01·02 입력 계약, 검증과 실행 문서 | 16:36 [공간 파이프라인](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/08e03e0) · [검증](https://github.com/encore-ai-campus/mlo-03-p2-team2/commit/847aa97). 17:54 [PR #3](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/3) |

11월 22일에는 02번이 공용 Bronze 재사용, 폴더 정리, 고정 위반 키와 파싱 상태 처리를 추가했습니다. 위 WBS의 11월 20일 작업과 구분합니다. [PR #6](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/6) · [PR #7](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/7) · [PR #8](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/8) · [PR #9](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/9)

## 팀 통합 작업

| 작업 | 상태 | 확인할 내용 |
| --- | --- | --- |
| 공용 Bronze·Silver 통합 | 스냅샷 배포 완료 | `06_integration`의 점검 318,627행, 인허가 1,212,132행, 지역 77행을 원천부터 Silver까지 대조했습니다. 배포 산출물 7개의 복원·체크섬은 PR #11에서 확인했습니다. |
| 관점별 입력 전환 | 비교 실행 완료 · 경로 전환 대기 | 비교용 공용 입력으로 관점별 결과를 대사했습니다. 기존 실행 경로를 공용본으로 바꾸고 02번 메타데이터와 04번 타입 호환을 적용한 뒤 재검증합니다. |
| 공용 Gold 통합 | 생성·검증 코드 반영 완료 | 기존 관점별 Gold로 공용 차원 9개와 Fact 9개를 생성합니다. `be9f8f1`에서 다시 실행해 행 단위 유일성과 참조 키를 확인했습니다. |
| Gold 중복 차원 정리 | 공용 차원 생성 완료 | 점검과 인허가에서 겹친 날짜 4,528개를 하나씩으로 통합했습니다. 공용 `dim_date`의 8,175행에는 `__unknown__` 항목이 포함됩니다. |
| 팀 공용 AI-Ready 데이터 제작 | 역할 분담 완료 · 구현 대기 | 01번 질의용 집계와 02번 특성 후보가 있습니다. 팀 학습용 정답, 예측 기준일, 입력 범위, 시간순 분할을 확정해야 합니다. |

[공용 Bronze·Silver 배포](https://github.com/encore-ai-campus/mlo-03-p2-team2/pull/11) · [Gold 재생성·검증 코드](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be9f8f1/src/gold/build_dimensions.py) · [02번 AI-Ready 특성 후보](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be9f8f1/docs/domains/02_violation/ai_ready_feature_draft.md)

## 요구사항 명세

단계별 처리 조건, 검증 파일과 결과는 README의 요구사항 표에 정리했습니다. 아래에는 관점별 설계와 구현 범위를 정할 때 보는 규칙과 시나리오를 기록합니다.

### 저장소에 반영한 작업 규칙

- 팀 공용 원천과 체크섬은 `data/00_origin/`에서 관리합니다. Bronze Parquet에 원천 값과 논리 행 순번을 보존합니다. 분석 연결에는 `inspection_key` 같은 업무 키를 사용합니다.
- Bronze·Silver·Gold 산출물은 단계별 01~05 관점 폴더에서 관리합니다. 테이블의 한 행이 무엇인지, 키가 유일한지, 저장된 체크섬이 입력과 맞는지 확인합니다.
- 컬럼명·타입·결측·코드 변환을 데이터 사전에 기록합니다. 단계별 코드와 검증 결과를 대조한 뒤, 행 단위·키·스키마·값·처리 규칙이 같은 테이블을 공용화합니다.

[공용 작업 규칙](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/AGENTS.md) · [표준화 기준과 코드표](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/data_integration_conventions.md)

### 페르소나와 예측·분석 시나리오

아래는 관점별 구현을 예측 과제로 확장하는 검토안입니다. 배정이나 우선순위 결정에는 점검 결과와 데이터가 관측된 범위를 같이 제공합니다.

| 관점 · 페르소나 | 상황과 풀어야 할 문제 | 필요한 원천과 처리 | 필요한 결과와 수용 기준 |
| --- | --- | --- | --- |
| 01 점검 성과 · 점검 배정 담당자 | 다음 점검의 불합격 위험을 비교해 점검 순서를 정합니다. | 점검 CSV의 날짜·시설 유형·위험등급·결과를 표준화하고, 기준 시점 이전의 그룹별 평가·불합격 건수를 집계합니다. | 점검 1건당 하나의 입력. 이후 평가 완료 점검의 `FAIL`을 정답 후보로 정의하고, 집계는 `불합격 건수 ÷ 평가 완료 건수`를 재현합니다. |
| 02 위반 유형 · 교육 기획자 | 다음 평가에서 어떤 위반 코드가 관측될지 살펴 교육 주제를 고릅니다. | `Violations`에서 코드와 버전을 추출합니다. 정상 조각·격리 조각을 대사하고 공란·부분 파싱·실패 상태를 남깁니다. | 과거 위반 코드를 시점 이전 입력으로 제공하고 이후 점검에서 관측한 코드를 다중 정답 후보로 둡니다. 원문 공란과 미관측은 분모 계산에서 구분합니다. |
| 03 반복·재검사 · 후속 점검 담당자 | 같은 문제가 다시 나타나거나 후속 점검이 불합격할 가능성을 판단합니다. | 점검 이력을 면허번호 기준으로 시간 정렬합니다. 코드 버전을 맞춰 다음 점검을 찾고, 재검사는 현 구현의 1~30일 범위와 유형 규칙으로 연결합니다. | 기준 점검·코드당 재관측 또는 기준 불합격 점검당 후속 결과를 기록합니다. 같은 날의 순서, 공란, 파싱 실패, 관찰 기간 부족을 명시합니다. |
| 04 인허가 · 사업장 데이터 분석가 | 점검 이전 인허가 이력을 연결해 차기 점검의 입력 정보로 사용할 수 있는지 확인합니다. | 점검과 인허가의 면허번호·날짜를 표준화합니다. 번호가 같고 시작일 ≤ 점검일 ≤ 만료일인 기록을 후보로 셉니다. | 점검 1건당 한 행과 후보 수를 보존합니다. 단일 후보만 이력을 연결하고, 학습에 사용할 경우 시점 전에 알 수 있었던 이력만 입력에 포함합니다. |
| 05 지역 분석 · 지역 운영 담당자 | 다음 달 우선적으로 살필 지역을 정하기 위해 지역별 점검 결과를 비교합니다. | 점검 좌표를 버전이 있는 지역 경계에 매핑하고, 지역·기간별 평가와 불합격 건수를 집계합니다. | 지역·완료 월 단위의 과거 집계를 입력으로 사용합니다. 미래 월의 불합격률을 정답 후보로 두며 좌표 미배정, 소표본, 부분 월 여부를 함께 제공합니다. |

팀 검토에서는 평가 완료 결과를 `PASS`, `PASS W/ CONDITIONS`, `FAIL`로 두고, 불합격률을 `FAIL ÷ 평가 완료 건수`로 계산하는 기준을 사용합니다. 기간이나 그룹을 합칠 때 분자와 분모를 각각 더합니다. 위반 관측 분모, 필수 공용 컬럼, 경계·인허가 예외와 예측 정답의 관찰 기간은 관점별 구현을 대조해 확정합니다.

## ERD와 측정값

draw.io 첫 페이지는 04번의 실제 Gold 모델이고 두 번째 페이지는 초기 공용 점검 모델 검토안입니다. 공용 Gold가 생성하는 Fact 이름과 행 단위는 README에 정리했습니다. 04번에서 `dim_date.date_key`는 점검 Fact의 점검일과 인허가 이력 Fact의 발급일을 연결합니다. 두 Fact가 면허·사업장·날짜 차원을 공유하며, 점검의 선택 인허가 ID는 후보가 하나일 때만 채웁니다. [04 Gold 모델과 검증](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/04_license/03_gold/README.md)

README의 Fact·마트 표에 각 테이블의 행 단위와 측정값을 정리했습니다. 실제 결합에서 적용할 세부 기준은 다음과 같습니다.

- **위반·후속 점검을 점검 Fact에 붙일 때** 위반 상세의 `source_row_num` × `item_sequence_num`과 점검 Fact의 `inspection_key`는 행 단위가 다릅니다. 필요한 위반 코드나 후속 점검 값을 점검 키별로 집계한 뒤 붙이고, 조인 전후 점검 키 수를 대조합니다.
- **04 차원 참조** `dim_license`는 `license_number_key`, `dim_establishment`는 `establishment_key`, `dim_date`는 `date_key`가 기본키입니다. 사업장 키는 계정번호와 사업장 번호의 조합입니다. 각 차원의 `__unknown__` 항목으로 미확정 참조를 추적합니다.
- **재관측과 지역 지표** 재관측률은 기준·후속 점검에서 비교할 수 있는 위반 코드 행을 분모로 씁니다. 지역 비교는 좌표 배정 범위와 부분 기간 여부를 함께 봅니다. 집계 범위가 다르면 분자와 분모를 각각 대조합니다.

[01 분석 리포트](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/01_inspection_proposal.md) · [02 팀원 공유 스키마](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/02_violation/team_integration_schema_draft.md) · [03 마트 정의](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/03_repeat_inspection.md) · [05 지역 지표 정의](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/05_geospatial/model.md)

## 주요 프로시저

README에 단계별 입력·출력과 실행 코드를 정리했습니다. 관점별 산출물을 재현하거나 연결할 때는 다음 예외를 확인합니다.

- **Bronze** CSV는 헤더 다음부터 논리 레코드를 셉니다. 인용부호 안에 줄바꿈이 있어도 같은 행으로 읽습니다. `source_row_num`은 원천 파일과 해시가 같은 경우에만 추적 키로 비교합니다.
- **Silver와 품질 검증** 04 실행기는 Silver 생성 후 Bronze와 Silver를 대조합니다. 결측이나 이상치가 남아 있어도 예외 사유와 전후 집계가 정확히 재현되면 해당 품질 검증은 통과할 수 있습니다.
- **Gold** 04 검증은 PK·FK와 행 보존을 확인한 뒤 Silver에서 유효기간 후보 수와 매칭 상태를 재계산합니다. 공용 Gold 생성기는 기존 관점별 Gold를 입력으로 사용합니다. 02번 위반 Fact가 분할 상태이면 복원한 뒤 참조 키를 검증해 공용 `facts/`에 생성합니다. 위반·재검사를 점검 단위 지표에 붙일 때는 필요한 값을 점검 키별로 먼저 집계합니다.
- **AI-Ready 계획** 기준일 이전에 알 수 있었던 특성과 이후 실제 결과의 관찰 구간을 분리하고 시간순으로 학습·검증 구간을 나눕니다. 팀 공용 산출물은 역할 분담을 완료했습니다.

## 수행 결과

| 관점 | 입력·처리 전 → 처리 후 | 결과 근거 |
| --- | --- | --- |
| 01 | 공용 점검 318,627건 → 평가 완료 273,488건, 전체 불합격 61,344건, 불합격률 22.43% | [01 성과 리포트](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/01_inspection_proposal.md) |
| 02 | 점검 318,627행의 위반 원문 → 후보 1,031,073조각 → 정상 1,029,281조각 + 격리 1,792조각 | [02 단계별 결과](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/02_violation/README.md) |
| 03 | 불합격 기준 점검 61,344건 → 1~30일 내 재검사 연결 54,106건. 공용 입력 적용 후 비교 가능 위반 333,856행 중 130,574행 재관측(39.1%) | [03 검증과 재검사 결과](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/03_repeat_inspection.md) |
| 04 | 점검 318,627행·인허가 1,212,132행 → 동일한 Bronze·Silver 행 수 → Gold 점검 매칭 318,627행. 후보 1개 232,383건, 후보 여러 개 1,401건, 후보 0개 84,843건 | [04 단계 검증 39개와 체크섬](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/04_license/README.md) |
| 05 | 05 로컬 비교본의 점검 318,627건 → 단일 지역 317,238건, 좌표 공란 1,065건, 경계 밖 324건 | [05 스냅샷과 배정 결과](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/05_geospatial/README.md) |

05 로컬 비교 결과의 점검 원천 SHA-256은 공용본과 다르므로 지역 배정 수치에는 해당 비교본 기준을 표시합니다.

## 시연

공용 점검 원천에서 `Inspection ID=2646979`인 실제 한 건을 추적합니다. 상호와 주소를 제외한 검증 필드만 표시합니다.

| 단계 | 실제 값 또는 후속 설계 |
| --- | --- |
| Origin | `License #=2398495`, `Inspection Date=11/18/2026`, `Results=Fail` |
| Bronze | 같은 값에 `source_row_num=4` 추가. 원천에서 행을 다시 확인할 수 있습니다. |
| Silver | `inspection_key='2646979'`, `license_number_key='2398495'`, `inspection_dtm=2026-11-18`, `result_cd='FAIL'` |
| 품질 | 점검 키·행 보존, 타입, 면허번호와 기간 매칭을 단계별 검증으로 확인합니다. |
| Gold | `candidate_count_num=1`, `match_status_cd='UNIQUE_MATCH'`, `matched_license_event_id='3031292'`. 기록 기간 `2025-07-16~2027-07-15`에 점검일이 포함됩니다. |

AI-Ready 설계에서는 이 점검 이전의 이력만 입력으로 사용하고, 해당 점검의 `FAIL`을 정답으로 분리하는 방식을 검토합니다.

04번 검증은 저장소 루트에서 실행합니다. 분할한 Bronze 인허가 파일을 복원하는 방법은 04번 실행 문서에 있습니다.

```powershell
python src/ingestion/restore_origin.py --restore
python src/domains/04_license/run_pipeline.py
python -m pytest -q tests/domains/04_license tests/test_restore_origin.py
```

시연용 HTML 보고서는 저장소에서 받아 브라우저로 열 수 있습니다. [02 위반 유형 분석 HTML](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/02_violation/violations_analysis.html) · [03 재검사와 재관측 분석 HTML](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/reports/03_repeat_inspection/inspection_analysis.html) · [04 실행 문서](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/be744f2/docs/domains/04_license.md#산출물-재현)

공용 Gold를 별도 출력 경로에서 재생성·검증하는 명령입니다.

```powershell
python src/gold/build_dimensions.py --output-dir reports/runs/06_integration/gold-check
```
