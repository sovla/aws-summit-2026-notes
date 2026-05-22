# Amazon SageMaker AI로 에이전틱 모델 구축 및 배포

## 개요
- **발표자/기업**: 강광일 (TAM), 박지훈 (SA) / AWS
- **주제**: SageMaker AI를 활용한 모델 파인튜닝 → 추론 엔드포인트 배포 → 에이전트 연동까지 엔드투엔드 파이프라인 구성
- **카테고리 태그**: #에이전틱AI #MLOps #SageMakerAI #파인튜닝 #추론최적화 #모델배포 #LLM인프라

## 핵심 내용

- **에이전틱 AI 트렌드와 컴퓨팅 급증**: 다단계 추론 기반 에이전틱 AI가 확산되면서 토큰 사용량이 예상을 초과하는 케이스가 빈번해졌다. Salesforce의 AgentForce 360 Voice AI 사례처럼 오픈소스 모델을 커스터마이징해 할루시네이션 없는 실시간 에이전트를 구현하는 수요가 폭증하고 있다.

- **SageMaker AI 모델 커스터마이징**: SFT, DPO, 강화학습 등 다양한 파인튜닝 기법을 완전 관리형으로 제공하며, 서버리스 트레이닝으로 GPU 사전 확보 없이 사용량 기반 과금이 가능하다. Nova, Llama, GPT OSS 등 다양한 베이스 모델을 즉시 커스터마이징할 수 있으며 MLflow 연동으로 학습 지표를 자동 추적한다.

- **추론 엔드포인트 최적화 3가지 전략**: (1) LoRA 다중 어댑터 — S3에 어댑터를 저장하고 요청 시에만 GPU로 로드해 메모리를 절약하는 동적 로딩. (2) 양자화 — Int4 AWQ, FP8, Int8 SmoothQuant로 모델을 최대 1/8 크기로 압축하면서 정확도를 유지. (3) 추측 디코딩(Speculative Decoding) — 소형 드래프트 모델이 토큰을 먼저 예측하고 대형 타겟 모델이 검증해 응답 지연을 대폭 단축.

- **Fast Model Loader와 오토스케일링 56% 가속**: S3에서 GPU 메모리로 직접 가중치를 스트리밍하고 모델 로딩을 병렬화해 콜드 스타트 시간을 크게 단축했다. 멀티 컨테이너 캐싱과 병행 시 스케일링 시간 20% 추가 단축, 제로 인스턴스 엔드포인트로 유휴 시간 비용 절감도 가능하다.

- **에이전트 연동 데모**: Llama 3.1을 의료 데이터로 파인튜닝 → Int4 AWQ 양자화 → SageMaker 엔드포인트 배포 → Strands Agent SDK로 증상 진단·병명 확인·병원 예약 멀티에이전트에 연동, Bedrock Agent Core 런타임에 배포하는 전체 사이클을 시연했다.

## 기술 스택 / AWS 서비스

- **AWS**: Amazon SageMaker AI, Amazon S3, Amazon ECR, Amazon Bedrock Agent Core, AWS CodeBuild
- **모델**: Llama 3.1, Amazon Nova, GPT OSS 계열
- **프레임워크**: Strands Agent SDK, LangGraph, CrewAI, LiteLLM, HuggingFace
- **컨테이너**: LMI(Large Model Inference) Container, DJL(Deep Java Library)
- **최적화**: LoRA, Int4 AWQ, FP8, Int8 SmoothQuant, Speculative Decoding (EAGLE2/3), MLflow

## 인사이트

1. **파인튜닝 파이프라인의 숨겨진 비용을 줄여야 한다**: GPU 클러스터 구축·운영·보안 설정 등 인프라 오버헤드가 모델 개발의 실질적 허들이며, SageMaker AI의 완전 관리형·서버리스 트레이닝은 이 문제를 직접 해결한다.

2. **추론 최적화는 단일 기법이 아닌 조합이다**: LoRA 동적 로딩 + 양자화 + 추측 디코딩을 상황에 맞게 조합하면 GPU 메모리·비용·응답 속도를 동시에 개선할 수 있다.

3. **에이전트 연동까지 고려한 엔드투엔드 설계가 필수다**: 모델 학습·배포로 끝나지 않고 Strands SDK나 Agent Core 런타임과의 연동까지 처음부터 설계 범위에 포함시켜야 프로덕션에서 안정적으로 작동한다.

## 한 줄 요약

> SageMaker AI로 오픈소스 모델 파인튜닝부터 LoRA·양자화·추측 디코딩 기반 추론 최적화, Bedrock Agent Core 연동까지 에이전틱 AI 구축의 전체 사이클을 서버리스·완전 관리형으로 처리하는 방법을 다룬 세션.
