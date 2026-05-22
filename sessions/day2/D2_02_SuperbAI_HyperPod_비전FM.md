# SuperbAI — SageMaker HyperPod 기반 비전 파운데이션 모델 구축

## 개요
- **발표자/기업**: 유용환 (AWS 솔루션 아키텍트), 참은수 CTO (SuperbAI)
- **주제**: SuperbAI가 Amazon SageMaker HyperPod로 산업용 비전 파운데이션 모델 'ZERO'를 구축한 과정
- **카테고리 태그**: #MLOps #인프라 #파운데이션모델 #비전AI #분산학습

## 핵심 내용

- **대규모 모델 학습의 3대 과제**: 컴퓨팅 가용성(GPU 확보), 성능(분산 학습 최적화), 복원력(노드 장애 대응)이 파운데이션 모델 학습의 핵심 도전 과제다. 1024개 노드 클러스터에서는 평균 8시간마다 장애가 발생(Meta 연구 기준)하므로 자동 복구 인프라가 필수적이다.

- **SageMaker HyperPod 핵심 기능**: HyperPod는 딥 헬스 체크(클러스터 투입 전 노드 사전 검증), 상태 모니터링 에이전트, 자동 노드 교체, 체크포인트 기반 학습 재개를 통합 제공한다. Slurm과 EKS(Kubernetes) 두 가지 오케스트레이션 옵션을 지원하며, 복구 시간(MTTR)을 각 단계별로 최소화하는 전략을 취한다. 실제 고객 사례에서 학습 시간을 최대 40% 절감한 보고가 있다.

- **SuperbAI ZERO 모델 설계 전략**: ZERO는 텍스트 프롬프트와 비주얼 프롬프트를 통해 학습 없이(zero-shot) 산업 현장의 객체를 탐지·추적·검색하는 오픈월드 비전 FM이다. 10억 장 이상 데이터 수집, 400만 장 라벨링(Detection·Segmentation·Pose Estimation·VQA 4계층 구조)을 AWS Step Functions + Bedrock + AWS Batch 기반 자동 라벨링 파이프라인으로 처리했다.

- **HyperPod 학습 워크플로우 4단계**: ① Flexible Training Plan 예약 → ② 데이터 준비 및 FSx for Lustre 마운트 → ③ 리허설 학습(G6e 인스턴스, EFA 지원 최저가 GPU로 멀티노드·데이터 무결성 검증) → ④ 본 학습. 리허설 단계로 본 학습 시작을 30분 이내로 단축해 GPU 효율을 극대화했다.

- **비용 최적화 전략**: Flexible Training Plan으로 온디맨드 대비 40% 비용 절감을 달성했다. 허깅페이스 WebDataset 포맷(400만 장 → 1GB 샤드 × 1,200개)을 적용해 데이터 로드 시간을 30시간에서 수 분으로 단축했다. 스타트업 환경에서 인프라 운영 부담을 HyperPod에 위임하고 모델 성능 고도화에 집중하는 전략이 유효함을 실증했다.

## 기술 스택 / AWS 서비스
- **학습 인프라**: Amazon SageMaker HyperPod (Slurm 기반), Flexible Training Plan, G6e 인스턴스
- **네트워킹**: AWS EFA (Elastic Fabric Adapter), NVIDIA NVLink, NCCL
- **스토리지**: Amazon S3, Amazon FSx for Lustre (S3 DRA 연동)
- **데이터 파이프라인**: AWS Step Functions, Amazon Bedrock, AWS Batch
- **학습 프레임워크**: HuggingFace Accelerate, PyXIS (Slurm 컨테이너 실행), HuggingFace Datasets (WebDataset/Arrow 포맷)
- **모델 배포**: SageMaker Endpoint, AWS Marketplace

## 인사이트

- **리허설 → 본 학습 분리가 GPU 낭비를 막는다**: 비싼 클러스터를 예약한 뒤 데이터 프리로드·멀티노드 검증을 저렴한 인스턴스에서 미리 완료하면, 본 학습 시작 직후 GPU를 즉시 100% 활용할 수 있다. 이 패턴은 스타트업처럼 예산이 제한된 팀에서 특히 효과적이다.

- **파운데이션 모델 = 데이터 + 모델 + 인프라**: SuperbAI 사례는 독자 FM 구축이 빅테크 전유물이 아님을 보여준다. HyperPod로 인프라 복잡도를 낮추고, 산업 특화 벤치마크를 직접 구축해 범용 모델 대비 경쟁력을 확보하는 접근이 실현 가능하다.

- **오픈월드 비전 AI가 제조·물류의 게임체인저**: 학습 없이 텍스트/비주얼 프롬프트만으로 새로운 객체를 탐지하는 zero-shot 능력은 다품종 제조·물류 환경에서 모델 재학습 없이 즉시 적용 가능해 데이터 병목을 근본적으로 해소한다.

## 한 줄 요약
> SuperbAI는 SageMaker HyperPod의 복원력·비용 최적화 기능을 활용해 리허설-본학습 4단계 파이프라인으로 산업 특화 비전 파운데이션 모델 ZERO를 성공적으로 구축했다.
