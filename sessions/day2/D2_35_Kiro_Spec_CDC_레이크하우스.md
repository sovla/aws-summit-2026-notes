# Kiro 스펙 모드 가속 가이드 & 서버리스 CDC 레이크하우스

## 개요
- **발표자/기업**: 최지연 (AWS KRUG, AWS 커뮤니티 빌더), 강은호 (스테이지랩스 소프트웨어 엔지니어)
- **주제**: Kiro 스펙 모드에 BDD(Cucumber)+FSD 구조를 결합한 AI 개발 가속법과, DMS·Glue·S3·Athena 기반 완전 서버리스 CDC 레이크하우스 아키텍처
- **카테고리 태그**: #개발도구 #에이전틱AI #데이터 #서버리스 #레이크하우스

## 핵심 내용

- **AI 개발 생산성이 다시 느려지는 이유**
  AI 코딩 도구는 초반에 빠르지만 프로젝트가 쌓일수록 컨텍스트 휘발·아키텍처 부재로 맥락이 파편화되고, 코드 컨벤션이 붕괴되며, 결국 쓰는 시간보다 고치는 시간이 늘어난다. 해결책은 속도가 아닌 "설계의 질서"에 있다.

- **BDD(Cucumber) + Kiro 스펙 모드로 기획-개발 싱크**
  Gherkin 문법(Given/When/Then)은 자연어이면서 규칙으로 해석 범위를 제한하며, Kiro의 Requirements·Design·Tasks 문서 구조와 1:1 맵핑된다. 태그 시스템으로 기능 단위 슬라이싱이 가능해 기획 변경 시 영향 범위를 즉각 파악할 수 있다. FSD(Feature Sliced Design)와 결합 시 기본 Next.js 대비 작업 시간 3배 단축, 정확도 97%, 개발자 직접 작업률 3%까지 개선됐다(63,000줄·17개 기능 MVP 기준).

- **완전 서버리스 CDC 레이크하우스 아키텍처 (스테이지랩스)**
  운영 DB(Aurora PostgreSQL)에서 AI 에이전트가 직접 분석 쿼리를 실행하면 CPU가 급증하는 문제를 해결하기 위해 분석 환경을 분리했다. DMS Serverless로 Write-Ahead Log를 구독해 Parquet+Gzip으로 S3에 적재하고, Glue Job(PySpark)이 매 1시간 Apache Iceberg 테이블에 머지하며, Amazon Athena로 SQL 분석을 제공한다.

- **Glue Job 핵심 최적화 전략**
  파티션 프루닝(CDC에서 날짜 범위 추출 후 Merge 조건에 추가)으로 대용량 테이블 전체 스캔을 방지하고, 테이블 특성에 따라 COW(어펜드 위주)와 MOR(업데이트 잦은 테이블) 쓰기 모드를 구분 적용했다. 또한 테이블 단위 병렬 처리와 Glue의 `OptimizeIcebergTables` 기능(Compaction·스냅샷 관리·고아 파일 삭제)으로 비용과 성능을 모두 개선했다.

- **2주 만에 구축 완료: 서버리스+IaC+코딩 에이전트의 시너지**
  서버리스는 별도 설치 없이 IaC 선언 그대로 생성되고, 코딩 에이전트가 IaC 코드 생성을 지원해 1주 연구·설계, 1주 개발·배포로 전체 시스템을 완성했다.

## 기술 스택 / AWS 서비스
- AWS Kiro (AI IDE, 스펙 모드)
- BDD / Cucumber (Gherkin 문법), FSD (Feature Sliced Design)
- AWS DMS Serverless (CDC 추출), Amazon Aurora PostgreSQL
- Amazon S3 (Parquet+Gzip), AWS Glue (PySpark ETL), Glue Data Catalog
- Apache Iceberg (오픈 테이블 포맷), Amazon Athena
- IaC (Infrastructure as Code), AI 코딩 에이전트

## 인사이트

- **스펙은 히스토리가 아니라 실행 기준의 연속성이어야 한다**: BDD 시나리오가 기획 문서이자 AI 실행 컨텍스트이자 테스트 기준이 될 때, 스펙 파편화 문제가 근본적으로 해결된다.
- **서버리스는 복잡도를 대신 가져간다**: 컴퓨팅 자원 관리 없이 선언만으로 인프라가 구성되므로, 소규모 팀도 데이터 레이크하우스 같은 복잡한 아키텍처를 빠르게 구축·운영할 수 있다.
- **AI 에이전트에게 분석을 맡기려면 별도 분석 환경이 필수다**: AI가 자율적으로 SQL을 작성·실행하는 구조에서는 운영 DB 보호를 위한 데이터 복제 레이어가 선행 조건이다.

## 한 줄 요약
> BDD+FSD로 AI 코딩의 컨텍스트 붕괴를 막고, DMS·Glue·Iceberg·Athena의 완전 서버리스 조합으로 운영 DB 부하 없이 1시간 신선도의 AI 분석 환경을 2주 만에 구축했다.
