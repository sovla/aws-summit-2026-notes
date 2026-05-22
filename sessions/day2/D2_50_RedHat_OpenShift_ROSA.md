# 세 가지 관점으로 살펴보는 Red Hat OpenShift Service on AWS (ROSA)를 활용한 현대화의 새로운 접근 방식

## 개요
- **발표자/기업**: 송창규 (Red Hat 시니어 솔루션 아키텍트)
- **주제**: 레거시 VM 환경부터 컨테이너·AI 워크로드까지 ROSA(Red Hat OpenShift Service on AWS)를 통해 단일 플랫폼에서 현대화 여정을 가속화하는 방법
- **카테고리 태그**: #마이그레이션 #현대화 #컨테이너 #하이브리드클라우드 #인프라 #에이전틱AI

## 핵심 내용

- **IT팀이 직면한 현실적 장벽 세 가지**
  레거시 VM 기반 애플리케이션의 운영 노하우와 히스토리 관리 문제, 상용 소프트웨어 서드파티 지원 체계 문제, 그리고 AI 신기술 도입을 위한 전문 스킬 부재 및 시스템 통합 어려움이 공존한다. 여러 세대의 기술을 동시에 집약적으로 관리해야 하는 복잡성이 핵심 과제다.

- **ROSA의 네 가지 가치**
  비즈니스 가치 실현 가속화(빠른 개발·운영), 운영 효율성(보안 기능 내장), 비즈니스 혁신 역량 강화(인프라 관리 부담 최소화), 하이브리드 클라우드 확장(온프렘부터 퍼블릭 클라우드까지 단일 플랫폼)을 제공한다. AWS와 Red Hat이 공동으로 플랫폼 운영을 책임지는 클라우드 관리형 서비스다.

- **VM→컨테이너 마이그레이션 전략**
  기존 VM을 버리고 컨테이너로 전환하는 방식이 아니라, OpenShift의 가상화 기능을 통해 VM을 그대로 ROSA 환경 안에서 운영하면서 점진적으로 현대화할 수 있다. Red Hat 마이그레이션 툴킷과 AWS MAP(Migration Acceleration Program) 인센티브 프로그램을 활용하면 레거시 VM 대비 30~35% TCO 절감 효과가 있다.

- **AI 통합 전략**
  Red Hat은 AI 추론 영역에서 vLLM, LLM-D(분산 추론·라우팅) 등의 기술을 Red Hat AI 제품에 통합 제공한다. AWS SageMaker, Bedrock, Bedrock Agent Core와 유기적으로 연동되며, Inferentia·Trainium 전용 인스턴스뿐 아니라 Intel Gaudi, AMD 등 다양한 하드웨어 액셀러레이터와도 호환된다. 일반 서비스 앱과 AI 워크로드를 단일 플랫폼에서 통합 배포·관리하는 것이 핵심이다.

- **글로벌 레퍼런스**
  에어캐나다는 복잡한 메인프레임 시스템에서 AWS 기반 ROSA로 전환해 인프라 운영에서 비즈니스 혁신 집중 환경으로 전환, 관리 효율성 10배 이상 향상을 달성했다. 영국 핀테크 스타트업 Banfico는 금융 규제·컴플라이언스 요건을 OpenShift 내장 보안 기능으로 해소하고 거의 즉각적인 애플리케이션 배포 시간을 달성했다.

## 기술 스택 / AWS 서비스

- **핵심 플랫폼**: Red Hat OpenShift Service on AWS (ROSA), OpenShift Virtualization
- **보안**: Quay(컨테이너 이미지 관리), ACS(Advanced Cluster Security, 취약점 관리)
- **AI 연동**: AWS Bedrock, Bedrock Agent Core, SageMaker, AWS Inferentia, AWS Trainium
- **AI 프레임워크**: vLLM, LLM-D(분산 추론), Llama/Qwen/DeepSeek 등 오픈소스 모델, HuggingFace
- **마이그레이션 도구**: Red Hat Migration Toolkit, AWS MAP(Migration Acceleration Program)
- **기타 AWS**: EKS, ECS, 통합 빌링

## 인사이트

- **VM을 버리지 않아도 컨테이너 환경으로 전환할 수 있다.** OpenShift Virtualization을 활용하면 기존 VM을 그대로 ROSA 환경 내에서 운영하면서 점진적으로 컨테이너화할 수 있어 마이그레이션 리스크와 비용을 크게 낮출 수 있다.

- **플랫폼 선택 시 AI 통합 가능성을 함께 고려해야 한다.** AI 추론 인프라(Trainium, Inferentia)와 관리형 AI 서비스(Bedrock)와의 네이티브 연동 여부가 플랫폼의 미래 확장성을 결정한다. ROSA는 온프렘·퍼블릭 클라우드·엣지 어디서나 동일한 플랫폼으로 AI 워크로드를 운영할 수 있다.

- **단순 쿠버네티스를 넘어 완전한 애플리케이션 플랫폼을 지향해야 한다.** 개발자 생산성 도구, 옵저버빌리티, 보안 모니터링이 하나의 플랫폼에 통합되어야 빌드-배포-관리의 전체 생명주기를 효율적으로 운영할 수 있다.

## 한 줄 요약

> ROSA는 레거시 VM부터 AI 워크로드까지 단일 플랫폼에서 관리하는 완전관리형 OpenShift로, 30~35% TCO 절감과 10배 이상의 운영 효율성을 제공하며 AWS 생태계와 완벽하게 통합된다.
