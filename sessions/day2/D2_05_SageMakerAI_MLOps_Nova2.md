# SageMaker AI + 멀티 에이전트로 MLOps 레거시 코드 자동 전환

## 개요
- **발표자/기업**: 김지훈, 최두석 (AWS Professional Services AI/ML Delivery Consultant)
- **주제**: 노트북 수준의 레거시 ML 코드를 멀티 에이전트와 SageMaker AI로 엔터프라이즈급 MLOps 파이프라인으로 자동 전환하는 방법과 하네스 엔지니어링 실험 인사이트
- **카테고리 태그**: #에이전틱AI #MLOps #개발도구 #인프라

## 핵심 내용

- **하네스 엔지니어링 3가지 축**: 에이전트 품질을 높이는 핵심은 ① 가이드(사전 안내, 일관성 확보), ② 센서(사후 감지, 정적 분석), ③ 비용 최적화(멀티 에이전트 역할 재분배)다. 에이전트에 모든 것을 맡기지 말고, 명시적 스키마·인프라 스펙·SDK 규약으로 경계를 설정하는 것이 안정적인 MLOps 자동화의 전제 조건이다.

- **에이전트 일관성 제어 방법**: LLM에게 MLOps 성숙도 진단을 맡길 때, 진단 항목을 정의하지 않은 자유 형태 → 자연어 항목 전달 → JSON 스키마 포맷 → 자료형까지 강제하는 4단계로 강제성을 높일수록 Jaccard 유사도(일관성 지표)가 향상된다. 단, 초기 실험 단계에서는 자율성을 높게 유지해 패턴을 발견하게 하고, 운영 단계에서 점진적으로 강제성을 높이는 접근을 권장했다.

- **SageMaker SDK 기반 정적 분석 (Sensor 하네스)**: SageMaker Pipeline은 Step 클래스로 구성되므로 ① Step 클래스 화이트리스트 검증, ② ARN/URI 정규식으로 하드코딩 탐지, ③ Pydantic 크로스 필드로 SDK 타입·필수값 검증, ④ DAG 속성으로 Step 간 입출력 연결 검증의 4가지 정적 분석을 LLM 호출 없이 0.05초 이내에 수행할 수 있다. 239건 생성 코드 실험에서 이 방식으로 프로비저닝 전에 안티패턴을 사전 차단했다.

- **멀티 에이전트 비용 최적화 — 역할 재분배**: Amazon Nova 2 Light(1M 토큰 컨텍스트 윈도우, Haiku보다 저렴)를 분석 에이전트에 적용하고, 코드 생성처럼 높은 성능이 필요한 SageMaker Migration Expert 에이전트에만 Claude Opus를 사용하도록 역할을 재분배해 성능 유지 + 37% 비용 절감을 달성했다. 에이전트에 과도한 역할 부여(생성 + 진단 동시)를 제거해 단순화한 것이 성공 요인이었다.

- **멀티 에이전트 아키텍처 및 데모**: Supervisor 패턴으로 구성된 5개 에이전트(Code Understanding, MLOps Expert, SageMaker Migration Expert, Infrastructure, Delivery)가 레거시 ML 코드를 분석·생성·인프라 프로비저닝·배포까지 자동 수행한다. 코드 생성 후, 인프라 생성 전, SageMaker 파이프라인 실행 전 3개 지점에 Human-in-the-Loop 게이트를 두었다. 에이전트가 에러를 스스로 읽고 재시작 지점을 판단해 자율 복구한다. 통신사 고객 이탈 예측 레거시 코드를 SageMaker Pipeline(전처리 → HPO → 평가 → 모델 레지스트리 → 배포)으로 원샷 전환하는 데모를 시연했다.

## 기술 스택 / AWS 서비스
- **멀티 에이전트**: Supervisor 패턴 (Claude Opus, Amazon Nova 2 Light), Human-in-the-Loop 게이트
- **MLOps 파이프라인**: Amazon SageMaker AI Pipelines, SageMaker Automatic Model Tuning, SageMaker Model Registry, SageMaker Model Monitor, SageMaker Clarify
- **인프라 자동화**: Amazon ECR, AWS Secrets Manager, VPC Private Subnet, IAM Role (최소 권한)
- **데이터**: Amazon S3, Aurora MySQL, SageMaker Feature Store
- **정적 분석**: AST (Abstract Syntax Tree), Pydantic (크로스 필드 검증), Regex (ARN/URI 패턴)
- **지식 베이스**: MLOps Knowledge Base, SageMaker AI Knowledge Base
- **모니터링**: SageMaker Model Card (평가 지표 자동 기록)

## 인사이트

- **에이전트 일관성은 처음부터 강제하지 말고 점진적으로 높여라**: 초기에는 자율성을 높여 패턴을 발견하게 하고, 운영 단계에서 스키마 강제로 일관성을 확보하는 단계적 접근이 에이전트 개발에서도 애자일 방법론과 동일하게 유효하다.

- **SDK 스펙을 하네스로 활용하면 LLM 없이도 코드 품질을 보장할 수 있다**: SageMaker처럼 SDK 규약이 잘 정의된 서비스에서는 정적 분석만으로 프로비저닝 전에 안티패턴을 차단할 수 있다. LLM 호출 비용 없이 0.05초 이내로 239건 검증이 가능하다는 점은 실무에서 즉시 적용 가능한 패턴이다.

- **비용 최적화의 세 번째 축은 '역할 재분배'**: 멀티 에이전트에서 비용을 줄이려면 저비용 모델로 교체하는 것뿐 아니라, 각 에이전트의 역할 범위를 재설계해 고성능 모델의 사용 범위를 최소화하는 접근이 더 효과적일 수 있다.

## 한 줄 요약
> AWS Professional Services는 MLOps Expert·Code Understanding·SageMaker Migration Expert 등 역할 분리된 멀티 에이전트와 SageMaker SDK 기반 정적 분석 하네스로 레거시 ML 노트북을 엔터프라이즈 MLOps 파이프라인으로 자동 전환하면서 37% 비용 절감과 품질 유지를 동시에 달성했다.
