# FinDart QA | 기업 공시 질의응답

**김찬영** · LLM 실험 실행 및 결과 검증 · 4인 팀 · 2026.11.27 ~ 2026.12.11

[PDF로 보기](FinDart_QA_Portfolio.pdf) · [PowerPoint 다운로드](https://github.com/chanyeongg3-design/portfolio/raw/main/projects/findart-qa/FinDart_QA_Portfolio.pptx) · [시연 영상](https://github.com/user-attachments/assets/ec8c9a02-53e1-4091-808a-79bb08ab0455) · [실험 회고](retrospective.md) · [포트폴리오 홈](../../README.md)

**정답 문서를 똑같이 108번 찾았는데, 왜 한쪽은 13문항을 더 맞혔을까?** 공시 원문을 얼마나 넓게 전달하느냐에 따라 모델이 표의 단위와 각주까지 읽을 수 있는지가 달라졌습니다. 저는 같은 질문에 대한 답변을 비교해 어느 단계에서 정보가 빠졌는지 확인했습니다.

![HMM 컨테이너 부문 매출액 질문, 벌크 부문 후속 질문과 사업보고서 원문 표](images/hmm-demo.png)

시연에서 사용자가 HMM의 컨테이너 매출액을 묻자 서비스는 **10,147,727백만원**이라고 답합니다. 오른쪽 표의 해당 행과 열 제목을 함께 읽어야 금액을 검산할 수 있습니다.

## 내가 맡은 일

AI 도구가 대부분의 코드를 작성했습니다. 저는 Qwen3-14B 기반 실험을 실행하고 모델별 답변, 오류 유형과 추론 시간을 비교했습니다. 결과를 정리한 변경 요청 4건을 팀 저장소에 공유했고 팀이 모두 반영했습니다. 서비스 화면과 최종 모델 학습 및 배포는 팀 성과입니다.

## 검색한 공시를 얼마나 넓게 전달할까?

검색 증강 생성(RAG)은 질문에 맞는 문서를 찾아 모델이 그 내용을 근거로 답하게 하는 방식입니다. 개인 실험에서는 키워드 검색(BM25)과 의미 검색(BGE-M3)을 결합한 뒤 관련도 순으로 공시를 다시 정렬했습니다. 회사명을 되묻는 경우에는 사용자가 정확한 회사명을 알려준다고 가정했습니다.

같은 팀 모델 v14와 개발용 120문항으로 세 가지 입력 구성을 비교했습니다.

| 평가 항목 | 기본 문서 3개 | 검색 후 짧은 조각 4개 | 표와 각주를 포함한 넓은 발췌 |
|---|---:|---:|---:|
| 정답 문서 포함 | 93건 | 108건 | 108건 |
| 답변 근거 충분 | 101건 | 98건 | 111건 |
| 답변 완전 충족 | 74건 (61.7%) | 72건 (60.0%) | **85건 (70.8%)** |
| 요구 항목 누락 | 24건 | 30건 | 11건 |
| 평균 추론 시간 | 35.69초 | 28.03초 | 35.89초 |

포트폴리오 홈은 기본 방식과 넓은 발췌를 비교합니다. 발표자료에서는 검색 방식이 같은 오른쪽 두 열을 비교했습니다. 넓은 발췌에서 항목 누락이 19건 줄었지만 평균 추론 시간이 7.86초 늘었습니다. 발췌 길이와 구성이 함께 달라져 표 보존만의 효과는 구분하기 어렵습니다.

[개발 평가 원본](https://github.com/chanyeongg3-design/findart-qa/blob/main/experimentals/chanyeongg3-design/rag_v14/WIDE_TOP3_DECISION_REPORT.md) · [검색 실험 #33](https://github.com/kant-finetuning-team3/findart-qa/pull/33) · [최종 비교 #38](https://github.com/kant-finetuning-team3/findart-qa/pull/38)

## 공시 원문을 직접 제공한 두 실험

완전 충족은 채점 기준에서 요구한 필수 내용을 모두 만족한 답변입니다. 두 실험은 각각 다른 200문항과 채점 모델을 사용해 각 행 안에서 비교했습니다.

| 실험 | 완전 충족 | 함께 확인한 변화 |
|---|---:|---|
| [프롬프트 초기 버전과 V6 비교 #12](https://github.com/kant-finetuning-team3/findart-qa/pull/12) | 108건에서 122건 | 단위 오류는 9건에서 0건으로 줄었지만 항목 누락은 24건에서 31건으로 늘었습니다. |
| [기본 모델과 Model E 비교 #22](https://github.com/kant-finetuning-team3/findart-qa/pull/22) | 70건에서 100건 | 오답 교정 403건과 기존 정답 157건을 학습했습니다. 개발용 90문항에서는 완전 충족이 2건 늘었고 미흡도 4건 늘었습니다. |

## 팀이 채택한 방식

팀은 H5 Balanced v6와 v14를 결합해 정답 회사명을 추가로 제공하지 않고 200문항 중 **125건(62.5%)**을 완전히 충족했습니다. 개인 실험도 125건이었지만 52문항에서 정답 회사명을 제공받았습니다. 두 방식의 평가 조건이 달라 같은 실서비스 성능으로 해석할 수 없습니다.

[팀 채택 근거](https://github.com/chanyeongg3-design/findart-qa/blob/main/reports/rag-adoption-decision.md) · [개인 실험 코드](https://github.com/chanyeongg3-design/findart-qa/tree/main/experimentals/chanyeongg3-design)
