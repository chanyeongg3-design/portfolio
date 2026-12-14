# AI·LLM 개발 포트폴리오

안녕하세요, **chanyeongg3-design**입니다. 문서 QA에서 **근거를 찾는 단계**와 **찾은 근거로 답하는 단계**를 나눠 평가하고, 정확도와 지연을 함께 비교해 설계를 결정했습니다.

| 프로젝트 | 문제와 해결 | 검증된 Before → After |
| :--- | :--- | :--- |
| **[기업 공시 QA](projects/findart-qa/README.md)** · 2026.12 | 대상 기업이 모호하거나 표의 단위·각주가 잘리면 수치 답변이 틀렸습니다. 확인 질문, 하이브리드 검색, 표·각주를 보존하는 문맥 조립을 결합했습니다. | **완전 충족률 61.7% → 70.8%** (+9.2%p, Dev 120, 74 → 85문항) |
| **[해운 문서 RAG Q&A](projects/shipping-rag/README.md)** · 2026.11 | 관련 PDF를 찾아도 정확한 페이지를 놓쳤습니다. 의미 검색과 키워드 검색의 후보를 합치고, 질문과 후보를 다시 비교해 순서를 바꿨습니다. | **페이지 Recall@5 61.9% → 67.6%** (+5.7%p, 동일 56문항) |

## 기업 공시 QA · findart-qa

- **내 기여:** 4인 팀에서 데이터 분석, QLoRA 실험, 검색·확인질문 비교, 최종 문맥 조립, Dev 120·Test 200 평가를 맡았습니다.
- **선택과 검증:** 짧은 청크를 쓰자 정답 문서 포함률은 77.5% → 90.0%로 올랐지만, 표의 행·각주가 누락돼 답변 점수는 61.7% → 60.0%로 떨어졌습니다. 검색은 유지하고 문맥을 넓게 조립하자 요구 항목 누락이 **30 → 11건**으로 줄었습니다. 회사명 강제 필터는 최종 점수 개선이 없어 제외했습니다.
- **속도와 품질:** Test 200에서 동일 문맥을 넣고 비교했을 때, 완전 충족 건수는 Base 직답 118건 → `v14` 2단계 추론 **125건**(각 200문항), 평균 지연은 **9.9초 → 36.6초**였습니다. 확인 질문에는 정확한 회사가 제공된 평가 조건입니다.

[시연 영상](https://github.com/user-attachments/assets/ec8c9a02-53e1-4091-808a-79bb08ab0455) · [실험 코드](https://github.com/kant-finetuning-team3/findart-qa/tree/HEAD/experimentals/chanyeongg3-design) · [Dev 원본](https://github.com/kant-finetuning-team3/findart-qa/blob/main/experimentals/chanyeongg3-design/rag_v14/WIDE_TOP3_DECISION_REPORT.md) · [Test 원본](https://github.com/kant-finetuning-team3/findart-qa/blob/main/experimentals/chanyeongg3-design/rag_v14/TEST200_WIDE_TOP3_REPORT.md) · [실패와 검증 기록](projects/findart-qa/retrospective.md)

## 해운 문서 RAG Q&A · shipping-rag

- **내 기여:** 4인 팀에서 PDF 50개(약 3,750쪽)의 검색 모듈 3종과 페이지·문서 단위 평가기를 구현했습니다.
- **선택과 검증:** 같은 인덱스·질문에서 Hybrid만 적용하자 페이지 Recall@5가 **61.9% → 59.6%**로 떨어졌습니다. 후보를 재정렬하자 **67.6%**로 올라갔습니다. 한국어 토큰화 교체는 차이가 작아 적용하지 않았습니다.
- **속도와 한계:** 리랭킹 처리 시간은 GPU에서 약 **1.3초/질문**이었습니다. 팀은 답변 문맥을 k=10으로 정했지만 k=20과 최종 답변 품질·비용을 직접 비교하지는 않았습니다. 표의 수치는 **검색 재현율**이지 답변 정확도가 아닙니다.

[실행 가이드와 코드](https://github.com/kant-proj3-team3/shipping_rag) · [내 검색·평가기 PR](https://github.com/kant-proj3-team3/shipping_rag/pull/19) · [검색 평가 보고서](https://github.com/kant-proj3-team3/shipping_rag/blob/39a8410305e3f8ada258c8f85516bd6f2e820829/packages/retrieval/report/retrieval_quality_report.md) · [실패와 검증 기록](projects/shipping-rag/retrospective.md)

> 수치는 평가 환경에서 측정한 결과이며 운영 지표가 아닙니다. 이 페이지에는 원본 질문·문서, 인증 정보 대신 공개 산출물과 집계 수치만 담았습니다.
