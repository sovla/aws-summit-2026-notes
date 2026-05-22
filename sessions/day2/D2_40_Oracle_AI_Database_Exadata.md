# Oracle AI Database 26 AI on AWS — Exadata 기반 멀티클라우드 AI 데이터베이스

## 개요
- **발표자/기업**: 조경진 / 한국 오라클 (Cloud Specialist Engineer)
- **주제**: AWS에 입주한 Oracle Exadata 기반 AI 데이터베이스(Oracle AI Database 26 AI)의 핵심 기능과 멀티클라우드 통합 전략
- **카테고리 태그**: #데이터 #AI데이터베이스 #Oracle #Exadata #멀티클라우드 #RAG #벡터DB #보안 #마이그레이션

## 핵심 내용

- **Oracle AI Database on AWS 한국 GA**: 2024년 9월 Oracle-AWS 파트너십 체결 이후 글로벌 16개 리전에서 서비스가 출시되었고, 2026년 4월 한국 리전에도 GA가 완료됐다. 온프레미스 Oracle Exadata와 동일한 성능·가용성을 AWS 환경에서 전용(Dedicated) 인프라 형태로 이용할 수 있다.

- **AI for Data — 데이터베이스 엔진 내장 AI 기능**: 벡터 저장·검색(Vector Search), 자연어 SQL 조회(Select AI), RAG 파이프라인, 에이전트 개발 툴(Private Agent Factory), Select AI 에이전트, Agent Memory Core(에이전트 장기 메모리를 DB 내부에 보안 저장), MCP 서버 연동까지 약 300가지 이상의 신규 피처가 26 AI 버전에 포함됐다.

- **Converged Database로 데이터 카오스 해소**: 관계형, JSON(JSON Duality View), 그래프(Property Graph), 벡터, 공간(Spatial) 등 다양한 데이터 타입을 단일 데이터베이스 엔진에서 처리한다. 데이터 타입별 전용 DB 간 사일로를 제거해 AI가 종합적 판단을 내리는 데 필요한 통합 데이터 접근이 가능하다.

- **AI Data Gateway(Sidecar) — 락인 방지**: Amazon Redshift, Databricks, Snowflake 등 외부 데이터 소스를 Oracle AI Database가 게이트웨이 역할로 바라보면서 오라클의 AI 기능을 적용할 수 있다. 모든 데이터를 오라클로 이관하지 않아도 AI 기능을 활용할 수 있는 유연한 구조다.

- **Oracle Deep Data Security와 양자 저항 암호화**: 컬럼·로우 레벨 접근 제어(VPD 계승)로 AI 에이전트에게 권한 내 데이터만 전달해 할루시네이션 및 데이터 유출 리스크를 DB 엔진 레벨에서 차단한다. 또한 NIST 선정 양자 저항성 알고리즘을 적용해 5년 내 양자 컴퓨터 위협에 대비한 데이터 암호화를 구현했다.

## 기술 스택 / AWS 서비스

- **Oracle**: Oracle AI Database 26 AI, Oracle Exadata (Dedicated), Autonomous Database, Titan Embedding 호환 Vector Search, Select AI, Private Agent Factory, Agent Memory Core, MCP Server
- **AWS**: Oracle AI Database @AWS (Dedicated Exadata Infrastructure), AWS 멀티클라우드 연동
- **외부 연동**: Amazon Redshift, Databricks, Snowflake, SaaS 애플리케이션 (AI Data Gateway/Sidecar)
- **보안**: Oracle Deep Data Security (VPD), 양자 저항성 암호화(NIST PQC 알고리즘)

## 인사이트

1. **AI 시대 엔터프라이즈 DB의 핵심은 '데이터 접근 통제'다**: AI 에이전트가 광범위한 데이터 접근 권한을 가질수록 DB 엔진 레벨의 행·열 단위 보안이 응용 레이어 통제보다 근본적인 방어선이 된다.

2. **Converged DB는 RAG 아키텍처 단순화의 핵심 열쇠다**: 벡터·관계형·그래프 데이터를 단일 엔진에서 JOIN 없이 쿼리할 수 있다면, 멀티 DB 분산 RAG 파이프라인의 복잡성과 레이턴시를 동시에 줄일 수 있다.

3. **온프레미스 Oracle 자산을 클라우드 AI와 연결하는 가장 빠른 경로**: 이미 Oracle Exadata를 사용 중인 기업은 재아키텍처 없이 AWS 네이티브 AI 서비스와 낮은 레이턴시로 통합할 수 있어 마이그레이션 리스크를 최소화할 수 있다.

## 한 줄 요약

> Oracle AI Database 26 AI가 AWS 한국 리전에 GA된 것을 알리며, Exadata의 고성능·가용성에 벡터 검색·RAG·에이전트 메모리·양자 저항 암호화를 더해 엔터프라이즈 AI 시대의 통합 데이터 플랫폼으로 포지셔닝한 세션.
