# Portfolio

안녕하세요, **chanyeongg3-design**입니다. AI·LLM 서비스 개발을 공부하며, KANT 과정에서 팀 프로젝트로 **RAG 검색·문맥 조립 파이프라인 설계, SFT 튜닝, 정량 평가**를 직접 구현하고 검증했습니다. 이 저장소는 그 결과와 과정을 근거와 함께 정리한 포트폴리오입니다.

---

## PROJECT 4 · 기업 공시 QA — RAG 파이프라인 설계 및 SFT 평가 (`findart-qa`)

| 항목 | 내용 |
|---|---|
| 주제 | 한국 상장사 DART 공시(사업보고서·정정신고서·이사회결의 등)에서 근거 표·단위·각주를 보존해 수치와 사실을 정확히 답하는 금융 공시 QA 시스템 (`Qwen3-14B`) |
| 형태 / 기간 | 4인 팀 · 2026.12 |
| 내 담당 | **데이터 선행 분석** · **QLoRA SFT 실험 (`Model A~H`)** · **RAG 6종 + 확인질문(`M1`) + 멀티턴(`MT3`) 벤치마크** · **최종 결합 RAG (`M1_hybrid_wide_top3`) 설계 및 Dev 120 / Test 200 3-Arm 평가** |
| 대표 결과 | ① 무누수 **Dev 120** (`v14 b512g`): 팀 공용 `top3_multidoc` `61.7% (74/120)` → **`M1_hybrid_wide_top3` `70.8% (85/120)` (+9.2%p)**, `in_contexts` `77.5% → 90.0%` · ② **Test 200** 3-Arm 비교 (`M1_hybrid_wide_top3` 동일 입력): `Base (p0lock)` `59.3%` / `v14 (p0lock)` `53.8%` / **`v14 (b512g)` `62.8%`** (`in_contexts 87.5%`, 근거 충분 독해율 `72.3%`) |

> 위 `M1_hybrid_wide_top3` 수치는 `M1` 되묻기 2턴 발동 시 사용자가 대상 회사를 정확히 답했을 때의 상한 성격이며, 모든 채점은 `claude-opus-5-5 medium` (`pure_llm` 6-Anchor) 기준으로 수행했습니다.

- [PROJECT 4 상세 보기](projects/findart-qa/README.md)
- [PROJECT 4 회고: 실패한 시도와 가설 검증](projects/findart-qa/retrospective.md)
- [팀 원본 저장소 (kant-finetuning-team3/findart-qa)](https://github.com/kant-finetuning-team3/findart-qa)

---

## PROJECT 3 · 해운 문서 RAG Q&A (`shipping_rag`)

| 항목 | 내용 |
|---|---|
| 주제 | 해운 PDF 50개(3,750페이지)에서 근거를 찾아 문서명·페이지 출처와 함께 답하는 RAG Q&A. 검색 방식 3종을 같은 조건으로 비교 |
| 형태 / 기간 | 4인 팀 · 2026.11.05 ~ 11.13 |
| 내 담당 | **Retriever 3종**(Naive / Hybrid / Hybrid + Rerank)과 **검색 평가기** |
| 대표 결과 | 동일 조건(같은 인덱스·질문·k=5)에서 Hybrid + Rerank는 Naive 대비 **page Recall@5가 0.619 → 0.676, 약 5.7%p 상승** (채점 56문항) |

> 위 수치는 "정확한 근거 페이지를 검색해 오는 비율"이며, 답변의 정확도가 아닙니다.

- [PROJECT 3 상세 보기](projects/shipping-rag/README.md)
- [PROJECT 3 회고: 실패한 시도와 다음 실험](projects/shipping-rag/retrospective.md)
- [팀 원본 저장소 (kant-proj3-team3/shipping_rag)](https://github.com/kant-proj3-team3/shipping_rag)

---

## 구조

```text
portfolio/
├── README.md                      # 입구 (이 문서)
└── projects/
    ├── findart-qa/
    │   ├── README.md              # PROJECT 4 상세 (내 담당 중심)
    │   └── retrospective.md       # PROJECT 4 회고 · 실패와 개선
    └── shipping-rag/
        ├── README.md              # PROJECT 3 상세
        ├── retrospective.md       # PROJECT 3 회고
        └── assets/                # 구조도·결과 그래프
```

다른 프로젝트는 `projects/` 아래에 폴더를 추가해 이어서 정리할 예정입니다.
