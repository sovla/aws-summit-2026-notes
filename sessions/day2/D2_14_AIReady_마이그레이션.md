# AI-Ready 마이그레이션: AWS Transfrom으로 레거시를 현대화하다

## 개요
- **발표자/기업**: 전소영, 김세진 (AWS 스페셜리스트 SA)
- **주제**: 업계 최초 에이전틱 AI 방식의 통합 마이그레이션·현대화 플랫폼 AWS Transfrom(트랜스폰)의 개념·아키텍처·실제 데모 (VMware 마이그레이션, 코드 현대화)
- **카테고리 태그**: #마이그레이션 #에이전틱AI #AWSTransfrom #레거시현대화 #VMware #메인프레임 #인프라

## 핵심 내용

- **마이그레이션의 진짜 가치: 이동이 아닌 AI 이식 속도**
  글로벌 기업 70%가 클라우드 마이그레이션을 가속화했고, 이전 기업의 71%가 매출을 상승시켰다. 이 시대의 마이그레이션은 단순한 서버 이동이 아니라 AI를 비즈니스에 얼마나 빠르고 저렴하게 이식하느냐의 경쟁이다. 성공적인 마이그레이션을 위한 4대 기둥으로 ① 확장 가능한 인프라와 보안(인프라 비용 66% 절감, 보안 사고 45% 감소), ② 애플리케이션 현대화, ③ 데이터 활용, ④ 파트너 전문성을 제시했다.

- **AWS Transfrom: 단일 에이전틱 AI 플랫폼**
  VMware 마이그레이션·Windows 현대화·메인프레임 코드 변환을 단 하나의 지능형 플랫폼으로 통합했다. 에이전틱 AI 아키텍처는 세 계층으로 구성된다. ① 도메인 작업 멀티에이전트 계층(사용자 에이전트 추가 가능), ② 인텔리전스 기반(Amazon Bedrock Agent Core가 엔진 역할, Knowledge Base·Workspace Manager 실시간 연결), ③ UI 계층(웹앱·IDE·CLI·AWS 콘솔). 채팅 인터페이스로 모든 마이그레이션 과정을 진행하며 Human-in-the-Loop 체크포인트로 자율적 거버넌스를 제공한다. 누적 성과: 156만 시간 수동 작업 제거, 38억 7천만 라인 레거시 코드 자동 변환.

- **4대 워크로드 현대화 (VMware / Windows / SAP / 메인프레임)**
  **VMware**: Broadcom 인수 이후 비용 급등에 대응해 EC2 마이그레이션·인스턴스 최적화·불필요 라이선스 제거를 지원. CSL 사례: 29개 IDC, VM 5천대 → 분석 속도 12배·마이그레이션 속도 10배 향상, 데이터센터 17개 폐쇄, 운영비 30% 절감. **Windows**: .NET 업그레이드·SQL Server→Aurora PostgreSQL 등 풀스택 현대화, 5배 빠른 속도·운영비 최대 70% 절감. 국내 사례(리튬·팀 프론트): .NET 80만 라인을 2주 만에 변환. **SAP**: 7년 연속 ISG 최고 선택, 17년 파트너십·천여 개 성공 사례. **메인프레임**: 코볼 코드 리팩토링까지 완전 자동화, 수년 → 수개월로 단축. 토요타 북미: 코볼 4천만 라인, 모더나이제이션 50%·디스커버리 75%·도메인 지식 추출 90% 가속.

- **에이전틱 루프와 Transfrom Custom(ATX) 데모**
  에이전트는 목표 완수를 위해 생각→도구 호출→결과 평가→재시도의 에이전틱 루프를 반복하며 대화형으로 동작한다. ATX(Transfrom Custom)는 CLI 환경에서 변환 정의서(Transformation Definitions)를 기반으로 코드를 자동 현대화한다. Python 3.9→3.13 업그레이드 데모에서 프로젝트 환경 분석→계획 수립→코드 변환→pytest 자동 실행의 흐름을 보여줬다. 코드 저장소 연동 시 CodeBuild 안에서 ATX 에이전트가 자동 실행되어 카나리 배포(90% 구버전/10% 신버전)로 안전하게 검증도 가능하다.

- **AWS 지원 프로그램 세 가지**
  OLA(평가 단계, 마이그레이션 전문가와 함께 현황 진단), MAP(실제 마이그레이션 가속화 및 비용 절감), MRA(스프린트 형식 역량 강화 동반 전환).

## 기술 스택 / AWS 서비스
- **AWS**: AWS Transfrom (VMware Migration, Windows Modernization, SAP, Mainframe), Amazon Bedrock Agent Core, Amazon EC2, Amazon ECS, Amazon Aurora PostgreSQL, AWS Application Migration Service, Amazon VPC, AWS CloudFormation, AWS CodeBuild, Amazon Identity Center
- **외부 연동**: VMware vCenter/vMotion, SAP, COBOL 코드베이스, GitHub/CodeCommit
- **배포 도구**: AWS CDK, Terraform, IaC

## 인사이트
- **마이그레이션 질문을 바꿔라**: "어떤 모델을 쓸까"가 아니라 "우리 레거시에서 AI로 가는 가장 빠른 경로는 무엇인가"를 물어야 한다. Transfrom은 그 경로를 에이전틱 루프로 자동화한다.
- **에이전틱 루프 + Human-in-the-Loop의 균형**: 에이전트가 계획을 수립하되 웨이브별 컷오버 승인을 사람이 하는 구조는, 자동화의 속도와 거버넌스의 안전성을 동시에 확보하는 실무 패턴이다.
- **코드 현대화는 CI/CD 파이프라인 안으로**: ATX를 CodeBuild에 통합하면 새 코드 커밋 시마다 자동 변환·카나리 배포가 이루어져, 레거시 코드를 점진적으로 현대화하면서 서비스 중단 없이 운영할 수 있다.

## 한 줄 요약
> AWS Transfrom은 에이전틱 AI를 탑재한 업계 최초의 단일 마이그레이션 플랫폼으로, VMware·Windows·SAP·메인프레임 전 워크로드를 채팅 인터페이스와 에이전틱 루프로 자동화하여 수년 걸리던 레거시 현대화를 수개월로 단축한다.
