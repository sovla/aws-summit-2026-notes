# NovaForge & Amazon Bedrock RFT — 모델 풀 커스터마이징과 강화학습 미세 조정

## 개요
- **발표자/기업**: 황윤상, 우지완 (AWS 솔루션 아키텍트)
- **주제**: Amazon Nova Forge로 파운데이션 모델을 깊게 커스터마이징하는 방법과 Amazon Bedrock RFT(강화학습 기반 파인튜닝)로 빠르게 모델을 개선하는 방법
- **카테고리 태그**: #파운데이션모델 #MLOps #에이전틱AI #개발도구

## 핵심 내용

- **기존 모델 커스터마이징의 한계**: 컨텍스트 확장은 길이 한계가 있고, 지도학습(SFT) 파인튜닝은 범용 능력 저하(Degradation)가 발생한다. 오픈웨이트 모델은 운영 부담이 크고, 스크래치 학습은 비용·시간이 막대하다. 이에 AWS는 고객이 검증된 기반 위에서 직접 커스터마이징할 수 있는 Nova Forge를 출시했다.

- **Amazon Nova Forge — 체크포인트 접근 방식**: Nova Forge는 Amazon Nova 모델의 Pre-training, Mid-training, Post-training 각 단계별 체크포인트를 구독 형태로 제공한다. 고객은 자사 데이터와 Nova가 큐레이팅한 데이터셋을 블렌딩해 원하는 단계에서 커스터마이징에 참여할 수 있다. 이는 단순 파인튜닝이 아니라 모델 개발 단계에 직접 개입하는 방식으로, 범용성과 전문성의 균형을 유지할 수 있다. 사용은 SageMaker HyperPod 클러스터와 CLI(Nova Light 2.0 브랜치) 연결로 시작하며, Nova Forge 콘솔에서 체크포인트 선택 → 데이터 블렌딩 → 보상함수 설정 → SageMaker Endpoint 배포까지 통합 UI로 진행된다.

- **Nova Forge 맞춤형 보상함수**: 모델의 "좋은 답"은 기업마다 다르다(안전성, 규정 준수, 효율성 등). Nova Forge는 Regex 패턴, 커스텀 Python 코드, LLM 평가 세 가지 방식의 관리형 보상함수를 제공하며, 분자 안정성 시뮬레이터나 로봇 경로 탐색 시뮬레이터 같은 복잡한 환경은 사내 보상함수를 엔드포인트 + 오케스트레이터로 직접 연결해 데이터를 외부로 유출하지 않고 강화학습에 활용할 수 있다.

- **Amazon Bedrock RFT (Reinforcement Fine-Tuning)**: SFT(지도학습 파인튜닝)의 3가지 벽인 데이터 부족, 미보유 데이터에 대한 일반화 부족, 성능 드리프트 문제를 강화학습 기반 미세 조정으로 해결한다. RFT는 하나의 입력에 여러 출력을 생성하고 각각에 점수를 부여해 "좋은 답을 만드는 과정"을 스스로 학습한다. 탐색(Exploration)과 활용(Exploitation)의 균형을 AWS가 자동으로 조정하는 것이 핵심이다. Bedrock 콘솔에서 기본 모델 선택 → S3 데이터 업로드 → 보상함수 설정(LLM 판단 또는 커스텀 함수) → 학습 시작의 3단계로 구성되며, 별도 인프라 없이 Bedrock 온디맨드 추론으로 배포된다.

- **적용 시 고려사항**: Nova Forge는 SageMaker HyperPod 클러스터 설정이 필요한 반면, Bedrock RFT는 완전 관리형으로 AI·ML 전문 지식 없이도 사용 가능하다. 조직의 커스터마이징 깊이와 운영 역량에 따라 두 서비스를 선택적으로 활용하면 된다.

## 기술 스택 / AWS 서비스
- **모델 커스터마이징**: Amazon Nova Forge, Amazon Bedrock RFT (강화학습 기반 파인튜닝)
- **학습 인프라**: Amazon SageMaker HyperPod, Elastic Training Instances
- **추론 배포**: SageMaker Endpoint, Amazon Bedrock 온디맨드 추론
- **보상함수**: Regex, 커스텀 Python, LLM-as-Judge, 사내 시뮬레이터 엔드포인트
- **기반 모델**: Amazon Nova (Pre/Mid/Post 체크포인트), Amazon Nova Light 2.0
- **거버넌스**: Responsible AI Toolkit (내장 안전 가드레일)

## 인사이트

- **파인튜닝 불만족의 근본 원인은 SFT의 구조적 한계**: 파인튜닝 결과에 만족하지 못하는 이유는 대부분 SFT의 데이터 의존성과 일반화 한계다. RFT처럼 "정답을 외우는 것"이 아니라 "왜 이게 좋은 답인지를 이해하는" 방식으로 전환하면 적은 데이터로도 더 강건한 모델을 만들 수 있다.

- **보상함수 설계가 커스터마이징의 핵심**: Nova Forge와 Bedrock RFT 모두 보상함수를 어떻게 정의하느냐가 모델 품질을 결정한다. 사내 도메인 지식을 보상함수로 인코딩하는 능력이 모델 경쟁력의 핵심 자산이 된다.

- **완전 관리형 RFT로 진입 장벽이 대폭 낮아졌다**: 강화학습은 1970년대부터 연구됐지만 구현 복잡성 때문에 현업 적용이 어려웠다. Bedrock RFT는 탐색-활용 균형을 자동화해 AI 전문 지식 없이도 3단계 클릭으로 강화학습을 적용할 수 있게 했다.

## 한 줄 요약
> Amazon Nova Forge는 모델 개발 단계별 체크포인트에 직접 개입하는 깊은 커스터마이징을, Bedrock RFT는 강화학습 기반 미세 조정을 완전 관리형으로 제공해 SFT의 한계를 넘어선 모델 개선을 가능하게 한다.
