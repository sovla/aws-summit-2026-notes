# AIOps & 옵저버빌리티

> 장애 판단 30분→1분, 운영자를 실행자에서 감독자로 전환

## 핵심 인사이트
- **통계 모델 + LLM 증류**: 넥슨은 18만 개 통계 모델로 탐지 → LLM으로 의미론적 증류 → 알람 1/3, 리콜 100% (43)
- **단일 에이전트가 충분할 수 있다**: 요기요는 멀티보다 단일 에이전트가 더 효과적 (24)
- **LLM Observability**: 기존 APM으로는 비결정적 LLM 출력 감지 불가, TTFT·TPOT·TPS 필수 (D2_20)
- **머신데이터 통합이 선결 조건**: 보안·시스템·앱 데이터를 먼저 통합해야 에이전트가 올바른 판단 (34)
- **프로덕션 에이전트 3대 필수**: 옵저버빌리티 + 평가 자동화 + 세션 격리 (D2_15)

## 세션 목록

| # | 세션 | 기업 | 한 줄 요약 |
|---|------|------|-----------|
| 03 | [삼성전자 에이전틱AI AIOps](../sessions/day1/03_삼성전자_에이전틱AI_AIOps.md) | 삼성전자 | 21억 사용자, 3분 장애 분석, 2028 자율 운영 로드맵 |
| 24 | [요기요 AIOps SRE](../sessions/day1/24_요기요_AIOps_SRE.md) | 요기요 | 단일 에이전트로 콘솔 탐색 20분→1분, ElastiCache 55%↓ |
| 25 | [야놀자 MultiAgent](../sessions/day1/25_야놀자_MultiAgent_BedrockAgentCore.md) | 야놀자 | 비타 플랫폼, 교차 도메인 근본 원인 분석 5분 이내 |
| 34 | [Splunk machinedata](../sessions/day1/34_Splunk_machinedata.md) | Splunk | S3 기반 Machine Data Lake, 인제스트 비용 없는 전사 가시성 |
| 43 | [넥슨 에이전틱Ops](../sessions/day1/43_넥슨_에이전틱Ops.md) | 넥슨 | 59개 게임, 18만 통계 모델 + 멀티에이전트, 장애 30분→1분 |
| D2_10 | [삼성전자 21억 AIOps](../sessions/day2/D2_10_삼성전자_21억_에이전틱AIOps.md) | 삼성전자 | POC 50%→85% 정확도, US 리전 장애 2시간 선제 탐지 |
| D2_15 | [LG전자 AgentCore](../sessions/day2/D2_15_LG전자_AgentCore.md) | LG전자 | ThinQ 장애 30분→3분, "런타임은 빌리고 두뇌는 소유" |
| D2_20 | [WhaTap LLM Observability](../sessions/day2/D2_20_WhaTap_LLM_Observability.md) | WhaTap | TTFT·TPOT·TPS 기반 3계층 풀스택 관측 |
| D2_34 | [당근 CJ올리브영 서버리스온콜](../sessions/day2/D2_34_당근_CJ올리브영_서버리스온콜.md) | 당근/CJ올리브영 | 서버리스 온콜 발신 실패율 0%, SLI 모니터링 |

## AIOps 성숙도 모델 (삼성전자 기준)
```
2024: 수동 대응 (사람이 로그 분석)
2025: AI 보조 (에이전트가 원인 추천)
2026: AI 주도 (에이전트가 분석·조치 제안)
2028: 자율 운영 (에이전트가 자동 복구)
```

## 모니터링 지표 체크리스트 (D2_20 기반)
| 계층 | 핵심 지표 |
|------|----------|
| **LLM** | TTFT (첫 토큰), TPOT (토큰 간격), TPS (초당 토큰) |
| **APM** | 레이턴시, 에러율, 트레이스 |
| **RUM** | 사용자 체감 응답 시간 |
| **GPU** | 유틸리제이션, VRAM, 큐 대기 |
