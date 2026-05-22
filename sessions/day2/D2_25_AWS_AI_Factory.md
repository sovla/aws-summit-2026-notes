# AWS 차세대 AI 인프라: 리전에서 AI 팩토리까지

## 개요
- **발표자/기업**: AWS 신재현 AI 인프라 스페셜리스트, AWS 강동환 수석 솔루션즈 아키텍트
- **주제**: AWS 차세대 AI 인프라(Trainium3·P6 B300·EC2 Ultra Cluster·액체 냉각) 소개와, 이를 고객 온프레미스까지 확장하는 완전 관리형 솔루션 AWS AI Factory 발표
- **카테고리 태그**: #AI인프라 #인프라 #하이브리드아키텍처 #온프레미스 #AI팩토리 #GPU #데이터주권

## 핵심 내용

- **AI가 만드는 테크토닉 시프트**: 단백질 구조 예측(수 시간 → 수 분), 올림피아 수학 문제 풀이(AlphaGeometry), 자율 소프트웨어 개발까지 AI가 과학적 발견을 지원하는 데서 주도하는 엔진으로 전환되고 있다. 이를 뒷받침하는 AI 인프라 레벨의 혁신도 동시에 진행 중이다.

- **차세대 AWS AI 인프라 3대 혁신**: (1) EC2 P6 B300 — NVIDIA Blackwell Ultra GPU 8개, B200 대비 GPU 메모리 50% 증가, 네트워크 대역폭 2배(6,400Gbps EFA), FP4 연산 50% 향상; (2) Trainium3 — 에이전틱·추론·비디오 생성에 최적화된 4세대 자체 칩으로 Trainium3 Ultra Server는 최대 144개 칩 탑재; (3) 액체 냉각 기술 — GPU 위 콜드 플레이트로 열 흡수 후 자체 개발 열 교환기로 재냉각, 같은 공간에 더 많은 GPU 탑재 가능.

- **EC2 Ultra Server/Cluster**: Ultra Server는 NVLink로 최대 72개 GPU를 연결하는 고밀도 테넌시 모델(10TB 이상 GPU 메모리). Ultra Cluster는 51.2TB 스위치 + 400Gbps 링크 기반 수만 GPU 규모 논블로킹 네트워크로, 레일 정렬 토폴로지와 네트워크 이중화로 링크·스위치 장애에도 일관된 성능을 보장한다. EKS·ParallelCluster·SageMaker·HyperPod 등 오케스트레이션 서비스와 원활히 통합된다.

- **AWS 글로벌 인프라 연속성**: 리전(39개) → 로컬존(38개 이상, 최근 이스탄불·베트남 하노이 추가 예정) → 데디케이티드 로컬존(특정 조직 전용) → 아웃포스트(고객 지정 장소) → AI Factory 순으로 고객 온프레미스까지 동일한 AWS 콘솔·API·SDK로 클라우드 연속성을 제공한다.

- **AWS AI Factory**: 데디케이티드 로컬존과 동일한 기술 스택을 공유하되 AI 서비스에 특화된 완전 관리형 온프레미스 AI 인프라 서비스. P·G 시리즈 GPU 인스턴스뿐 아니라 Trainium·Inferentia 자체 칩까지 고객 데이터 센터에 배치해 트레이닝·인퍼런싱·파인튜닝을 모두 수행할 수 있다. Amazon Bedrock·SageMaker의 관리형 VPC가 AI Factory까지 확장돼 클라우드와 동일한 AI 서비스를 온프레미스에서 활용 가능하다. 전력은 고객이 제공(수 메가와트 이상 필요). 적용 사례: 사우디 Humain(정부 주도 AI 기관), Anthropic Claude 서비스.

## 기술 스택 / AWS 서비스

- **EC2 P6 B300** — NVIDIA Blackwell Ultra, 6,400Gbps EFA, FP4 최적화
- **EC2 Ultra Server / Ultra Cluster** — NVLink 72GPU 도메인 / 수만 GPU 논블로킹 네트워크
- **Trainium3 / Trainium3 Ultra Server** — AWS 자체 4세대 AI 칩, 최대 144 칩
- **Inferentia2** — AWS 자체 추론 칩 (비용 대비 성능 최적화)
- **EFA 4세대** — 400Gbps, SRD 지능형 멀티패싱
- **Nitro 시스템 (6세대+)** — 보안 격리, 가상화 오버헤드 제거
- **AWS 액체 냉각** — 자체 냉각 플레이트 + 열 교환기
- **FSx for Lustre / S3 Express One Zone** — AI 학습 데이터 고성능 스토리지
- **AWS AI Factory** — 완전 관리형 온프레미스 AI 인프라 서비스
- **Dedicated Local Zone** — 특정 조직 전용 AWS 인프라 (AI Factory 기반 기술)
- **AWS Outposts** — 고객 지정 장소 AWS 인프라
- **Amazon Bedrock / SageMaker** — AI Factory 내 관리형 AI 서비스 확장
- **Project Rainier** — 100만+ Trainium 칩 규모 세계 최대 컴퓨팅 클러스터 (Claude 운영)

## 인사이트

- **AI 인프라는 칩이 아니라 시스템 전체의 균형이다**: Ultra Cluster 설계가 보여주듯 연산 성능만큼이나 메모리 대역폭, 노드 간 네트워크 레이턴시, 스토리지 처리량의 균형이 실제 학습·추론 성능을 결정한다. 특정 부품만 업그레이드하면 다른 곳이 병목이 된다.

- **데이터 주권 요건이 클라우드 도입의 벽이 아니다**: AI Factory는 "클라우드 보안이 걱정된다"는 고객에게 고객 데이터 센터 안에 AWS 인프라를 그대로 가져다주는 해법이다. 규제 산업·정부 기관·금융·통신사가 클라우드 수준의 AI 기술을 내부에서 완전 통제하며 활용할 수 있는 현실적 경로를 열었다.

- **인프라 관리 부담을 AWS에 맡기고 AI 혁신에 집중하라**: AI 인프라를 직접 소싱·구성·관리하는 데 드는 시간과 전문 인력 비용은 상당하다. AWS가 운영 책임을 지는 AI Factory를 통해 팀은 모델 개발·서비스 구현에 집중할 수 있다. 이는 클라우드의 핵심 가치 제안이 온프레미스 AI 인프라까지 확장된 것이다.

## 한 줄 요약

> AWS는 P6 B300·Trainium3·EC2 Ultra Cluster 등 차세대 AI 인프라를 리전뿐 아니라 AI Factory를 통해 고객 온프레미스까지 완전 관리형으로 확장해, 데이터 주권을 유지하면서도 클라우드 수준의 AI 혁신을 가능하게 한다.
