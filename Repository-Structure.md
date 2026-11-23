# 저장소 구조와 관점별 작업

로컬 산출물은 main에서 공유한 단계별 폴더에 맞추고, 관점별 코드는 기존 담당 폴더에서 관리합니다.

```text
data/
  00_origin/      팀 공용 원천, CSV 분할 파일과 체크섬
  01_bronze/      01~05 관점별 원천 보존 Parquet
  02_silver/      01~05 관점별 표준화 Parquet
  03_gold/        01~05 관점별 사실·차원 Parquet
  ai_ready/       합의된 AI 활용 산출물
  quarantine/     격리 데이터가 필요한 경우 사용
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

각 관점은 `src/domains/<관점>/`, `tests/domains/<관점>/`, `docs/domains/<관점>.md`에 작업을 정리합니다. 단계 산출물은 해당 단계 바로 아래 같은 이름의 관점 폴더에 둡니다. 04번은 `data/01_bronze/04_license/`, `data/02_silver/04_license/`, `data/03_gold/04_license/`를 사용합니다. 예를 들어 04번 Gold 사실 파일은 `04_fact_license_event.parquet`입니다.

Git의 `data/00_origin/`에 원천을 팀 공용으로 한 번만 올립니다. 큰 CSV는 gzip으로 압축한 뒤 두 조각으로 나눕니다. `python src/ingestion/restore_origin.py --restore`를 실행하면 조각과 원천 SHA-256을 확인하고 같은 폴더에 CSV를 복원합니다. 담당자는 복원한 원천으로 자신의 단계별 Parquet를 로컬에 생성합니다.

관점별 작업을 통합할 때 행 단위와 키, 스키마, 데이터 값, 처리 규칙이 같은 테이블은 공용으로 하나를 유지합니다. 관점별 사실 테이블은 합의된 공통 차원을 참조합니다.

[초기 프로젝트 기획서](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/main/docs/00_project_plan.md) · [공용 작업 규칙](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/main/AGENTS.md)

## 공용 통합 경로

| 구분 | 위치 |
| --- | --- |
| 공용 Bronze | `data/01_bronze/06_integration/` |
| 공용 Silver | `data/02_silver/06_integration/` |
| 공용 Gold | `data/03_gold/dimensions/` · `data/03_gold/facts/` |
| 실행·검증 안내 | [통합 가이드](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/main/docs/domains/06_integration.md) · [공용 Gold 생성기](https://github.com/encore-ai-campus/mlo-03-p2-team2/blob/main/src/gold/build_dimensions.py) |

관점별 실행기의 공용 입력 전환 상태는 [팀 통합 작업](https://github.com/encore-ai-campus/mlo-03-p2-team2/wiki/Project-Details#팀-통합-작업)에 기록합니다.
