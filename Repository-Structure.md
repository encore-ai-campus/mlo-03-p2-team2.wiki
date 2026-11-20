# 저장소 구조와 관점별 작업

번호가 붙은 단계 폴더를 기준으로 로컬 산출물과 관점별 작업을 정리합니다. 이 구조는 04번 브랜치에서 사용하며, `main`의 공용 구조는 팀이 브랜치를 통합할 때 반영합니다.

```text
data/
  00_origin/       공용 원천 CSV·GeoJSON과 컬럼 설명 JSON
  01_bronze/       원천 값과 행을 보존한 데이터
  02_silver/       컬럼명·타입·값을 표준화한 데이터
  03_gold/
    dimensions/   차원 테이블
    facts/        사실 테이블
    marts/        분석 목적별 마트
  ai_ready/        합의된 AI 활용 산출물
  quarantine/      격리 데이터가 필요한 경우 사용
src/domains/       관점별 변환·검증 코드
tests/domains/     관점별 테스트
docs/domains/      관점별 설계·변환 기록
reports/           공유용 검증 결과
```

| 관점 폴더 | 분석 범위 |
| --- | --- |
| `01_inspection` | 식품위생 점검 성과 |
| `02_violation` | 위반 유형 |
| `03_repeat_inspection` | 반복 위반과 후속 검사 |
| `04_license` | 사업체 인허가 이력과 점검 당시 매칭 |
| `05_geospatial` | 지역별 점검 패턴 |

각 관점은 `src/domains/<관점>/`, `tests/domains/<관점>/`, `docs/domains/<관점>.md`에 작업을 정리합니다. 단계 산출물은 해당 단계의 관점 폴더에 둡니다. 04번을 예로 들면 `data/01_bronze/04_license/`, `data/02_silver/04_license/`, `data/03_gold/facts/04_license/`를 사용합니다.

팀은 `data/00_origin/`에서 같은 원천 버전을 사용합니다. 로컬에서 파이프라인을 실행할 때 원천은 포털에서 받은 파일명을 사용합니다. 04번 공유 파일은 `04_origin_food_inspections.csv.gz.part-001`, `04_silver_food_inspections.parquet`처럼 `04_`와 단계명을 붙입니다. 공유 파일을 복원하면 원래 경로와 이름으로 돌아갑니다. 원천과 전체 생성 데이터의 공유 위치는 코드 저장소와 별도로 관리합니다.

관점별 작업을 통합할 때 공통 차원의 키와 표준화 규칙을 먼저 합의합니다. 합의된 차원은 하나로 관리하고 관점별 사실 테이블에서 참조합니다. 팀 규칙이 정해지면 이 페이지의 경로와 명명 예시를 같이 갱신합니다.

[초기 프로젝트 기획서](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/main/docs/00_project_plan.md) · [공용 작업 규칙](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/main/AGENTS.md)
