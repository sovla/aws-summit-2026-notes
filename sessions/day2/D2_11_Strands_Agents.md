# Strands Agents와 함께 스스로 진화하는 AI 에이전트

## 개요
- **발표자/기업**: 김재삼, 박경수 (AWS 솔루션스 아키텍트)
- **주제**: AWS 오픈소스 에이전트 SDK인 Strands Agents를 활용해 스스로 도구를 만들고 프롬프트를 갱신하며 진화하는 AI 에이전트 구축 방법
- **카테고리 태그**: #에이전틱AI #StrandsAgents #멀티에이전트 #AgentCore #개발도구

## 핵심 내용

- **Strands Agents SDK 개요**
  AWS가 Apache 2.0 라이선스로 공개한 파이썬 기반 AI 에이전트 SDK다. "몇 줄의 코드로 에이전트를 만든다"는 철학 아래 모델 기반 오케스트레이션(Model-Driven)을 채택해, 개발자가 복잡한 워크플로우 그래프 없이 도구를 정의하고 목표만 주면 모델이 계획·실행·반성을 자율 수행한다. Amazon Bedrock, Agent Core, MCP와 네이티브 통합이 가능하다.

- **멀티에이전트 세 가지 패턴**
  수영(Swarm)·그래프(Graph)·워크플로우(Workflow) 패턴으로 협업 구조를 단순화한다. 수영은 리더 없이 자유형 협업이 필요할 때, 그래프는 조건 분기·승인 플로우에, 워크플로우는 ETL 같은 고정 순서 파이프라인에 적합하다. LangGraph와 달리 빠른 반복과 동적 진화가 핵심 강점이며, 엄격한 결정론적 제어가 필요하면 LangGraph가 더 나은 선택일 수 있다고 투명하게 안내한다.

- **스킬(Skill) 개념과 지식 플라이휠**
  스킬은 프롬프트·도구·가이드라인·실행 스크립트를 하나로 묶은 재사용 가능한 역량 단위로, 단일 함수인 '툴'보다 상위 개념이다. 3단계 점진적 로딩(레벨1 이름·설명 ~100토큰, 레벨2 지침 ~5,000토큰, 레벨3 실행 결과만 포함)으로 컨텍스트를 효율적으로 관리한다. 한 에이전트가 만든 스킬을 다른 에이전트가 즉시 공유·재사용하며 조직 전체의 AI 역량이 자율 축적되는 "지식 플라이휠"이 형성된다.

- **스스로 진화하는 에이전트 세 가지 패턴 (데모)**
  ① **셀프 익스텐딩(Self-Extending)**: 필요한 도구가 없으면 에이전트가 직접 코드를 생성·저장·로드해 스스로 능력을 확장한다. ② **셀프 업데이트 시스템 프롬프트**: 사용자와의 상호작용 이력을 반영해 매 요청 전 시스템 프롬프트를 자동 갱신하여 페르소나·선호를 학습한다. ③ **상호작용 기반 학습**: Amazon Bedrock Knowledge Base에 대화 이력을 저장하고, 이후 요청 시 하이브리드 시맨틱 검색으로 관련 컨텍스트를 불러와 경험이 쌓일수록 답변이 고도화된다.

- **프로덕션 배포: Amazon Bedrock Agent Core**
  완전 관리형 Agent Core 런타임을 통해 인프라 복잡성을 제거하고 프로토타입→프로덕션 전환을 단순화한다. 세션별 마이크로 VM 격리, 오토스케일링, Amazon VPC/Private Link 기반 접근 제어, 8시간 이상 장기 실행 워크로드 지원, 가드레일·자연어 정책·완전 관리형 Agent Evaluation을 통한 지속 평가가 핵심 기능이다. CLI 또는 Terraform/CDK로 배포 가능하다.

## 기술 스택 / AWS 서비스
- **AWS**: Amazon Bedrock, Amazon Bedrock Agent Core (Runtime, Memory, Identity, Gateway, Evaluation, Guardrails), Amazon Bedrock Knowledge Base, AWS Lambda, Amazon VPC, AWS Private Link
- **오픈소스**: Strands Agents SDK (Python 3.10+, Apache 2.0), MCP (Model Context Protocol), LangGraph (비교 언급)
- **배포 도구**: AWS CLI, Terraform, AWS CDK
- **연동 도구**: GitHub, Slack, Jira (MCP 서버)

## 인사이트
- **작게 시작해 플라이휠을 돌려라**: 단 몇 줄의 Strands 에이전트로 시작하고 셀프 익스텐딩 기능으로 도구를 누적한 뒤, 충분히 검증된 도구를 프로덕션 공용 툴로 승격시키는 점진적 접근이 가장 현실적이다.
- **ML 전문가 없이도 에이전트가 진화한다**: 파인튜닝이나 모델 교체 없이 동적 툴링과 셀프 업데이트 프롬프트만으로 에이전트가 도메인을 확장할 수 있어, LLM 교체 비용 없이 지속 개선이 가능하다.
- **샌드박스 격리는 선택이 아닌 필수**: 에이전트가 자율 생성한 도구는 전체 시스템에 영향을 줄 수 있으므로, 실행 환경을 반드시 샌드박스로 격리하고 Agent Core의 마이크로 VM 세션 격리를 적극 활용해야 한다.

## 한 줄 요약
> Strands Agents SDK의 셀프 익스텐딩·셀프 업데이트·상호작용 학습 세 패턴으로 에이전트가 스스로 도구를 만들고 프롬프트를 진화시키며, Amazon Bedrock Agent Core로 프로덕션 수준의 확장성과 보안을 갖춰 배포할 수 있다.
