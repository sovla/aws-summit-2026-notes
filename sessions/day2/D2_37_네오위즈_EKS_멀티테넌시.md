# IaC 기반 EKS 멀티 테넌시와 사이드카리스 네트워킹

## 개요
- **발표자/기업**: 네오위즈 파트너스 황우빈 (DevOps 엔지니어), 알고릭스 코퍼레이션 이주한 (솔루션 아키텍트)
- **주제**: Terragrunt·Kyverno·EKS Access Entries로 단일 EKS 클러스터 멀티 테넌시 구축, 그리고 Amazon VPC Lattice+Cilium으로 사이드카 없는 멀티 클러스터 네트워킹 완성
- **카테고리 태그**: #인프라 #쿠버네티스 #DevOps #네트워킹 #멀티테넌시

## 핵심 내용

- **Terragrunt 3단계 상속 레이어로 IaC 보일러플레이트 제거 (네오위즈)**
  프로덕트·환경별로 Terraform 코드를 반복 복붙하던 문제를 Terragrunt의 루트 HCL → 커먼 HCL → 프로젝트 HCL → ENV HCL 4계층 구조로 해결했다. 디렉토리 경로 기반 자동 State 키 매핑으로 중앙 S3 백엔드에 테넌트별 격리된 State 파일을 관리하며, DynamoDB 의존성 제거 후 S3 네이티브 락킹으로 전환했다. 신규 테넌트 온보딩을 스크립트 실행 → HCL 리소스 정의 → `terragrunt run-all` 3단계로 단순화했다.

- **Kyverno ClusterPolicy로 네임스페이스 정책 자동화**
  소프트 멀티 테넌시(네임스페이스 논리 격리) 전환 후, 신규 네임스페이스 생성 시 이름 패턴 매칭으로 라벨 자동 부여 및 네트워크 폴리시·리소스 쿼타를 자동 연결했다. Synchronize 옵션으로 정책 변경 시 리소스 자동 업데이트, Validate 정책으로 악의적 변경도 차단한다. Cilium 체이닝 모드로 테넌트 간 디폴트 차단·화이트리스트 허용을 적용했다.

- **EKS Access Entries + Pod Identity로 권한 관리 단순화**
  기존 aws-auth ConfigMap → IAM 롤 → Kubernetes 커스텀 그룹 → RoleBinding의 복잡한 다단계를 EKS Access Entries로 대체했다. 클러스터 스코프 View 폴리시와 네임스페이스 스코프 Edit 폴리시를 조합하는 선언적 권한 관리가 가능해졌으며, Pod Identity는 OIDC 프로바이더와 서비스 어카운트 어노테이션 없이 EKS API 레벨에서 서비스 어카운트-IAM 롤 매핑을 처리한다. 결과적으로 인프라 IaC 코드 80% 절감, 인프라 고정 비용 88% 절감을 달성했다.

- **사이드카 서비스 메쉬 포기 이유: 운영 부담 누적 (알고릭스)**
  Envoy 사이드카가 파드 수만큼 실행되어 파드당 최소 0.8 vCPU·128MiB가 필요했고, 로드 테스트 시 간헐적 OOM 발생으로 운영 부담이 누적됐다. "연결은 인프라에 맡기고 통제만 가져가자"는 결론 아래 Amazon VPC Lattice와 Cilium ENI 모드 조합을 선택했다.

- **VPC Lattice + Cilium ENI 모드: 사이드카리스 멀티 클러스터 네트워킹**
  VPC Lattice는 AWS Nitro 카드가 하드웨어 레벨에서 패킷을 인터셉트해 소프트웨어 프록시 없이 서비스 간 연결·인증·트래픽 제어를 처리한다. Cilium은 eBPF 기반 데이터 플레인으로 O(n)→O(1) 룩업 성능, 3~7계층 정책, DNS/FQDN Egress 제어, Hubble 기반 트래픽 가시성을 제공한다. 사이드카 제거로 300 파드 기준 77 vCPU·150GB 메모리를 절감했다.

## 기술 스택 / AWS 서비스
- Terragrunt, Terraform, S3 네이티브 State 락킹
- Amazon EKS, Kyverno (ClusterPolicy), Cilium (CNI 체이닝 / ENI 모드)
- EKS Access Entries, EKS Pod Identity, AWS IAM
- Amazon VPC Lattice (서버리스 애플리케이션 네트워킹)
- AWS Nitro Card, eBPF, Hubble (Cilium 트래픽 가시성)
- Karpenter (노드 스케일링), PSA(Pod Security Admission)

## 인사이트

- **IaC의 반복은 추상화 계층으로 해결하라**: 테넌트마다 코드를 복붙하는 대신 상속 레이어 구조를 설계하면 신규 테넌트 온보딩이 선언 → 실행 2단계로 축소되고, 휴먼 에러 리스크도 함께 제거된다.
- **연결과 통제의 책임을 분리하라**: 서비스 메쉬가 모든 것을 처리하려다 운영 복잡성이 폭발한다. VPC Lattice에 연결 책임을 위임하고 Cilium으로 정책·가시성만 가져가는 분리 전략이 운영 부담을 획기적으로 낮췄다.
- **7계층 관측성은 선택적으로 적용하라**: Cilium의 L7 정책은 프록시 처리 비용이 발생하며 실험 데이터에서도 P99 레이턴시 증가가 관측됐다. 모든 서비스에 일괄 적용하지 말고 정말 필요한 서비스·포트에만 선택적으로 활성화해야 한다.

## 한 줄 요약
> Terragrunt 상속 레이어+Kyverno 자동화로 인프라 IaC 80%·비용 88% 절감의 EKS 멀티 테넌시를 구축하고, VPC Lattice+Cilium ENI 모드로 사이드카 없이 300 파드 기준 77 vCPU·150GB 메모리를 절감하는 멀티 클러스터 네트워킹을 완성했다.
