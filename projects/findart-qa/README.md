# findart-qa · 기업 공시 RAG 파이프라인 설계 및 SFT·종단간 평가

> **핵심 결과**: 무누수 Dev 120 (`v14_a1_postthink_dual b512g`)에서 공용 BM25 기준선(`top3_multidoc`, `61.7%`) 대비 **`M1_hybrid_wide_top3`가 `70.8% (85/120, +9.2%p)`**를 기록했습니다. 이어서 진행한 **`test-200` 3-Arm 최종 비교**에서도 `M1_hybrid_wide_top3` 동일 입력 위에서 `v14 (b512g)`가 **`62.8%`** (`Base p0lock 59.3%`, `v14 p0lock 53.8%`)로 가장 높은 성능을 보였습니다.

[← 포트폴리오 첫 화면](../../README.md) · [회고](retrospective.md) · [팀 원본 저장소](https://github.com/kant-finetuning-team3/findart-qa)

---

## 1. 프로젝트 개요와 내 담당

한국 상장사 DART 공시 원문에서 재무제표 표·단위·각주·이사회 의결 내역을 근거로 정확히 답변하는 **금융 공시 QA 시스템 (`Qwen3-14B`)**입니다. KANT 프로젝트 4, 4인 팀으로 진행했습니다.

팀 전체 작업과 내가 직접 맡아 구현·검증한 영역을 구분하면 다음과 같습니다.

| 구분 | 내용 |
|---|---|
| **내 담당 (`chanyeongg3-design`)** | ① `train-dev` 데이터 선행 분석(질문 모호성·표/단위 구조) · ② QLoRA SFT 튜닝 실험(`Model A~H`, Dev 90) · ③ RAG 6종 토너먼트(`R0~R5`) + 확인질문(`M1`) + 멀티턴(`MT3`) 설계·평가 · ④ 팀 최종 SFT(`v14_a1_postthink_dual`) 기반 Dev 120 검증, **`M1_hybrid_wide_top3`** 설계, 1턴 Hard Filter 검증, **`test-200` 3-Arm 최종 비교** |
| 팀 (내 담당 아님) | 최종 공용 SFT(`v14_a1_postthink_dual`) 학습 및 HF 배포, 공용 `src/rag/`·`src/postthink.py`·`scripts/evaluate.py` 인프라, FastAPI/LangGraph 백엔드(`src/service/`), React SPA(`web/`), Docker/Caddy 배포(`deployment/`) |

---

## 2. 데이터 선행 분석 (`train-dev` 12,016문항 · 767문서)

Test 누수 방지를 위해 `train-dev`만 열어 구조적 병목을 먼저 수치화했습니다.

1. **질문 모호성**: 회사명 명시 `27.6%`, 약칭·계열 `6.5%`, **회사명 완전 누락 `65.9%`** (고유 단서 있음 `29.0%`, 순수 범용 완전모호 **`36.9%`**)
2. **공시 원문 메타데이터·단위 유실 위험**:
   - 본문 자체에 회사명 누락 **`54.4%`**, 공시종류 누락 **`88.9%`**
   - 마크다운 파이프 표 포함 문서 `76.8%` (2단 서브헤더 표 `18.3%`)
   - `(단위: ...)` 표기가 표 내부가 아닌 **표 위쪽에만 존재하는 비율 `52.9%`**

이 분석을 바탕으로 **① 문서 제목 헤더 복원**, **② 표·단위·각주 보존 청킹(`StructureAwareChunker`)**, **③ 모호 질의 확인질문(`M1`)**, **④ 멀티턴 세션 기업 필터(`MT3`)**를 설계했습니다.

---

## 3. 내 핵심 구현 및 실험 여정

### 3.1 QLoRA SFT 실험 (`Model A~H`, Dev 90)
- `unsloth/Qwen3-14B-unsloth-bnb-4bit` 기준 `Dev 90`에서 `Model A~H` (rsLoRA, 2단계 커리큘럼, Minimal-Edit, Replay, Self-distill 혼합) 14개 체크포인트를 `gpt-6.2-sol medium` (`pure_llm` 6-Anchor)로 통일 비교했습니다.
- **`Model E 1ep` (`560건`, `lr=5e-5`)**가 **`46/90 (51.1%)`**로 Baseline(`44/90`, `48.9%`) 대비 약점 버킷 4종을 모두 상회하며 개인 트랙 1위를 기록했습니다.

### 3.2 Stage 1·2 RAG 6종 토너먼트 + 확인질문(`M1`) + 멀티턴(`MT3`)
- **Stage 1 토너먼트 (`Dev 100`)**: `R0_bm25` (`80.0%`), `R1_dense` (`70.0%`), `R2_hybrid_rerank` (`90.0%`), `R3_contextual_parent_child` (`74.0%`), `R4_query_transform` (`74.0%`, `23.41s`), `R5_crag_langgraph` (`75.0%`, `6.12s`)을 동일 조건에서 비교했습니다.
- **구조 청커 + Hybrid Rerank + M1 확인질문 (`M1_hybrid_struct_topk`)**: `Doc in Context` **`97.0%`**, 타사 혼입률 **`20.0%`**, 평균 지연 **`1.23초`**로 1위를 기록했습니다.
- **멀티턴 (`MT3_hybrid_context_p0`, 30세트 75턴)**: 직전 턴 회사명 질의 재작성 + 세션 기업 필터 + Multi-Query RRF를 결합해 `in_contexts` **`93.3%`**, 최종 모델 `v14` 기준 **`42/75 (56.0%)`** (학습셋 6건 제외 무누수 69턴 **`56.5%`**)를 달성했습니다.

### 3.3 최종 결합 RAG (`M1_hybrid_wide_top3`) 설계 및 Dev 120 검증
팀 최종 SFT 모델 **`v14_a1_postthink_dual`** (`aicampusLLM/team03`) 승격 후, `v14_train_ids.json`(529건)을 제외한 **무누수 Dev 120건**에서 `claude-opus-5-5 medium` (`pure_llm` 6-Anchor)으로 4가지 조합을 실측 비교했습니다.

| 조합 (Dev 120, `MAX_SEQ_LENGTH=12288`) | `in_contexts` | Judge `sufficient_coverage` | `요구 항목 누락` | **완전 충족 (`fully_met`)** | 평균 생성 지연 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `Base (p0lock) + top3_multidoc` | 77.5% (93) | 82.5% (99) | 18 | `72 / 120` (**60.0%**) | 10.37s |
| `v14 (b512g) + M1_hybrid` *(Top-4 청크, ~2,965자)* | **90.0% (108)** | 81.7% (98) | 30 | `72 / 120` (**60.0%**) | 28.03s |
| `v14 (b512g) + top3_multidoc` *(BM25 + 10,800자)* | 77.5% (93) | 84.2% (101) | 24 | `74 / 120` (**61.7%**) | 35.69s |
| **`v14 (b512g) + M1_hybrid_wide_top3`** *(최종 결합)* | **90.0% (108)** | **92.5% (111)** | **11** | **`85 / 120` (`70.8%`)** | 35.89s |

- **핵심 돌파**: `M1_hybrid`는 문서 회수율이 `90.0%`로 높았지만 Top-4 청크만 잘라 넣으면서 `요구 항목 누락`이 30건 발생했습니다. 문서 Top-3 선별은 `M1_hybrid`에 맡기고, 지문 조립은 공용 `src/rag.py`의 **10,800자 표·각주 보존 발췌(`focus_table_preserving_excerpt`)**로 결합한 **`M1_hybrid_wide_top3`**에서 `요구 항목 누락`이 **`30 → 11건`(-63.3%)**으로 줄며 **`70.8%` (+9.2%p)**를 달성했습니다.
- **Base vs v14 안전성 확인**: 공용 `top3_multidoc` 기준 근거 부족 시 환각률이 `61.9% → 15.8%`(-46.1%p), `실제 지문 밖 주장`이 `28 → 13건`(-53.6%)으로 크게 감소했습니다.

---

## 4. `test-200` 최종 3-Arm 비교 (`M1_hybrid_wide_top3` 동일 입력)

Dev 120에서 확정된 **`M1_hybrid_wide_top3`** 입력(200문항, `in_contexts 87.5%`)을 고정하고, 3개 모델 모드를 Colab L4에서 추론한 뒤 `claude-opus-5-5 medium` (`pure_llm` 6-Anchor, 600건 전수 `grade_pure_llm` 검증 통과)으로 평가했습니다.

| 조합 (`test-200`, 동일 입력) | 완전 충족 | 부분 / 미흡 / 보류 | **완전 충족률** *(보류 제외)* | 근거 충분 독해율 | 평균 토큰 | 평균 지연 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Base (p0lock, thinking=False)` | 118 | 24 / 55 / 2 | **59.3%** | 67.8% | 115.7 | 9.9s |
| `v14 (p0lock, thinking=False)` | 107 | 23 / 65 / 4 | **53.8%** | 61.5% | 146.8 | 12.7s |
| **`v14 (b512g, 2-Stage Post-Think)`** | **125** | 18 / 53 / 3 | **62.8%** | **72.3%** | 521.5 | 36.6s |

- **1:1 Paired 비교**:
  - `Base (p0lock)` → `v14 (b512g)`: 둘 다 완전 `109`, `Base`만 `9`, **`v14 (b512g)`만 `16`** (+7건 우세)
  - `v14 (p0lock)` → `v14 (b512g)`: 둘 다 완전 `96`, `p0lock`만 `11`, **`b512g`만 `28`** (+17건 우세)
- **해석**: `v14_a1_postthink_dual`은 `p0lock` 직답보다 **`b512g` 2-Stage Post-Think**로 실행할 때 RAG 장문 독해(`72.3%`)에서 진가가 발휘되며, `Base` 대비해서도 최종 정답률 `+3.5%p` 우위를 보였습니다.

---

## 5. 멀티 AI 에이전트 협업 및 실험 자동화 워크플로우

단순히 코드를 생성받는 수준을 넘어, **Antigravity · Claude Code · Codex**를 역할별로 분업하고 검증 게이트를 붙여 **대규모 RAG·SFT 실험(총 1,000건 이상 추론·채점)을 재현 가능하게 자동화**했습니다.

```mermaid
flowchart LR
    A["Antigravity\n(설계 · 로컬 Stage 1 검색\nColab L4 자동화 · 공식 집계)"] -->|고정 inputs.jsonl| B["Colab Pro L4\n(체크포인트 · Resume 추론)"]
    B -->|predictions.jsonl| C["evaluate.py prepare\n(채점 패킷화 · 샤딩)"]
    C -->|병렬 워커 2~12분할| D["Claude Code / Codex\n(단일 심판관 pure_llm 채점\n+ grade_pure_llm 자동 검증)"]
    D -->|VALIDATED JSONL| A
    A -->|AI_HANDOFF_STATE.md| E["에이전트 간 인수인계\n(test-200 3-Arm 이어달리기)"]
```

### 에이전트별 역할 분담
| 에이전트 | 담당 역할 | 실제 수행 내용 |
| :--- | :--- | :--- |
| **Antigravity** | **메인 설계 · 구현 · 오케스트레이션** | `train-dev` 데이터 분석, `M1_hybrid` / `M1_hybrid_wide_top3` / `MT3` 파이프라인 구현, 브라우저 에이전트를 통한 Colab L4 추론·런타임 유지, 공식 `score`/`compare` 집계 및 리포트 작성 |
| **Claude Code (`claude-opus-5-5`)** | **병렬 블라인드 채점 · `test-200` 완주** | Dev 120(`Base`/`v14`/`M1`/`wide_top3`/`Hard Filter`) + `MT3` 75턴 + **`test-200` 3-Arm(600건)**의 `pure_llm` 6-Anchor 병렬 채점 및 `test-200` 최종 실험 실행 |
| **Codex (`gpt-6.2-sol`)** | **초기 SFT·RAG 단일 기준 채점** | SFT `Model A~H` (Dev 90, 14개 체크포인트) 및 초기 Stage 2 RAG 4종(Dev 100) 단일 심판관 채점 |

### AI 협업 과정에서 직접 설계한 품질·재현성 안전장치
1. **단일 심판관 원칙 (Judge Consistency)**: 비교 대상 간 채점 편향을 없애기 위해 한 비교 실험 내에서는 반드시 하나의 Judge 모델(`claude-opus-5-5 medium` 또는 `gpt-6.2-sol medium`)로 통일했습니다.
2. **자동 검증 게이트 (`grade_pure_llm`)**: LLM 채점 출력을 그대로 신뢰하지 않고, 모든 샤드에서 필수 스키마와 원문 인용(`answer_quote`/`evidence`) 검증을 통과해 `VALIDATED N`이 출력될 때만 최종 집계에 반영했습니다.
3. **체크포인트 & Incremental 평가**: Colab L4 장시간 추론 시 Google Drive에 매 1건 `flush()` + `os.fsync()` 및 `done_qids` 자동 이어쓰기(Resume)를 적용해 끊김 손실을 0으로 만들었고, Hard Filter 검증에서는 `context_sha256`가 바뀐 **11건만** 재추론·재채점해 전체 검증 시간을 `~70분 → ~10분`으로 단축했습니다.
4. **에이전트 간 인수인계 문서화 (`AI_HANDOFF_STATE.md`)**: 무누수 격리 규칙, 모델 리비전, `MAX_SEQ_LENGTH=12288` 가드, 산출물 경로를 표준 문서로 남겨 Antigravity에서 Claude Code로 끊김 없이 `test-200` 3-Arm 평가를 이어갈 수 있도록 구성했습니다.

---

## 6. 기술 스택 및 주요 산출물

- **언어 / 프레임워크**: Python 3.12, PyTorch, Unsloth (`4-bit NF4` / `BF16`), PEFT (QLoRA), Hugging Face Transformers
- **검색 / 평가**: Kiwi 형태소 분석기, `rank_bm25`, `BAAI/bge-m3`, `BAAI/bge-reranker-v2-m3`, `pure_llm` 6-Anchor 평가 하네스
- **인프라**: Colab Pro `NVIDIA L4` (체크포인트·Resume 자동화), Git/GitHub PR 협업
- **팀 저장소 내 내 산출물 경로**: `experimentals/chanyeongg3-design/` (`rag_v14/`, `rag/`, `sft/`, `prompt-v0-v6/`)
