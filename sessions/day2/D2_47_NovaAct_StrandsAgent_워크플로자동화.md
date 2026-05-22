# Nova Act & Strands Agent 실전: AI 에이전트로 개발 워크플로우 자동화하기

## 개요
- **발표자/기업**: 김예진 (솔루션즈 아키텍트, AWS), 안수진 (클라우드 서포트 엔지니어, AWS)
- **주제**: Amazon Nova Act를 활용한 브라우저 기반 QA 자동화와 Strands Agents SDK를 활용한 AI 코드 어시스턴트 및 멀티 에이전트 협업 패턴 구현
- **카테고리 태그**: #에이전틱AI #NovaAct #StrandsAgents #브라우저자동화 #QA자동화 #멀티에이전트 #개발도구 #워크플로자동화

## 핵심 내용

- **에이전트 성숙도 4단계와 현재 위치**: AI는 Follow(RPA 기반 규칙 추종)→Assist(생성형 AI 보조)→Collaborate(에이전트 협업)→Pioneer(완전 자율) 4단계로 발전하며, 현재 업계는 Assist에서 Collaborate로 빠르게 전환 중이다. MCP(도구 호출), A2A(에이전트 간 통신), Agent Capabilities 프로토콜이 표준화되면 에이전트들이 신경망처럼 연결된 '에이전트 경제'가 형성된다고 세코야 캐피탈은 2030년 조단위 시장으로 전망했다.

- **Amazon Nova Act - 브라우저 자동화의 패러다임 전환**: 기존 Selenium 방식은 셀렉터 하드코딩으로 UI 변경 시마다 스크립트를 수정해야 했다. Nova Act는 Playwright 브라우저 엔진 위에서 매 단계 스크린샷을 찍고 시각적으로 추론한 뒤 클릭·스크롤·입력을 결정하는 ReAct 패턴으로 동작한다. 셀렉터가 없어 UI 변경에 강건하고, Tool Use 기능으로 Jira API·Excel·PDF 등 브라우저 외부 도구까지 통합한 엔드-투-엔드 워크플로우 자동화가 가능하다.

- **Nova Act 데모 - AWS Pricing Calculator QA 자동화**: CSV에 정의된 입력값과 기대값을 읽어 실제 AWS 가격 계산기 페이지에서 자동으로 테스트하는 시나리오를 300줄 내외 코드로 구현했다. 자연어에 가까운 테스트 케이스 작성, Pydantic 스키마 기반 결과 추출, 모든 단계의 스크린샷·좌표·사고 과정 트레이스 기록, `act workflow deploy` 한 줄 명령으로 Agent Core 배포까지 통합 제공한다.

- **Strands Agents - 4줄 코드로 에이전트 구축**: AWS 오픈소스 에이전트 SDK로, 에이전트 임포트→도구 지정→객체 생성→자연어 요청의 4줄로 즉시 동작하는 에이전트를 만들 수 있다. 파일 읽기·쉘 실행·계산기 등 네이티브 도구 내장, MCP 서버 연동, AWS 서비스(Bedrock Knowledge Base, Guardrails 등) 기본 통합을 제공한다. Kiro 팀은 이를 활용해 기존 수개월이 걸리던 에이전틱 제품을 3~6주 만에 출시했다.

- **5가지 멀티 에이전트 협업 패턴**: Agent-as-Tool(오케스트레이터가 전문 에이전트를 도구로 호출하는 계층 구조), Swarm(공유 메모리로 에이전트 자율 병렬 협업), Graph(노드-엣지 정의로 복잡한 의사결정 흐름 관리), Workflow(순차 파이프라인), A2A(다른 벤더·프레임워크 에이전트 간 직접 통신)의 5가지 패턴을 Strands Agents로 모두 구현할 수 있으며, 데모에서는 Swarm→Agent-as-Tool→Graph→Workflow를 조합해 코드 분석·보안 수정·Lambda 배포까지 자율 완수했다.

## 기술 스택 / AWS 서비스
- **Amazon Nova Act**: 브라우저 자동화 특화 AI 에이전트 (Nova 모델 내장, Playwright 기반)
- **Strands Agents**: AWS 오픈소스 에이전트 SDK (Python)
- **Amazon Bedrock Agent Core**: 에이전트 런타임·배포 환경 (Agent Core Runtime, Browser Tool)
- **Kiro**: AWS AI IDE (Nova Act 익스텐션 제공)
- **Amazon Bedrock**: 기반 LLM 모델 (Claude 등)
- **Bedrock Knowledge Base**: RAG 통합
- **Bedrock Guardrails**: 안전 보호 장치
- **Amazon Lambda**: 멀티 에이전트 데모의 코드 배포 타겟
- **Amazon S3**: 에이전트 실행 결과·영상 저장
- **Amazon EventBridge**: 주기적 브라우저 테스트 자동화 트리거
- **MCP (Model Context Protocol)**: 에이전트-도구 연결 표준
- **A2A Protocol**: 에이전트 간 통신 표준
- **Playwright**: 브라우저 자동화 엔진 (Nova Act 내부)

## 인사이트

- **셀렉터 하드코딩 없는 브라우저 자동화가 유지보수 비용을 혁신한다**: 기존 스크립트 기반 자동화는 UI가 조금만 바뀌어도 전체를 수정해야 했다. Nova Act의 시각적 추론 기반 접근은 웹페이지 변경에 강건하며, QA 스크립트 유지보수 비용을 대폭 줄인다.

- **에이전트를 역할별로 분리하고 패턴을 조합하면 복잡한 업무도 자율화된다**: 코드 리뷰·보안 분석·성능 분석을 각각 별도 에이전트로 분리하고, 검증·배포를 그래프 패턴으로 연결하면 단일 자연어 요청만으로 전체 개발 파이프라인을 에이전트가 자율 처리할 수 있다. 각 에이전트의 전문화가 전체 품질과 속도를 높인다.

- **개발자는 코드를 작성하는 사람에서 에이전트를 오케스트레이션하는 사람으로 진화한다**: 슈퍼 개발자의 핵심 역량은 에이전트들이 협업할 수 있는 환경을 설계하고 진두지휘하는 것이다. 개발 생산성이 수십~수백 배 늘어나는 이 시점에, 에이전트를 구축하고 활용하는 역량이 개발자의 핵심 경쟁력이 된다.

## 한 줄 요약

> Amazon Nova Act는 브라우저를 시각적으로 추론해 UI 변경에 강건한 QA 자동화를 실현하고, Strands Agents는 5가지 멀티 에이전트 협업 패턴으로 코드 분석부터 Lambda 배포까지 전 개발 워크플로우를 자율화한다.
