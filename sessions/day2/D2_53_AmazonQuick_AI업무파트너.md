# 당신의 새로운 AI 업무 파트너, Amazon Q

## 개요
- **발표자/기업**: AWS 이지현 솔루션즈 아키텍트, AWS 최정희 솔루션즈 아키텍트
- **주제**: Amazon Q Business를 활용해 기업 데이터와 시스템을 통합하고, 자연어 질문에서 실행까지 완결된 업무 자동화 워크플로우를 구현
- **카테고리 태그**: #에이전틱AI #개발도구 #데이터 #인프라 #보안

## 핵심 내용

- **업무 분절화 문제 해결**: 직원들은 CRM, 분석 플랫폼, 문서, 스프레드시트 등 여러 시스템을 전환하며 월 40시간 이상을 정보 수집에 낭비한다. Amazon Q는 모든 데이터 소스를 단일 인터페이스로 연결해 질문→인사이트→행동의 완결된 루프를 제공한다.

- **6가지 핵심 기능 통합**: Spaces(지식 허브), Agent(맞춤형 AI 어시스턴트), Research(심층 분석 레포트), QuickSight(BI 대시보드), Flow(노코드 반복업무 자동화), Automate(복잡한 다단계 프로세스 자동화)를 하나의 라이선스로 제공한다. 타 벤더에서는 이것들이 별도 제품 및 별도 라이선스로 분리되어 있다.

- **데이터 통합 방식**: 정형 데이터(데이터셋)는 S3, Redshift, Athena, Oracle, MySQL, Databricks, Snowflake 등과 마이그레이션 없이 연결하고, 비정형 데이터(사내 문서, 정책, 플레이북)는 Q Index를 통해 Knowledge Base화한다. SPICE 인메모리 엔진으로 빠른 인사이트를 제공한다.

- **Action Connector와 MCP 지원**: Salesforce, Jira, Slack 등 엔터프라이즈 앱과 통합해 티켓 생성·메시지 전송·데이터 업데이트를 직접 실행한다. MCP(Model Context Protocol)를 통해 사내 시스템도 커스텀 커넥터로 연결 가능하다.

- **엔터프라이즈 보안 및 거버넌스**: VPC 엔드포인트를 통한 프라이빗 연결, IAM Identity Center·SAML·Active Directory 연동, CloudWatch 실시간 모니터링, CloudTrail 감사 로그를 제공한다. HIPAA, PCI DSS, ISO 27001 준수하며 고객 데이터는 AWS 리전을 벗어나지 않고 모델 훈련에 사용되지 않는다.

## 기술 스택 / AWS 서비스
- **Amazon Q Business** (Spaces, Agent, Research, QuickSight, Flow, Automate)
- **Amazon Q Index** (비정형 데이터 인덱싱)
- **SPICE** (인메모리 분석 엔진)
- Amazon S3, Amazon Redshift, Amazon Athena
- Amazon Bedrock (Automate 워크플로우 내 AI 분석)
- Amazon CloudWatch, AWS CloudTrail
- AWS IAM Identity Center
- MCP (Model Context Protocol)
- 외부 연동: Salesforce, Jira, Slack, SAP, Outlook, Google Drive

## 인사이트

- **"소비자급 UX + 엔터프라이즈급 보안"의 결합이 핵심**: 개인 AI 도구는 사내 데이터를 모르고, 기업은 보안 이유로 외부 AI를 차단한다. Amazon Q는 이 간극을 좁히는 포지셔닝이며, 실무 도입 시 보안·거버넌스 체계를 먼저 설계해야 임원 승인을 받기 쉽다.

- **단일 지식 허브(Space) 구축이 선행 조건**: 에이전트가 아무리 강력해도 연결된 데이터가 파편화되어 있으면 답변 품질이 떨어진다. 팀별로 Space를 먼저 구성하고 정형·비정형 데이터를 통합한 뒤 에이전트를 올리는 순서가 효과적이다.

- **Flow/Automate로 "발견→실행" 루프 완성**: 분석 결과를 사람이 다시 다른 툴에서 실행하는 마찰을 제거하는 것이 핵심 가치다. Slack 알림, 대시보드 수정, S3 저장 등 후속 액션을 자동화함으로써 의사결정 속도가 실질적으로 개선된다.

## 한 줄 요약
> Amazon Q는 여러 시스템에 흩어진 기업 데이터를 하나로 연결하고, 자연어 질문에서 자동화된 실행까지 엔터프라이즈 보안 위에서 제공하는 통합 AI 업무 파트너 플랫폼이다.
