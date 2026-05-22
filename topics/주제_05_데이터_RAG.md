# 데이터 플랫폼 & RAG & 지식그래프

> "AI 에이전트가 실패하는 이유는 모델이 아니라 데이터가 AI에게 설명할 준비가 안 되어 있기 때문"

## 핵심 인사이트
- **AI Ready 데이터**: 벡터 검색 → 지식 그래프 → 온톨로지 4단계 시멘틱 레이어 (D2_07)
- **GraphRAG**: 금융상품 관계 추론에서 벡터 RAG 대비 정확도 20~40%↑ (15)
- **데이터 메시**: 사일로 플랫폼을 복제 없이 연결, Lake Formation 크로스 계정 공유 (38)
- **SageMaker Catalog**: 메타데이터 자동 큐레이션 + 에이전트가 직접 데이터 탐색 (D2_09)
- **환각 통제**: LLM-as-Judge 교차 평가로 오류율 5~7% → 0.04% (16)

## 세션 목록

| # | 세션 | 기업 | 한 줄 요약 |
|---|------|------|-----------|
| 08 | [GS리테일 AI상품추천](../sessions/day1/08_GS리테일_GSSHOP_AI상품추천.md) | GS샵 | TwelveLabs+Claude 영상 맥락화, 주문 +57.5% |
| 15 | [미래에셋증권 GraphRAG](../sessions/day1/15_미래에셋증권_GraphRAG.md) | 미래에셋증권 | 금융상품 온톨로지 + Neptune + OpenSearch |
| 16 | [매경AX 환각통제](../sessions/day1/16_매경AX_환각통제_스마일샤크.md) | 스마일샤크 | LLM-as-Judge로 환각 0.04% 달성 |
| 26 | [현대자동차 마켓인텔리전스](../sessions/day1/26_현대자동차_AI마켓인텔리전스.md) | 현대자동차 | 일 100만 건 뉴스, 딥 리서치 에이전트 |
| 38 | [SK텔레콤 AI데이터플랫폼](../sessions/day1/38_SK텔레콤_AI데이터플랫폼.md) | SK텔레콤 | 9개 사일로 → 데이터 메시 + 4종 메타데이터 표준 |
| D2_06 | [에이전틱AI 데이터실무](../sessions/day2/D2_06_에이전틱AI_데이터실무.md) | AWS | ReAct 루프 + MCP + 역할 위임 거버넌스 |
| D2_07 | [AIReady Data](../sessions/day2/D2_07_AIReady_Data.md) | AWS | 시멘틱 레이어 4단계 구축 방법론 |
| D2_09 | [SageMaker Catalog](../sessions/day2/D2_09_SageMaker_Catalog.md) | AWS | LLM 자동 큐레이션 + 데이터 에이전트 |
| D2_12 | [SK-AX SageMaker](../sessions/day2/D2_12_SKAX_SageMaker.md) | SK-AX | 3계층 데이터 아키텍처, 셀프서비스 분석 |
| D2_35 | [Kiro Spec CDC 레이크하우스](../sessions/day2/D2_35_Kiro_Spec_CDC_레이크하우스.md) | AWS | 서버리스 CDC + Iceberg, 2주 만에 구축 |

## 데이터 성숙도 단계 (세션들의 공통 프레임워크)
```
Level 1: 키워드 검색 (전통 SQL)
Level 2: 벡터 검색 (임베딩 + RAG)
Level 3: 지식 그래프 (관계 추론)
Level 4: 온톨로지 (도메인 시멘틱 + 추론 규칙)
→ 각 레벨은 대체가 아닌 누적
```
