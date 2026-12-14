# 해운 문서 RAG Q&A · 문서가 아닌 정확한 페이지 찾기

**4인 팀 · 2026.11.05~11.13 · 내 담당: 검색 모듈 3종, 근거 평가기, 검색 품질 비교**

[포트폴리오 홈](../../README.md) · [팀 실행 가이드](https://github.com/kant-proj3-team3/shipping_rag) · [내 검색 평가 보고서](https://github.com/kant-proj3-team3/shipping_rag/blob/39a8410305e3f8ada258c8f85516bd6f2e820829/packages/retrieval/report/retrieval_quality_report.md) · [실패와 회고](retrospective.md)

## 문제와 직접 맡은 일

해운 PDF 50개(약 3,750쪽)에서 근거를 찾아 문서명과 페이지를 붙이는 Q&A 서비스입니다. **문서가 맞아도 페이지가 틀리면 사용자가 답변 근거를 확인하기 어렵다**는 점에 집중했습니다.

- **내 기여:** Dense, Hybrid, Hybrid + Rerank를 같은 인터페이스로 구현하고, 페이지·문서 단위를 나눠 채점하는 평가기와 비교 보고서를 작성했습니다.
- **팀 기여:** PDF 청킹과 인덱스 구축, 답변 생성·검증, API·화면 구현은 다른 팀원 담당입니다. 아래 수치는 제 검색 모듈의 성능이며 팀 챗봇의 답변 정확도가 아닙니다.

## 내가 내린 설계 결정

1. **기준선:** 다국어 E5 임베딩과 Qdrant의 Dense 검색으로 표현이 달라도 의미가 가까운 청크를 찾았습니다.
2. **후보 보완:** 고유 용어를 정확히 찾는 BM25를 추가하고, 점수 스케일이 다른 두 검색기의 후보를 점수 합산 대신 순위 기반 RRF로 결합했습니다. 15,053개 청크는 기존 텍스트로 메모리 인덱스를 만들어 색인·청킹 팀과의 계약을 바꾸지 않았습니다.
3. **정밀 재정렬:** CrossEncoder가 질문과 청크를 함께 읽도록 하되 전체 문서가 아니라 RRF 상위 50개에만 적용해 추가 연산을 제한했습니다. 후보 50개와 RRF 상수 60의 최적 여부는 이 데이터에서 검증하지 않았습니다.

![해운 PDF 검색 모듈 구조도](assets/retrieval-pipeline.png)

## Before → After · 동일 56문항

같은 임베딩·인덱스·질문으로 세 검색 방식을 비교했습니다. 60문항 중 근거 그룹이 없는 4문항은 제외했고, 채점 대상은 **56문항·178개 근거 그룹**입니다. Hit@5는 근거 그룹을 하나 이상 찾은 비율, Recall@k는 상위 k개가 찾은 정답 근거 그룹의 비율입니다.

| 검색 방식 | 페이지 Hit@5 | 페이지 Recall@5 | 페이지 Recall@10 |
| :--- | ---: | ---: | ---: |
| Before · Dense | 91.1% | 61.9% | 68.9% |
| 중간 실험 · Dense + BM25 + RRF | 87.5% | 59.6% | 70.0% |
| After · Hybrid + CrossEncoder 재정렬 | **96.4%** | **67.6%** | **76.5%** |

기준선 대비 **페이지 Recall@5 +5.7%p**, **Hit@5 +5.3%p**를 기록했습니다. 리랭킹은 GPU 비교 실행에서 질문당 약 **1.3초**로 검색 시간의 대부분을 차지했고, CPU에서는 **8~17초/질문**이었습니다. [같은 인덱스와 질문으로 실행한 팀 평가 보고서](https://github.com/kant-proj3-team3/shipping_rag/blob/39a8410305e3f8ada258c8f85516bd6f2e820829/packages/retrieval/report/retrieval_quality_report.md)에서 k별 원본 표와 시간 측정 조건을 확인할 수 있습니다.

![페이지·문서 단위 검색 평가 비교](assets/retrieval-results.png)

## 실패·예외를 어떻게 확인했나

- **Hybrid 단독은 채택하지 않음:** 문서 단위 Recall@5는 72.6% → 73.6%로 올랐지만, 페이지 단위는 **61.9% → 59.6%**로 떨어졌습니다. 지표를 나눠 본 덕분에 문서 적중을 페이지 적중으로 오해하지 않았습니다.
- **토큰화 교체는 제외:** 최종 방식의 페이지 Recall@10은 regex 76.5%, 조사 기반 76.8%, Kiwi 76.4%였습니다. 개선 폭이 작아 기존 regex를 유지했습니다.
- **실패와 미채점을 구분:** 평가기는 근거가 없는 문항과 검색 호출 실패를 별도로 기록하고 집계 시 건수를 함께 보고합니다. 인덱스와 골든셋 지문을 남겨 서로 다른 입력의 점수를 같은 실험처럼 비교하지 않도록 했습니다.

## k 선택: 최종 k=10 (근거의 범위 구분)

팀은 페이지 Hit@10이 98.2%에 도달한 검색 결과와 백엔드 문맥 제한을 참고해 k=10을 선택했습니다. k=20에서 검색 Recall이 더 높았지만 **k=10과 k=20의 실제 답변 품질, 토큰·비용, 생성 지연은 직접 비교하지 않았습니다.** 비용 절감이나 최적값으로 주장하지 않습니다.

## 작동하는 결과물과 내 기여 확인

| 평가자가 확인할 것 | 공개 산출물 |
| :--- | :--- |
| 챗봇 실행 | [팀 README의 Docker 실행 가이드](https://github.com/kant-proj3-team3/shipping_rag#2-실제-구현으로-실행-docker) · 색인 완료 후 문서명·페이지 출처가 표시되는 QA 흐름 확인 |
| 내가 구현한 모듈 | [Dense 구현](https://github.com/kant-proj3-team3/shipping_rag/pull/8) · [Hybrid 구현](https://github.com/kant-proj3-team3/shipping_rag/pull/10) · [리랭커 구현](https://github.com/kant-proj3-team3/shipping_rag/pull/16) · [근거 평가기](https://github.com/kant-proj3-team3/shipping_rag/pull/19) |
| 비교 근거 | [팀 평가 보고서](https://github.com/kant-proj3-team3/shipping_rag/blob/39a8410305e3f8ada258c8f85516bd6f2e820829/packages/retrieval/report/retrieval_quality_report.md) · [실험과 한계 회고](retrospective.md) |
