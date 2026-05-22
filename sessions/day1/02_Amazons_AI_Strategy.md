# Amazon의 AI 전략 — 아마존닷컴 실전 사례와 AWS AI 서비스 방향

## 개요
- **발표자/기업**: 이현석 (AWS 코리아 사업개발 총괄), 김기환 (AWS 코리아 기술 총괄·AI 비즈니스 리드)
- **주제**: 아마존닷컴 전 밸류체인에 AI를 실전 적용한 사례와 AWS가 제공하는 AI 서비스 전략
- **카테고리 태그**: #에이전틱AI #AIDLC #데이터 #MLOps #개발도구 #인프라 #공급망

## 핵심 내용

- **아마존의 빅벳(Big Bet) 전략**: 제프 저스 CEO 주주 서한에서 "AI는 거품이 아니며, 인류 역사상 가장 빠르게 채택되는 기술"이라 선언하고 AI에 과감히 투자한다고 밝혔다. AWS AI 관련 서비스 매출은 폭발적으로 성장 중이며, 자체 반도체 Trainium 2는 완판, Trainium 3는 대규모 수요가 확인됐다.

- **최종 고객 경험 혁신 — 에이전틱 쇼핑**: 'Help Me Decide'는 멀티턴 대화로 수천 개 리뷰·구매 이력·클릭스트림을 분석해 구매 결정을 도와 전환율 상승·반품 감소 효과를 냈다. 'Buy For Me'는 1만 개 이상 D2C 브랜드와 연계해 AI 에이전트가 외부 사이트 장바구니·체크아웃까지 자율 수행하며, Amazon Bedrock 위에서 10여 개 에이전트가 오케스트레이션된다.

- **셀러 지원 — Amelia 어시스턴트**: 단일 진입점 멀티 에이전트 구조로 매출 분석, 재고·배송 현황, GTM 어드바이저리를 통합 제공한다. 2년 미만에 버전 4회 진화(LLM 검색 → 에이전트 → 복합 쿼리 플래닝 → MCP 연계·모바일)를 거쳤으며, 신규/베테랑 셀러별 페르소나 맞춤 응답 구조를 갖춘다.

- **공급망 혁신 — Chronos & 로봇**: 시계열 수요 예측에 NLP 방식(토큰 시퀀스 인코딩)을 적용한 'Chronos' 모델로 콜드스타트·장기 불확실성 문제를 해소했다. 75만 대 물류 로봇은 NVIDIA Isaac Sim 디지털 트윈과 Isaac Lab 강화학습으로 학습 효율을 극대화한다. 트럭킹 협상 에이전트는 하루 수천 건의 스팟 계약을 자율 협상·체결한다.

- **AWS AI 서비스 방향**: 고객 공통 과제로 인프라 확장성, 비즈니스 문제 중심 모델 선택, 에이전트 개발 표준화, AI DLC 방법론, 데이터 파운데이션을 꼽았다. OpenAI와 파트너십(Bedrock에서 GPT 프론티어 모델 API 제공, Managed Agent 환경 공동 개발, Trainium 학습 협력)과 Anthropic과의 심화 파트너십(Claude 4 Trainium 학습)도 발표했다.

## 기술 스택 / AWS 서비스
- **AI/ML 플랫폼**: Amazon Bedrock, Bedrock Agent Core (런타임·게이트웨이·메모리·아이덴티티·이밸류에이션)
- **모델**: Amazon Nova (자체 LLM), Anthropic Claude (Trainium 학습), OpenAI GPT (Bedrock 통합 예정)
- **에이전트 프레임워크**: Strands (AWS 오픈소스), LangGraph/LangChain 지원
- **개발 도구**: Kiro, Amazon Q (데스크탑), AI DLC 오픈소스 방법론
- **데이터**: Amazon S3, Redshift, Knowledge Graph, RAG, RAPP (Retrieval-Augmented Action Planning)
- **인프라**: NVIDIA Isaac Sim/Lab, Trainium 2/3, Claude Platform on AWS
- **프로토콜**: MCP (Model Context Protocol)

## 인사이트

- **비즈니스 문제부터 시작하라**: AI POC의 88%가 프로덕션 전 단계에서 폐기되는 원인은 기술 중심 접근 때문이다. 아마존은 초기부터 비즈니스·테크 인력이 공동으로 고객 페인포인트를 정의하고 AI를 도구로 활용한다.

- **단일 에이전트보다 멀티 에이전트 오케스트레이션이 현실적이다**: Amelia와 Buy For Me 모두 단일 챗봇이 아닌, 역할별로 분리된 10개 내외의 에이전트를 Bedrock에서 오케스트레이션하는 구조로 복잡도와 정확도를 동시에 잡는다.

- **양질의 데이터 레이크가 AI 혁신 속도를 결정한다**: 아마존 70개 사업부 전 밸류체인 데이터를 AWS 클라우드 단일 데이터 레이크로 통합 관리하기 때문에 빠른 실험·검증이 가능하다. 데이터 준비 없이는 AI 혁신도 없다.

## 한 줄 요약
> 아마존닷컴은 쇼핑 어시스턴트부터 공급망 협상까지 전 밸류체인에 에이전틱 AI를 이미 실전 적용하고 있으며, 그 경험을 Bedrock·Agent Core·AI DLC로 패키징해 고객에게 제공하는 것이 아마존의 AI 전략이다.
