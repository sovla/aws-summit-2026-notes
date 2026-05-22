# AWS Summit Seoul 2026 - AI Day 기조연설

## 개요
- **발표자/기업**: 윤석찬 (AWS 수석 테크 에반젤리스트), Werner Vogels (Amazon CTO), Usman Khaled (AWS Serverless Compute 총괄), 신재현·김민태 (우아한 형제들)
- **주제**: AI 시대 르네상스 개발자의 자질과 AWS AI 인프라 전반 소개
- **카테고리 태그**: #에이전틱AI #개발도구 #인프라 #데이터 #서버리스

## 핵심 내용

- **르네상스 개발자의 5가지 자질**: Werner Vogels 박사는 호기심, 시스템적 사고, 명확한 커뮤니케이션, 오너십, 폴리매스(다방면 지식)를 AI 시대 개발자가 갖춰야 할 핵심 자질로 제시했다. AI가 코드를 작성하는 시대에 개발자는 아키텍처를 설계하고 검증하는 역할로 이동해야 한다고 강조했다.

- **스펙 기반 AI 개발 (AI DLC 방법론)**: AWS는 모호한 자연어 프롬프트를 명확한 스펙으로 전환하는 개발 방법론 AI DLC(Developer Lifecycle)를 소개했다. AWS Kiro는 이를 구현한 스펙 기반 AI IDE로, 자연어 입력을 스펙 문서로 변환한 뒤 코드를 생성·배포한다. 우아한 형제들은 이 방법론으로 개발 생산성 69% 향상, 코드 생산량 2.4배 증가를 달성했다.

- **서버리스 컴퓨팅의 진화**: Lambda에 Tenant Isolation(멀티테넌트 SaaS 지원), Durable Function(최대 1년 실행), Managed Instances(EC2 기능 통합) 기능이 추가됐다. ECS ExpressMount, EKS Ultra Scale Clusters(최대 100,000 워커 노드, 800,000 NVIDIA GPU) 등 컨테이너 서비스도 대폭 강화됐다. Lambda·ECS·EKS의 추상화 경계가 수렴하는 방향으로 진화 중이다.

- **데이터 인프라 — S3 중심 통합**: S3가 객체 스토리지를 넘어 벡터, 파일, 테이블, 메타데이터를 포함하는 통합 데이터 플랫폼으로 발전했다. S3 Vector는 전용 벡터 DB 없이 유사도 검색을 지원하며 기존 대비 90% 비용 절감이 가능하다. S3 Files는 버킷을 EC2·Lambda에 직접 마운트할 수 있어 데이터 이동 없이 파일 경로로 접근할 수 있다.

- **Amazon Bedrock 모델 확장**: Anthropic Claude Opus 4.7, OpenAI GPT-5.4/5.5 등 주요 모델이 Bedrock에 통합됐다. Claude Code와 OpenAI Codex도 Bedrock 연동이 가능해졌으며, AWS DevOps 에이전트가 장애 탐지·복구를 자동화하는 새로운 프론티어 에이전트로 출시됐다.

## 기술 스택 / AWS 서비스
- **개발 도구**: AWS Kiro (스펙 기반 AI IDE), Claude Code, AWS DevOps Agent
- **컴퓨팅**: AWS Lambda (Tenant Isolation, Durable Function, Managed Instances), Amazon ECS (ExpressMount, Native Deployments), Amazon EKS (Ultra Scale Clusters — 100k 노드), AWS Fargate, AWS Graviton 4
- **스토리지**: Amazon S3, S3 Vector, S3 Files, Amazon FSx, EFS
- **데이터**: Amazon Redshift (Graviton), Apache Iceberg, Apache Parquet
- **AI/ML**: Amazon Bedrock, Anthropic Claude Opus 4.7, OpenAI GPT-5.4/5.5, Amazon Nova
- **방법론**: AI DLC, Harness Engineering, Spec-Driven Development (SDD)

## 인사이트

- **"AI가 코드를 만들면 사람은 아키텍처를 본다"**: AI 코딩 도구의 확산으로 개발자의 역할이 구현에서 설계·검증으로 이동하고 있다. 검증 부채(Verification Debt)가 새로운 기술 부채로 부상하고 있으며, 스펙 기반 개발이 이를 해결하는 현실적 방법이다.

- **하네스 엔지니어링으로 에이전트 품질 표준화**: 우아한 형제들 사례처럼, 에이전트를 잘 쓰는 팀은 단순히 좋은 모델을 쓰는 것이 아니라 조직 노하우를 에이전트 스킬로 캡슐화한다. 저비용 모델에서도 품질 차이 없이 같은 결과를 낼 수 있어 비용 대비 효과를 극대화할 수 있다.

- **데이터 이동 없이 AI를 쓰는 시대**: S3 중심의 오픈 포맷(Iceberg, Parquet) 전략은 벤더 종속 없이 AI·분석 엔진을 교체할 수 있는 유연성을 제공한다. S3 Vector·S3 Files 같은 신기능은 AI 애플리케이션 구축의 데이터 준비 비용을 대폭 낮춘다.

## 한 줄 요약
> AI가 코드를 작성하는 시대에 르네상스 개발자는 아키텍처를 설계하고, AWS는 Kiro·Bedrock·진화된 서버리스 인프라로 그 토대를 제공한다.
