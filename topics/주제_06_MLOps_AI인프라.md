# MLOps & AI 인프라 & 학습

> GPU 클러스터부터 모델 서빙까지 — AI 워크로드의 물리적 기반

## 핵심 인사이트
- **HyperPod**: 복원력 + 비용 최적화, Checkpointless Training으로 복구 15분→2분 (D2_03)
- **DRA (Dynamic Resource Allocation)**: GPU 할당을 "개수"에서 "속성 기반 클레임"으로 전환 (10)
- **분산학습 3요소**: EFA 네트워크 + FSx Lustre + Slurm 자동화 (D2_22)
- **LLM 추론 최적화**: VLLM + KV 캐시 어웨어 라우팅 + Disaggregated Serving (D2_23)
- **AI Factory**: 리전 + 온프레미스 완전 관리형 AI 인프라 확장 (D2_25)
- **Nova Forge**: 모델 체크포인트에 직접 개입하는 깊은 커스터마이징 (D2_04)

## 세션 목록

| # | 세션 | 기업 | 한 줄 요약 |
|---|------|------|-----------|
| 10 | [DRA GPU GS네오텍](../sessions/day1/10_DRA_GPU_GS네오텍.md) | GS네오텍 | K8s DRA로 GPU 속성 기반 클레임 + MIG Mixed Mode |
| 12 | [현대지에프홀딩스 MLOps](../sessions/day1/12_현대지에프홀딩스_SMUS_MLOps.md) | 현대백화점그룹 | 14개 계열사 통합 MLOps, F1 스코어 10%↑ |
| 17 | [현대카드 데이터사이언스](../sessions/day1/17_현대카드_데이터사이언스플랫폼.md) | 현대카드 | 온프레미스 학습 + AWS 서빙 하이브리드, 코드버프 |
| 18 | [퀀팃 알파팩토리](../sessions/day1/18_퀀팃_Bedrock_알파팩토리.md) | 퀀팃 | 알파 생산 비용·시간 각 1/200 단축 |
| D2_02 | [SuperbAI HyperPod](../sessions/day2/D2_02_SuperbAI_HyperPod_비전FM.md) | SuperbAI | 리허설-본학습 4단계로 비전 FM ZERO 구축, 비용 40%↓ |
| D2_03 | [하이퍼커넥트 Slurm EKS](../sessions/day2/D2_03_하이퍼커넥트_HyperPod_Slurm_EKS.md) | 하이퍼커넥트 | Slinky(Slurm on EKS), Checkpointless Training |
| D2_04 | [NovaForge BedrockRFT](../sessions/day2/D2_04_NovaForge_BedrockRFT.md) | AWS | Nova Forge 체크포인트 커스터마이징 + RFT 강화학습 |
| D2_05 | [SageMakerAI MLOps](../sessions/day2/D2_05_SageMakerAI_MLOps_Nova2.md) | AWS | 멀티에이전트로 레거시 ML → MLOps 자동 전환, 37%↓ |
| D2_16 | [AMD EPYC](../sessions/day2/D2_16_AMD_EPYC.md) | AMD | EPYC 인스턴스 평균 7~10% 낮은 비용, 최대 73%↑ 성능 |
| D2_22 | [ParallelCluster 분산학습](../sessions/day2/D2_22_ParallelCluster_분산학습.md) | AWS | EFA + FSx Lustre + Slurm 분산학습 가이드 |
| D2_23 | [EKS 인퍼런스 최적화](../sessions/day2/D2_23_EKS_인퍼런스_최적화.md) | AWS | 8가지 전략으로 GPU 유틸리제이션 극대화 |
| D2_25 | [AWS AI Factory](../sessions/day2/D2_25_AWS_AI_Factory.md) | AWS | P6·Trainium3·Ultra Cluster, 온프레미스까지 확장 |
| 27 | [포스코 Kiro MLOps](../sessions/day1/27_포스코_Kiro_MLOps.md) | 포스코 | Kiro + SageMaker MLOps 예지정비, 개발 1개월→1~2일 |
| D2_37 | [네오위즈 EKS 멀티테넌시](../sessions/day2/D2_37_네오위즈_EKS_멀티테넌시.md) | 네오위즈 | Terragrunt + Kyverno, IaC 80%·비용 88%↓ |

## 인프라 선택 가이드 (세션 기반)
| 워크로드 | 추천 인프라 |
|---------|-----------|
| 대규모 학습 (수백 GPU) | ParallelCluster + EFA + FSx Lustre |
| 관리형 학습 | SageMaker HyperPod |
| LLM 추론 서빙 | EKS + VLLM + Disaggregated Serving |
| 온프레미스 AI | AI Factory (Outposts) |
| GPU 멀티테넌시 | DRA + MIG Mixed Mode |
