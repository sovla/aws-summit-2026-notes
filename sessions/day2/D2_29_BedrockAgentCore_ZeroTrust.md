# Amazon Bedrock Agent Core로 AI 시대의 제로 트러스트 구현하기

## 개요
- **발표자/기업**: 이민우 (시니어 솔루션즈 아키텍트), 황재훈 (시니어 보안 전문 솔루션즈 아키텍트) / AWS
- **주제**: Amazon Bedrock Agent Core의 Identity와 Gateway 서비스를 활용해 AI 에이전트의 인증·인가·도구 연결을 안전하고 확장 가능하게 구현하는 제로 트러스트 아키텍처 소개
- **카테고리 태그**: #보안 #에이전틱AI #Bedrock #제로트러스트 #IAM #MCP #거버넌스

## 핵심 내용

- **에이전틱 AI 시대의 아이덴티티 과제**
  2028년까지 엔터프라이즈 애플리케이션의 33%가 에이전틱 AI 요소를 포함할 전망이다. 에이전트는 인간도 머신도 아닌 제3의 엔티티로, 기존 IAM 체계로는 커버하기 어렵다. 에이전트의 아이덴티티 부여, 최소 권한 원칙 준수, 라이프사이클 및 권한 감사 방법에 대한 새로운 거버넌스 체계가 필요하다.

- **Bedrock Agent Core Identity — 에이전트 인증·인가 허브**
  Agent Core Identity는 인바운드(사용자 → 에이전트)와 아웃바운드(에이전트 → 외부 도구) 인증을 모두 처리하는 중앙 허브다. 4가지 핵심 구성요소로 이루어진다: ①Identity Directory(에이전트별 고유 워크로드 ID 생성), ②Authorizer(Cognito·IAM·Okta·Entra ID·Keycloak 등 IDP 연동, IDP 애그노스틱), ③Resource Credential Provider(OAuth 클라이언트 자격증명 안전 보관), ④Token Vault(OAuth 그랜트 워크플로우 자동 조율 및 토큰 저장).

- **워크로드 액세스 토큰 — 임퍼스네이션 방지**
  사용자가 에이전트를 호출하면 Agent Core Identity가 사용자와 에이전트를 바인딩한 고유한 워크로드 액세스 토큰을 발급한다. 이 토큰은 해당 사용자를 대신할 권한을 가진 에이전트만 동작하도록 하고(임퍼스네이션 방지), 사용자가 호출한 컨텍스트 내에서만 액션이 이루어지도록 보장한다.

- **Bedrock Agent Core Gateway — N×N 도구 연결 문제 해결**
  에이전트와 도구가 늘어날수록 관리 포인트가 N×N으로 폭증하는 문제를 해결하는 통합 도구 게이트웨이다. Lambda Target(람다를 MCP처럼 자동 변환), OpenAPI Target(기존 REST API를 MCP 도구로 자동 변환), Smithy Target(AWS 네이티브 서비스 400여개 즉시 활용), MCP Server Target(기존 MCP 서버 그대로 연결) 네 가지 타겟 타입을 지원한다.

- **Search Tool — 수천 개 도구에서 최적 도구 자동 선택**
  등록된 도구가 수백~수천 개가 되면 List Tool만으로는 적합한 도구를 찾기 어렵다. Search Tool은 캐시된 도구 스키마와 사용자 인풋을 비교해 가장 적합한 상위 10개 도구를 자동으로 추천한다. 컨텍스트 토큰 절감, 지연 시간 감소, 오케스트레이션 정확도 향상의 효과를 얻을 수 있다.

## 기술 스택 / AWS 서비스

- Amazon Bedrock Agent Core (Identity, Gateway, Runtime, Memory, Observability)
- Agent Core Identity (IDP 연동, Token Vault, Credential Provider)
- Agent Core Gateway (Lambda Target, OpenAPI Target, Smithy Target, MCP Server Target)
- AWS IAM / STS (AWS 리소스 인증인가)
- Amazon Cognito (인바운드 인증 IDP 지원)
- Okta / Microsoft Entra ID / Keycloak (외부 IDP 연동)
- OAuth 2.0 (2LO / 3LO, 워크로드 액세스 토큰)
- MCP (Model Context Protocol)
- Amazon CloudWatch / AWS CloudTrail (모니터링 및 감사)
- AWS Strands SDK / CrewAI / LangGraph (에이전트 프레임워크 지원)
- AWS Lambda (서버리스 도구 타겟)
- Smithy (AWS Open Source IDL, 400+ API 스펙)
- VPC Private Link (프라이빗 인바운드·아웃바운드 통신)

## 인사이트

- **에이전트를 제3의 엔티티로 취급하는 거버넌스 체계가 필요하다**: 기존 인간 사용자용 IAM 정책이나 머신 서비스 계정 방식만으로는 에이전트의 동적 권한 위임, 사용자 바인딩, 라이프사이클 관리를 커버할 수 없다. 에이전트 전용 아이덴티티 체계(워크로드 ID, Token Vault)를 도입해야 한다.

- **기존 인프라를 재작성하지 않고 MCP화하라**: Lambda, OpenAPI 기반 REST API, 기존 MCP 서버 모두 Agent Core Gateway에 타겟으로 연결하는 것만으로 즉시 MCP 도구로 변환된다. 에이전트 확산에 따른 N×N 복잡도를 중앙 게이트웨이로 흡수하면 인증·감사·라우팅을 한 지점에서 일괄 관리할 수 있다.

- **AI 시대의 제로 트러스트는 매 호출마다 증명하는 구조**: 에이전트가 누구를 대신해서, 어떤 도구에, 어떤 권한으로 접근하는가를 매 호출마다 검증하고 감사 로그로 남기는 것이 AI 시대 제로 트러스트의 본질이다. Agent Core Identity + Gateway 조합이 이 구조를 서비스 형태로 제공한다.

## 한 줄 요약

> Amazon Bedrock Agent Core Identity와 Gateway는 에이전트의 인바운드·아웃바운드 인증, 워크로드 아이덴티티, 도구 연결을 통합 관리해 매 호출마다 권한을 검증하는 AI 시대의 제로 트러스트 아키텍처를 구현한다.
