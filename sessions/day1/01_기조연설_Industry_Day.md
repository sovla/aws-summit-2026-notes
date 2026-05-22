# AWS Summit Seoul 2026 — Industry Day 기조연설

## 개요
- **발표자/기업**: 함기호 (AWS 코리아 대표), John Felton (AWS CFO), Jason Bennett (AWS 스타트업/VC VP), 김성훈 (Upstage CEO), 김환 (CJ 올리브영 CTO)
- **주제**: AWS 20주년을 맞아 에이전틱 AI·피지컬 AI·AI DLC를 중심으로 한 산업 혁신 방향 제시
- **카테고리 태그**: #에이전틱AI #피지컬AI #AIDLC #개발도구 #인프라 #데이터 #마이그레이션

## 핵심 내용

- **AWS 20주년 & 한국 투자**: AWS는 2031년까지 한국에 7조 원 추가 투자(누적 12.6조 원)를 발표했다. 이는 단일 외국 기업 기준 한국 역대 최대 그린필드 투자로, 최대 1만 2천 개 신규 일자리와 30만 명 AI 클라우드 인재 양성을 목표로 한다.

- **에이전틱 AI의 세 갈래**: 생성형 AI → 에이전틱 AI(자율 업무 수행) → AI DLC(개발 방식 재설계) → 피지컬 AI(디지털→물리 세계 확장)로 진화 흐름을 제시했다. Kiro(AI 개발 에이전트), Amazon Q(업무 생산성), AWS Transform(레거시 마이그레이션), AWS DevOps Agent, AWS Security Agent 등 신규 서비스를 공개했다.

- **Upstage — 절차형 에이전트**: 자율형 에이전트는 개인 영역에 강하지만 기업 업무엔 재현성·설명 가능성·관리자 승인이 필요한 '절차형 에이전트'가 핵심이라고 강조했다. Upstage Studio는 문서 분류→정보 추출→재가공→리뷰 파이프라인을 노코드로 구성하며, 의료 기록 검토 시간을 20분에서 5분으로 단축한 사례를 소개했다.

- **CJ 올리브영 — 클라우드·AI 전환**: MAU 1천만, 매장 1,300개 규모에서 리프트앤시프트 대신 분기별 단계 전환 전략을 택했다. AI DLC 워크샵, Amazon Bedrock·Kiro 도입으로 개발 생산성을 끌어올렸고, 르네상스 개발자·카멜레온 역량을 강조했다.

- **Amazon Bedrock Agent Core**: 프로토타입→프로덕션 전환의 복잡성을 해소하기 위해 런타임·세션 메모리·인증·Observability를 통합 제공한다. LangChain, Crew AI 등 어떤 프레임워크·모델과도 연동 가능하며, OpenAI GPT 모델도 Bedrock을 통해 API로 제공 예정이다.

## 기술 스택 / AWS 서비스
- **AI/ML**: Amazon Bedrock, Bedrock Agent Core, Amazon Nova (자체 LLM), Trainium 2/3
- **개발 도구**: Kiro (AI 코딩 에이전트), AWS Transform / Transform Custom, AWS Security Agent, AWS DevOps Agent
- **생산성**: Amazon Q (데스크탑 AI 어시스턴트)
- **인프라·컴퓨트**: EC2 Graviton 5, AWS Lambda Durable Functions
- **데이터**: Amazon S3 Tables, Amazon MSK, Apache Iceberg 호환 오픈 데이터 아키텍처
- **파트너 모델**: Anthropic Claude, OpenAI GPT (Bedrock 통합 예정)
- **기타**: AWS PrivateLink, SageMaker, RAG 파이프라인

## 인사이트

- **AI 도입은 도구가 아니라 워크플로우 재설계다**: CJ 올리브영과 Upstage 사례 모두, AI 툴 도입 자체보다 일하는 방식과 조직 프로세스를 함께 바꿔야 실질적인 생산성 향상이 따른다는 점을 실증했다.

- **절차형과 자율형 에이전트를 구분해 적재적소에 배치하라**: 개인 업무엔 자율형, 기업 미션 크리티컬 업무엔 재현 가능·승인 흐름이 보장된 절차형 에이전트가 더 안전하고 빠르게 ROI를 낸다.

- **레거시 현대화의 병목은 시간이다**: AWS Transform이 150만 줄 코드를 10시간에 변환하고 개발 비용을 50% 절감한 사례처럼, AI 기반 마이그레이션 도구를 활용해 수개월 프로젝트를 수주 단위로 압축할 수 있다.

## 한 줄 요약
> AWS 20주년 서울 서밋은 에이전틱 AI·AI DLC·피지컬 AI를 세 축으로, 한국을 AI 시대 공동 개척 파트너로 선언하며 인프라·도구·방법론을 총망라한 혁신 로드맵을 제시했다.
