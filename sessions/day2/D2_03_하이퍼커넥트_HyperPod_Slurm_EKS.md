# 하이퍼커넥트 — HyperPod 위에서 Slurm과 EKS를 함께 운영하기

## 개요
- **발표자/기업**: 현윤식 (AWS 솔루션 아키텍트), 윤보현 (하이퍼커넥트 ML 소프트웨어 엔지니어), 오준석 (AWS 솔루션 아키텍트)
- **주제**: 온프레미스 HPC 환경을 SageMaker HyperPod + Slurm on EKS(Slinky)로 마이그레이션한 여정과 Checkpointless Training 신기능 소개
- **카테고리 태그**: #MLOps #인프라 #마이그레이션 #분산학습 #쿠버네티스

## 핵심 내용

- **온프레미스 HPC의 한계와 클라우드 전환 배경**: 하이퍼커넥트는 온프레미스 GPU 클러스터를 운영하면서 컴퓨팅 장비 교체 빈도 증가, 인피니밴드 외부 이더넷 대역폭 부족, 데이터 누적에 따른 스토리지 용량 한계, S3 백업 시 네트워크 병목 등 복합적인 문제를 겪었다. 이를 계기로 AWS HyperPod 전환을 결정했다.

- **Slurm on EKS (Slinky 프로젝트) 채택 이유**: 리서처는 Slurm UX에 익숙하고, 인프라 운영팀은 Kubernetes 기반 자동화·복원력을 원하는 상충 요구를 동시에 해결하기 위해 오픈소스 Slinky 프로젝트를 도입했다. Slurm 컴포넌트(Controller, REST API, Accounting)를 개별 Pod로 배포하고, GPU 노드는 Karpenter로 자동 프로비저닝하며, 사용자는 기존과 동일하게 SSH(NLB) → 로그인 Pod → sbatch/srun 워크플로우를 유지한다.

- **운영 문제 해결 3가지**: ① 사용자 인증을 로컬 Linux 유저 대신 OpenLDAP 중앙 관리로 전환해 컨테이너 재배포 없이 계정 변경 가능하게 했다. ② 로그인 컨테이너 OOM 문제는 cgroup v2 `memory.oom.group=0` + OOM Score Adjust 튜닝으로 특정 사용자 프로세스만 종료되도록 격리했다. ③ 잡 단위 리소스 가시성은 Fake systemd(Slinky의 cgroup 구성 데몬)가 생성하는 Slurm 잡 cgroup 구조에 cgroup exporter를 연동해 CPU·메모리·GPU·파일 I/O를 잡 단위로 수집·대시보드화했다.

- **스토리지 아키텍처**: 사용자 홈 디렉터리는 OpenZFS 기반으로 구성하고, 훈련 데이터는 FSx for Lustre(고성능 I/O)를 S3 DRA(Data Repository Association)로 연결해 S3를 원본 저장소로 유지했다. 장기 미접근 파일은 FSx Data Repository Task의 `release` 작업으로 S3로 자동 티어링해 Lustre 용량을 관리한다.

- **HyperPod Checkpointless Training**: 기존 체크포인트 기반 복구는 노드 장애 시 전체 클러스터 정지 → 진단 → 노드 교체 → S3에서 체크포인트 로드(수십 분)의 순차 과정이 필요했다. Checkpointless Training은 모델 상태를 클러스터 내 메모리에 분산 저장하고, 장애 프로세스만 격리 후 피어 노드에서 P2P로 모델 상태를 복구한다. 실증 결과: 16노드 기준 복구 시간 15분 → 1분 45초, Goodput 80% → 95%로 개선. Amazon Nova 모델 훈련 시 수만 개 가속기에서 95% 이상 Goodput을 달성했다.

## 기술 스택 / AWS 서비스
- **학습 인프라**: Amazon SageMaker HyperPod (EKS 기반), Slinky (Slurm on EKS 오픈소스)
- **컨테이너 오케스트레이션**: Amazon EKS, Karpenter (GPU 노드 자동 프로비저닝)
- **네트워킹**: AWS EFA, NLB (SSH 접속)
- **스토리지**: FSx for Lustre, Amazon S3 (DRA), OpenZFS (홈 디렉터리), Amazon RDS (Slurm Accounting DB)
- **모니터링**: cgroup exporter, Prometheus, Grafana (관리형 or 자체)
- **사용자 인증**: OpenLDAP
- **데이터 플랫폼**: Databricks (Delta Lake / Unity Catalog), S3 (External Location)

## 인사이트

- **Slurm UX 유지 + Kubernetes 운영 효율 = Slinky**: 조직 내 리서처와 인프라팀의 도구 선호가 다를 때, 두 진영을 만족시키는 현실적 해법은 Slurm on EKS 구조다. 사용자 경험을 바꾸지 않으면서 플랫폼팀의 운영 부담(노드 자동화, 컨테이너 기반 배포)을 낮출 수 있다.

- **로그인 노드는 싱글 포인트 오브 페일러**: 공유 HPC 환경에서 모든 사용자가 단일 로그인 컨테이너를 사용하는 구조는 OOM 등 개인 실수가 전체에 영향을 줄 수 있다. cgroup OOM 격리 + OOM Score Adjust 튜닝으로 핵심 프로세스(sshd, sssd)를 보호하는 방어적 설계가 필수다.

- **Checkpointless Training은 대규모 클러스터의 경제성을 바꾼다**: 장애 복구 시간이 시간 단위에서 분 단위로 줄면 수천 노드 규모에서도 95% 이상 Goodput 유지가 가능하다. S3 체크포인트 저장 I/O 비용과 온콜 부담도 함께 줄어드는 부수 효과도 있다.

## 한 줄 요약
> 하이퍼커넥트는 온프레미스 HPC를 HyperPod + Slinky(Slurm on EKS)로 전환해 리서처 UX를 그대로 유지하면서 운영 효율을 높였고, HyperPod Checkpointless Training으로 대규모 훈련 복구 시간을 15분에서 2분 이내로 단축했다.
