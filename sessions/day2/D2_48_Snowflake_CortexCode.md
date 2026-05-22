# Snowflake & AWS 통합 AI 전략: Cortex Code가 연결하는 데이터와 인텔리전스

## 개요
- **발표자/기업**: 김현정 (시니어 파트너 솔루션즈 엔지니어, Snowflake)
- **주제**: Snowflake와 AWS의 전략적 파트너십을 기반으로 Cortex Code(코코)를 활용해 엔터프라이즈 AI 파이프라인을 자연어로 빠르게 구축하는 방법
- **카테고리 태그**: #데이터플랫폼 #Snowflake #CortexCode #AI에이전트 #데이터레이크하우스 #Iceberg #AmazonBedrock #엔터프라이즈AI

## 핵심 내용

- **Snowflake-AWS 전략적 파트너십**: Snowflake는 글로벌 13,000여 고객사를 보유한 AI 데이터 기업으로, 고객의 70%가 AWS 리전에서 운영 중이다. 양사는 25억 달러 규모의 전략적 협업 계약을 맺고 50여 개 서비스 간 통합을 제공하며, Snowflake는 Anthropic과의 계약을 통해 Amazon Bedrock 기반 Claude 모델을 Snowflake 내에서 직접 사용할 수 있게 지원한다. AWS 글로벌 데이터·애널리틱스 ISV 부문 3년 연속 탑 솔루션 파트너다.

- **엔터프라이즈 AI의 세 가지 차별화 가치**: (1) 편의성: AWS 마켓플레이스 원클릭 시작, S3 버킷 External Stage 직결, Glue 카탈로그와 Iceberg 테이블 연동, 컨테이너 워크로드·MCP 지원. (2) 연결성(Connected): Amazon Bedrock 최신 모델을 Snowflake 내에서 안전하게 사용하고, Cortex Agent와 Amazon Q/Agent Core를 MCP 서버 수준으로 통합. (3) 신뢰성(Trusted): 역할 기반 세분화 접근 제어, 데이터 접근부터 AI 애플리케이션까지 조직 보안 정책 일관 적용.

- **Cortex Code(코코) - 스노우플레이크 전문 AI 코딩 에이전트**: Cortex Code는 Claude·GPT 등 최신 모델 기반이지만 Snowflake 관련 베스트 프랙틱스와 최신 지식이 스킬 형태로 내장되어 있어, 구체적인 컨텍스트 없이도 전문가 수준의 데이터 파이프라인·AI 에이전트·커스텀 분석 앱을 자연어 대화만으로 빠르게 완성한다. SQL이나 코드를 모르더라도 사용 가능하며, 콘솔 UI·CLI·데스크탑 설치형(예정) 버전을 제공한다.

- **AWS-Snowflake Iceberg 레이크하우스 아키텍처**: S3(Bronze 계층)→Glue 카탈로그·Lake Formation 접근 제어→Linked Database(양사 플랫폼 간 데이터 복제 없는 카탈로그 링크)→Horizon 카탈로그(Iceberg 및 Native 테이블 통합 관리)→Dynamic Table·Notebook(Silver/Gold 계층 처리)→Data Sharing→AWS AI 서비스 연동→Cortex AI·Stream App으로 이어지는 7단계 아키텍처로, 데이터 이동 없이 양사 서비스를 하나의 플랫폼처럼 활용한다.

- **데모 - 5분 내 이커머스 인텔리전스 에이전트 구축**: S3 버킷의 Customer·Order·Product Parquet 파일 4개를 시작으로, 코코에게 Markdown 프롬프트 파일을 제공해 External Volume 생성→Linked Catalog DB→Semantic View(메트릭·디멘션 정의)→Cortex Agent 생성→쿼리 테스트를 자동 완수했다. 최종적으로 Snowflake Intelligence 화면에서 "2024년 대비 2025년 매출 추이"를 자연어로 질의하면 대시보드 시각화, 세그먼트별 비교, 인사이트 및 후속 쿼리 제안까지 제공됐다.

## 기술 스택 / AWS 서비스
- **Snowflake (Cortex Code / Cortex AI)**: AI 코딩 에이전트, Intelligence 에이전트, Semantic View, Dynamic Table
- **Amazon Bedrock**: Claude LLM 모델 (Snowflake Cortex 내부에서 활용)
- **Amazon S3**: 데이터 레이크 원본 저장소 (External Stage 연동)
- **AWS Glue**: 데이터 카탈로그 및 분류 (Iceberg 테이블 관리)
- **AWS Lake Formation**: 데이터 접근 제어
- **Apache Iceberg**: 오픈 테이블 포맷 (양사 플랫폼 간 호환)
- **Snowflake Horizon Catalog**: Iceberg 및 Native 테이블 통합 관리
- **Amazon Q / Agent Core**: Cortex Agent와 MCP 수준 연동
- **AWS Marketplace**: Snowflake 원클릭 시작점
- **Snowflake External Stage**: S3 직접 연동 저장소
- **MCP (Model Context Protocol)**: Snowflake 관련 MCP 서버 연동

## 인사이트

- **데이터를 이동시키지 않고 연결하는 것이 현대 데이터 아키텍처의 핵심이다**: Linked Database와 Iceberg 테이블 공유를 통해 S3에 있는 데이터를 복제 없이 Snowflake에서 바로 쿼리·분석할 수 있다. 데이터 파이프라인 복잡도를 줄이고 단일 데이터 소스 원칙을 유지하는 것이 대규모 엔터프라이즈 AI의 전제 조건이다.

- **도메인 지식이 내장된 AI 코딩 에이전트가 구축 속도를 혁신한다**: 범용 LLM은 Snowflake 특화 설정에서 구체적인 컨텍스트 없이는 정확도가 낮다. Cortex Code처럼 플랫폼 베스트 프랙틱스가 스킬로 내장된 에이전트는 SQL을 모르는 사용자도 수분 내에 프로덕션 수준의 파이프라인을 완성할 수 있게 한다.

- **보안·거버넌스를 설계 단계부터 내장하라**: Booking.com 사례처럼 200여 개국의 레귤레이션을 준수하는 데이터 분류·접근 통제는 AI 활용을 위한 필수 전제다. 역할 기반 세분화 정책과 일관된 거버넌스 체계를 데이터 플랫폼 레이어에서 먼저 확보해야 AI 이니셔티브를 안전하게 확장할 수 있다.

## 한 줄 요약

> Snowflake의 Cortex Code(코코)는 Snowflake 전문 지식이 내장된 AI 코딩 에이전트로, AWS S3·Glue·Iceberg와의 데이터 이동 없는 통합 위에서 자연어 대화만으로 엔터프라이즈 AI 파이프라인을 5분 내에 완성시킨다.
