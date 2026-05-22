# AWS Trainium 기반 LLM 추론: Neuron 환경 이해부터 성능 최적화까지

## 개요
- **발표자/기업**: 이수지 (AWS GTM 가속 컴퓨팅 전문 솔루션즈 아키텍트), 차수정 (AWS 생성형 AI 이노베이션 센터 딥러닝 아키텍트)
- **주제**: AWS 전용 AI 칩 Trainium2와 Neuron SDK를 활용한 LLM 추론 파이프라인 구축 및 NKI 커널 최적화로 처리량·지연시간 대폭 개선
- **카테고리 태그**: #MLOps #AI인프라 #LLM추론 #성능최적화 #가속컴퓨팅

## 핵심 내용

- **LLM 추론의 세 가지 페인 포인트**
  AI 인프라 비용이 스타트업 매출의 40~60%를 차지할 만큼 고비용 문제가 심각하다. 디코드 단계는 컴퓨트가 아닌 메모리 대역폭이 병목이며, 이기종 하드웨어로 전환 시 코드 재작성 부담으로 인한 "이식의 늪"이 존재한다.

- **Trainium2의 하드웨어 강점**
  Trainium2 48XL 인스턴스는 1.5TB HBM 메모리와 46TB/s 메모리 대역폭을 제공한다. 동급 GPU인 EC2 P5 인스턴스 대비 동일 비용에서 메모리 대역폭 30~40% 우위, 메모리 용량 3배 이상을 제공하며 EFA(3.2Tbps)로 멀티노드 확장 시 네트워크 병목도 없다.

- **Neuron SDK 소프트웨어 스택**
  Neuron은 ML 개발자(vLLM, Optimum Neuron), ML 리서처(FSDP, PyTorch Profiler), 퍼포먼스 엔지니어(NKI 커널) 세 계층으로 구성된다. 2025 re:Invent에서 발표된 Native PyTorch 지원으로 기존 PyTorch 코드를 최소 변경으로 Trainium에서 실행 가능하며, Eager 실행과 컴파일 모드 두 가지를 지원한다.

- **NKI(Neuron Kernel Interface) 최적화**
  NKI는 Python 기반 커널 프로그래밍 인터페이스로, 텐서/벡터/스칼라 엔진을 직접 제어할 수 있다. 고수준 API(NKI Language)와 저수준 API(NKI ISA)를 제공하며, 파이프라인 오퍼레이션을 통해 연산 중 다음 배치 데이터를 HBM에서 온칩 메모리로 프리페치하는 방식이 핵심이다.

- **데모: NKI 어텐션 커널 적용 성과**
  Qwen3 0.6B 모델 기준으로 기존 Eager 모드(처리량 0.35 req/s, 지연 2.85초) 대비 NKI 어텐션 커널 적용 후 처리량 1.89 req/s(약 5.4배 향상), 지연 0.53초(81% 단축)를 달성했다. 단 한 번의 데이터 로드로 어텐션 연산 전체를 처리하는 방식이 핵심 원리다.

## 기술 스택 / AWS 서비스

- **AWS 서비스**: EC2 Trainium2 (trn2.3xlarge, trn2.48xlarge), EC2 P5, EFA, EKS, ECS, ParallelCluster
- **Neuron SDK 도구**: Neuron Compiler, Neuron Explorer, Neuron Monitor, NKI(Neuron Kernel Interface), Neuron Kernel Library
- **프레임워크/라이브러리**: vLLM Neuron Plugin, Optimum Neuron, Native PyTorch, FSDP, Torch Titan
- **배포 방식**: vLLM 서브커맨드 기반 컴파일 + VLLM 서버, NEFF(Neuron Executable File Format) 캐시
- **모델**: Qwen3 8B / 0.6B, Llama, Mistral, GPT 등 다양한 오픈소스 모델 지원
- **모니터링**: LLM Perf, vLLM Benchmark CLI, Neuron Explorer (브라우저/VS Code 익스텐션)

## 인사이트

- **같은 하드웨어도 최적화 방식에 따라 성능이 수배 차이난다.** 동일한 Trainium 인스턴스에서 NKI 커널 하나를 교체하는 것만으로 처리량 5.4배, 지연시간 81% 개선을 달성했다. 하드웨어 스펙만으로 성능을 평가하지 말고 커널 수준 최적화 여지를 항상 검토해야 한다.

- **Neuron 진입 장벽은 생각보다 낮다.** vLLM, PyTorch 등 기존 오픈소스 도구가 그대로 연동되므로 GPU 환경에서 Trainium으로 전환 시 코드 변경이 최소화된다. VLLM 서브커맨드 하나로 컴파일부터 배포까지 완료된다.

- **LLM 추론 병목은 컴퓨트가 아닌 메모리 대역폭이다.** 디코드 단계에서 GPU/NPU의 컴퓨팅 자원 대부분이 유휴 상태이므로, 메모리 대역폭과 용량이 압도적으로 높은 Trainium2는 구조적으로 유리하다. 비용 최적화를 검토할 때 단순 가격보다 메모리 대역폭 단위당 비용을 기준으로 비교해야 한다.

## 한 줄 요약

> AWS Trainium2와 NKI 커널 최적화를 통해 동일 인스턴스에서 LLM 추론 처리량을 5.4배 향상시킬 수 있으며, vLLM 등 기존 오픈소스 생태계와의 완전한 호환으로 진입 장벽 없이 GPU 대비 비용 효율적인 AI 인프라를 구축할 수 있다.
