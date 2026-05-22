# 차세대 Amazon OpenSearch 서비스와 에이전틱 AI 검색

## 개요
- **발표자/기업**: 김세름, 이승철 (TAM) / AWS
- **주제**: OpenSearch의 최신 기능(성능·비용 최적화)과 에이전틱 검색 패러다임 전환(MCP·에이전틱 메모리·전문화 에이전트)
- **카테고리 태그**: #에이전틱AI #OpenSearch #벡터DB #RAG #검색 #비용최적화 #MCP #GPU가속

## 핵심 내용

- **검색의 3단계 진화 — 어휘 → 의미 → 에이전틱**: 단어 매칭(Lexical) → 벡터 기반 시맨틱 검색 → 에이전트가 직접 다단계 검색·추론을 수행하는 에이전틱 검색으로 진화하고 있다. 에이전트는 단순 쿼리가 아니라 수십 개의 연속 쿼리를 실행하며 목표 달성 시까지 추론·검색·반복 루프를 돌린다.

- **새로운 운영·비용 기능**: 클러스터 인사이트(통합 대시보드로 노드·샤드·쿼리 패턴 자동 분석)와 파생 소스(Derived Source) 기능이 도입됐다. 파생 소스는 원본 JSON 소스 필드 저장을 생략하고 인덱스 필드에서 동적 재구성해 스토리지를 최대 40%, 인덱싱·머지 속도를 약 20% 향상시킨다.

- **계층형 벡터 스토리지로 1조 개 벡터 현실화**: 1조 개 벡터를 전부 메모리에 올리는 대신 In-Memory(HNSW), 디스크 모드(압축 벡터+원본 디스크, 최대 32배 절약), S3 벡터 인덱스 세 계층을 지연 시간 요구사항에 맞게 선택할 수 있다. NVIDIA GPU 협력으로 도입한 CUVS 라이브러리는 GPU 기반 인덱스 빌드로 기존 대비 최대 10배 속도 향상, 비용 1/4 달성(10억 벡터 인덱스 1시간 이내 구축).

- **자동 시맨틱 보강(Automatic Semantic Boosting)**: 희소 벡터(Sparse Vector) 방식으로 ML 모델 직접 운영 없이 키워드에 의미 기반 가중치를 자동 부여하며 한국어 포함 15개 언어를 지원한다. 사용 시에만 과금되며 상시 운영 비용이 없다.

- **에이전틱 검색 3요소 — MCP·에이전틱 메모리·전문화 에이전트**: OpenSearch MCP 서버가 표준 MCP 프로토콜을 지원해 Strands Agent, LangChain, CrewAI 등 주요 프레임워크와 바로 연결된다. 에이전틱 메모리는 단기·장기 세션·이벤트 히스토리를 OpenSearch 내부에 저장·만료 관리하며 멀티 테넌트 구성을 지원한다. 플로우·대화형·계획-실행-반영 세 가지 전문화 에이전트를 제공한다.

## 기술 스택 / AWS 서비스

- **AWS**: Amazon OpenSearch Service (3.5), Amazon S3 (벡터 인덱스), Amazon Bedrock (LLM 연동)
- **OpenSearch**: HNSW, Exact KNN, Derived Source, Cluster Insights, Automatic Semantic Boosting, CUVS (CUDA Vector Search), MCP Server/Client, Agentic Memory, Flow/Conversational/Plan-Execute-Reflect Agent
- **협력**: NVIDIA (CUVS), Linux Foundation (오픈 거버넌스)
- **연동**: Strands Agent SDK, LangChain, CrewAI, DuckDuckGo 웹 검색

## 인사이트

1. **RAG만으로는 에이전틱 워크로드를 감당할 수 없다**: 단일 쿼리 정적 시스템에 최적화된 RAG는 멀티턴·반복 추론 루프에서 검색 품질 저하가 누적되므로, 에이전트 워크로드에 맞게 검색 레이어 자체를 에이전틱으로 재설계해야 한다.

2. **벡터 저장 비용은 계층 전략으로 해결해야 한다**: 모든 벡터를 동일한 방식으로 저장하면 비용이 폭발한다. 지연 시간 SLO에 따라 In-Memory/Disk/S3 계층을 선택하고 CUVS 가속으로 인덱스 빌드 비용을 낮추는 두 가지 레버를 함께 활용해야 한다.

3. **MCP 표준이 검색 인프라 통합의 핵심 접착제가 된다**: OpenSearch MCP 서버처럼 표준 프로토콜을 지원하면 에이전트 프레임워크 교체 없이 검색 백엔드를 바꿀 수 있어 벤더 종속을 피하고 유연한 아키텍처를 유지할 수 있다.

## 한 줄 요약

> Amazon OpenSearch가 스토리지 40% 절감·GPU 기반 벡터 인덱싱 10배 가속·MCP 기반 에이전틱 검색까지 갖추며 단순 검색 엔진에서 에이전틱 AI 시대의 핵심 인프라 플랫폼으로 진화하고 있음을 보여준 세션.
