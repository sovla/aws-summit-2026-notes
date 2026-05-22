# 인퍼런스와 모델 퍼포먼스 최적화를 위한 EKS 아키텍처

## 개요
- **발표자/기업**: AWS 정영준 시니어 GTM 컨테이너 전문 솔루션즈 아키텍트, LG유플러스 김재준 팀장 (에이머로스 개발팀)
- **주제**: Amazon EKS에서 NVIDIA GPU 기반 LLM 추론 및 GPU 워크로드 최적화를 위한 8가지 전략과 LG유플러스 실제 적용 사례
- **카테고리 태그**: #에이전틱AI #인프라 #MLOps #LLM추론최적화 #EKS #GPU #하이브리드아키텍처

## 핵심 내용

- **왜 LLM 추론 최적화가 중요한가**: 에이전틱 AI 워크로드에서 컴퓨팅 비용의 80-90%가 추론에서 발생하지만, 실제 GPU 활용률은 40% 미만인 경우가 많다. 5개의 성능 KPI(TTFT 2초 미만, TPS, GPU 유틸리제이션, KV 캐시 히트율, 레이턴시)를 기준으로 지속적으로 튜닝해야 한다.

- **EKS 인프라 레이어 3단계 선택지**: EKS Auto Mode(빠른 시작, 엔비디아 드라이버까지 관리), Karpenter + GPU Operator(MIG·타임 슬라이싱 등 세부 스케줄링 필요 시), Managed Worker Node + Cluster Autoscaler + DRA(Disaggregated Serving 등 완전한 최적화 시) 3가지 클래스로 구분해 사용 목적에 맞게 선택해야 한다.

- **VLLM이 디팩토(de facto) LLM 엔진인 이유**: PagedAttention, Prefix 캐싱, Continuous Batching, 양자화를 통해 메모리를 극적으로 줄이면서 성능을 유지한다. KV 캐시 어웨어 라우팅, Disaggregated Serving(프리필/디코드 분리)과 조합하면 GPU 유틸리제이션이 획기적으로 향상된다. MoE 모델의 수조 파라미터 시대에 양자화는 필수 전략이다.

- **티어드 게이트웨이 (Bifrost 기반 캐스케이드 라우팅)**: LiteLLM 대비 Go 언어 기반으로 50배 이상 오버헤드가 적고 레이턴시가 낮은 Bifrost를 LG유플러스는 게이트웨이로 채택했다. EKS Auto Mode(소형 POC 클러스터) → 프로덕션 클러스터 → Amazon Bedrock 크로스 리전 인퍼런싱 순서의 캐스케이드 페일백 구조로 서비스 가용성을 확보한다.

- **하이브리드 노드와 소버린 AI**: EKS Hybrid Node를 통해 온프레미스 GPU 팜을 EKS 워커 노드로 편입시킬 수 있다. Bifrost에서 컨텍스트 어웨어 라우팅(LangChain + LLM 기반)으로 온프레미스/클라우드 라우팅을 자동 결정해 데이터 레지던시 요건을 충족하면서도 클라우드 탄력성을 활용한다.

## 기술 스택 / AWS 서비스

- **Amazon EKS** + EKS Auto Mode — 컨테이너 오케스트레이션
- **VLLM** — LLM 추론 엔진 (de facto 표준)
- **KV Cache Aware Routing** — 추론 비용 최적화
- **Disaggregated Serving (Prefill/Decode 분리)** — GPU 유틸리제이션 극대화
- **LWS (LeaderWorkerSet)** — 멀티노드 대규모 모델 서빙
- **Karpenter** + **GPU Operator** — GPU 노드 오토스케일링
- **DRA (Dynamic Resource Allocation)** — GPU 리소스 세분화 제어
- **KEDA** — 이벤트 드리븐 오토스케일링
- **Bifrost** (Go 기반) — LLM 게이트웨이 / 캐스케이드 라우팅
- **EFA + NCCL** — 노드 간 고성능 통신
- **Amazon Bedrock** — 크로스 리전 인퍼런싱 페일백
- **EKS Hybrid Node** — 온프레미스 GPU 통합
- **NVIDIA TensorRT-LLM / Dynamo** — NVIDIA 네이티브 최적화 스택
- **SOCI (Seekable OCI)** / S3 — 컨테이너 이미지 로딩 최적화
- **AI on EKS / Gen AI Starter Kit** — AWS 오픈소스 레퍼런스 아키텍처 (GitHub)

## 인사이트

- **GPU 유틸리제이션 40%의 함정을 탈출하라**: KV 캐시 어웨어 라우팅으로 중복 추론을 제거하고, Disaggregated Serving으로 프리필/디코드를 분리해 메모리·대역폭을 분산시키면 같은 하드웨어로 처리량이 극적으로 향상된다. 비싼 GPU 인스턴스를 더 사는 것보다 있는 GPU를 끝까지 활용하는 아키텍처 설계가 먼저다.

- **안정성과 성능을 분리해 설계하라**: EKS Auto Mode 소형 클러스터(페일백 + 간단 응답)와 완전 최적화된 프로덕션 클러스터를 분리 운영하고 Bifrost로 앞에서 라우팅하는 구조가 서비스 안정성과 성능 극대화를 동시에 달성하는 핵심 패턴이다.

- **오픈웨이트 모델 시대에는 EKS가 답이다**: Bedrock·SageMaker로 커버되지 않는 자체 모델·오픈웨이트 모델 운영, 세밀한 튜닝 파라미터 제어, 소버린 AI 요건을 모두 충족하려면 EKS 기반 직접 운영이 필요하다. CNCF 생태계(Inference SIG, Training SIG, Agentic SIG)가 빠르게 성숙하고 있어 쿠버네티스가 에이전틱 AI의 네이티브 플랫폼으로 자리잡고 있다.

## 한 줄 요약

> EKS에서 VLLM·KV 캐시 어웨어 라우팅·Disaggregated Serving·Bifrost 티어드 게이트웨이 8가지 전략을 조합하면 GPU 유틸리제이션을 극대화하고 소버린 AI 요건까지 충족하는 엔터프라이즈급 LLM 인퍼런스 플랫폼을 구축할 수 있다.
