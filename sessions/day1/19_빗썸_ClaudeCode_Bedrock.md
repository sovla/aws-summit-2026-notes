# 빗썸이 선택한 안전한 생성형 AI 어시스턴트 도입법: Claude Code on Amazon Bedrock

## 개요
- **발표자/기업**: 마상범 (AWS 금융팀 솔루션스 아키텍트), 고주호 (빗썸 DevOps팀 팀장), 백길선 (빗썸 클라우드 보안팀 팀장)
- **주제**: 국내 대표 가상자산 거래소 빗썸이 금융규제 환경에서 Claude Code를 Amazon Bedrock 기반으로 안전하게 도입한 과정과 보안 거버넌스 설계
- **카테고리 태그**: #에이전틱AI #개발도구 #보안 #금융 #인프라 #거버넌스

## 핵심 내용

- **섀도우 IT 문제와 공식 플랫폼 도입 배경**: 직원들이 개인 계정으로 ChatGPT, Claude 등을 사용하면서 소스 코드·설계 문서 등 민감 정보가 외부 AI 서비스에 노출될 위험이 있었다. 단순 금지가 아니라 더 안전하고 편리한 공식 대안을 제공하는 방향으로 전략을 수립했다.

- **Claude Code on Amazon Bedrock 선택 이유**: Claude Max(개인 구독)는 SSO 미지원·감사 추적 불가, Claude Enterprise는 프라이빗 네트워크 구성과 데이터 처리 리전 통제에 한계가 있었다. Amazon Bedrock은 VPC·Direct Connect 기반 프라이빗 네트워크, 서울 리전 지원, 기존 IAM·CloudTrail 재사용, 멀티모델 유연성을 모두 충족했다.

- **LLM 게이트웨이 자체 구축**: Bedrock 단독으로는 SSO 인증·예산 관리 등 중앙관리 기능이 부족하여 오픈소스 기반 LLM 게이트웨이를 자체 구축했다. 게이트웨이는 API 호환성, SSO·JWT 인증 통합, 허용 모델 기반 라우팅, 팀/개인 단위 비용 관리의 네 가지 역할을 수행한다. 새 버전 배포 시 GitLab SAST 취약점 분석 및 AI 코드 리뷰를 자동 수행하고 보안팀 승인 후에만 프로덕션에 반영된다.

- **AI 보안 거버넌스 5대 기준**: ① 데이터 프라이버시·격리(Bedrock의 학습 재사용 금지 약관 확인), ② 네트워크 보안(Direct Connect + PrivateLink, 인터넷 경로 제로), ③ 접근 제어(SCP로 LLM 게이트웨이 경유 강제, IAM 이중 차단), ④ 감사·모니터링(5개 로그 소스 통합 SIEM), ⑤ AI 리스크 거버넌스(신청·교육·사후 통제 프로세스). 이 다섯 계층은 서로 보완하며 하나라도 빠지면 전체가 흔들린다.

- **도입 성과와 향후 계획**: 3개월 만에 전사 도입을 완료했고, 섀도우 IT 해소·개발 생산성 향상·GitLab MR 자동 코드 리뷰(Claude Opus 전체 컨텍스트 분석)·실시간 비용 가시성을 확보했다. 향후에는 Claude Desktop 코워크, 멀티모델 전략(OpenAI Codex 추가 검토), 개발~배포~운영 전 사이클 AI 자동화 심화를 계획 중이다.

## 기술 스택 / AWS 서비스
- **AWS**: Amazon Bedrock, AWS Direct Connect, AWS PrivateLink, VPC, IAM, SCP, AWS CloudTrail, Amazon CloudWatch, Amazon Aurora PostgreSQL, AWS SSO, AWS Organizations, AWS Control Tower, Amazon Bedrock Guardrails
- **기타**: Claude Code, Claude Desktop, LLM Gateway(오픈소스), GitLab, JWT, SIEM

## 인사이트

- **보안은 제품이 아니라 설계다**: 기존 AWS 운영 모델(IAM, SCP, CloudTrail) 안으로 AI 서비스를 자연스럽게 편입시킴으로써 새로운 보안체계를 별도로 구축하는 부담 없이 3개월 만에 금융권 수준의 통제를 달성했다. 처음부터 보안팀과 공동 설계하는 것이 속도를 오히려 높인다.

- **기술 통제가 정책보다 강하다**: "하지 마세요" 정책 대신 SCP와 IAM으로 기술적으로 할 수 없는 구조를 만들었다. 개인 자격증명으로 Bedrock API를 직접 호출하려 해도 IAM과 SCP 두 레이어에서 동시에 차단된다.

- **AI 활용 노하우를 조직 자산으로 축적하라**: 개인이 잘 활용하는 AI를 넘어 팀 단위 Claude 스킬·프롬프트 카탈로그를 공유하고, 주간 사용 리포트로 조직 전체가 함께 학습하는 AI 활용 플랫폼을 지향해야 한다.

## 한 줄 요약
> 빗썸은 섀도우 IT를 금지하는 대신 Amazon Bedrock 기반 LLM 게이트웨이와 5대 보안 거버넌스를 3개월 만에 구축하여, 금융규제 환경에서도 Claude Code를 전사 공식 AI 도구로 안전하게 운영하는 체계를 완성했다.
