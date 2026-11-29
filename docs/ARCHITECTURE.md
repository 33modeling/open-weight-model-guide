# 자료 체계 구조 (ARCHITECTURE)

이 저장소가 무엇을 근거로 어떤 판단을 내리게 설계된 자료인지, 문서들이 어떤 순서로 맞물리는지를 정리합니다.
개별 수치의 스키마와 검산은 [CODE.md](CODE.md), 실제 사용 절차는 [USAGE.md](USAGE.md)에 있습니다.

> 이 문서는 기존 문서를 요약하지 않습니다. 기존 문서에 흩어져 있는 **판단 구조**를 밖으로 꺼내 놓은 지도입니다.
> 작성 기준: 저장소 상태 커밋 `4557a83` (2026-08-04), 문서 작성일 2026-08-24.

## 1. 이 자료가 푸는 문제

오픈웨이트 LLM을 자체 하드웨어에 올리려 할 때 실무에서 막히는 지점은 모델 품질 순위가 아니라 다음 세 가지입니다.

1. **"내 GPU에 이 체크포인트가 실제로 올라가는가"** — 파일 크기가 명목 VRAM보다 작다는 것만으로는 답이 되지 않습니다. KV cache, CUDA context, activation, 통신 버퍼, allocator fragmentation이 같은 메모리를 쓰기 때문입니다.
2. **"올라간다면 어떤 포맷·엔진으로 올려야 하는가"** — 같은 파일이라도 GPU 세대가 그 정밀도의 kernel을 네이티브로 지원하는지에 따라 결과가 완전히 달라집니다. A100의 FP8, Hopper의 FP4, CDNA 3의 CUDA 전용 양자화 커널이 대표적인 함정입니다.
3. **"추론이 아니라 학습이면 얼마나 드는가"** — 추론 메모리와 학습 상태(state) 메모리는 자릿수가 다릅니다.

저장소는 이 세 질문을 **하드웨어 구성을 행(row)으로 고정한 표**로 환원해서 답합니다.
GPU 라인업이 계속 늘어나도 표에 행 하나만 추가하면 되도록 설계했다는 원칙이 README와 `training-sizing.md` 양쪽에 명시되어 있습니다.

## 2. 자료의 성격과 실측 규모

이 저장소는 **소프트웨어 프로젝트가 아니라 의사결정용 자료 모음**입니다. 빌드 산출물, 테스트, 패키지 매니페스트, CI가 없습니다.
루트에 있는 것은 `README.md`, `LICENSE`(MIT, 33modeling), 그리고 markdownlint 설정(`.markdownlint-cli2.jsonc` — MD013·MD060 비활성, MD024는 `siblings_only`)뿐입니다.

실측한 규모입니다.

| 항목 | 실측값 | 세는 방법 |
|---|---:|---|
| Markdown 문서 | 24개 (이 문서 3종 추가 후 27개) | `find . -name '*.md' -not -path './.git/*'` |
| 총 단어 수 | 20,591 단어 | `wc -w` 합계 |
| 표 | 74개 | 헤더 구분선(`\|---\|`) 기준 |
| 표 데이터 행 | 521행 | 구분선 다음의 연속 표 행 |
| 실행 스크립트 | 5개 / 588줄 | `docs/uncensored-large-models/scripts/*.sh` |
| 외부 URL | 429회 참조 / 고유 139개 | 정규식 추출 후 `sort -u` |
| Hugging Face 링크 비중 | 332 / 429 (77.4%) | 호스트별 집계 |

단어 수 분포는 다음과 같습니다. 표준 7종(과제에서 지목된 코어 문서)이 9,821 단어로 전체의 47.7%입니다.

```text
README.md                      1,629  ( 7.9%)
docs/ 코어 7종                  9,821  (47.7%)   model-options 2,281 · hardware-matrix 2,188
                                                 engine-selection 1,579 · memory-sizing 1,041
                                                 coding-matrix 1,018 · training-sizing 934 · sources 780
docs/serving/ 4종               4,179  (20.3%)
docs/uncensored-large-models/   3,315  (16.1%)   문서 6종 + 스크립트 5개
docs/best-pick/ 5종             1,129  ( 5.5%)
docs/upcoming/ 1종                518  ( 2.5%)
──────────────────────────────────────
합계                           20,591
```

**판정: 자료 모음이 본체이고, 실행 코드는 부속입니다.** 스크립트 588줄은 전체의 일부이며 그나마 `uncensored-large-models` 한 디렉터리에만 있습니다.
나머지 문서의 명령들은 실행 파일이 아니라 문서 안의 코드 블록(복사해서 쓰는 시작점)입니다.
따라서 이 저장소를 읽을 때는 "코드가 무엇을 하는가"가 아니라 **"어떤 수치가 어디서 왔고 어떤 판정 규칙에 걸리는가"**를 따라가야 합니다.

## 3. 판단 흐름

저장소 전체는 하나의 파이프라인으로 읽을 수 있습니다. 각 단계에서 답이 안 나오면 앞 단계로 되돌아가 후보를 바꾸는 구조입니다.

```text
[0] 요구사항 확정
     용도(코딩/범용/멀티모달) · 목표 context · 동시 요청 수 · 추론인가 학습인가
        │
        ├─ 학습이면 ────────────────────────────► training-sizing.md 로 분기 (7절에서 설명)
        │
        ▼
[1] 모델 후보 좁히기                     model-options.md
     크기 순 정리 표(29행)에서 "추천 최소 구성"이 내 GPU 이하인 행만 남긴다
     계열별 절에서 활성 파라미터·context·라이선스 확인
        │  코딩 전용이면 coding-matrix.md 로 우회(벤치마크 기준이 다름)
        ▼
[2] 하드웨어 적합성 판정                 hardware-matrix.md
     §전제의 "실용 가중치 예산"과 체크포인트 크기를 비교
     구성별 표에서 ✅ / △ / 🧪 / ❌ 판정과 조건을 읽는다
        │  판정이 △ 이상이면 다음, ❌면 [1]로 복귀해 더 작은 포맷 선택
        ▼
[3] 엔진 결정                            engine-selection.md
     GPU 세대 · 모델 구조(MoE/dense) · NVLink 유무 · 워크로드(prefix 반복 여부)
     기능 비교표(15행)로 TP/PP/EP·prefix cache·GGUF 지원 확인
        ▼
[4] 메모리 재검산                        memory-sizing.md
     이론 하한 → 실제 파일 → 실용 예산 → KV·context 여유
     "들어간다/안 들어간다"가 아니라 목표 context·동시성·latency 3항목으로 판정
        ▼
[5] 실행 명령                            serving/README.md → serving/{llama-cpp,vllm,sglang}.md
     GPU 구성별 바로가기(18행)에서 앵커로 이동, 짧은 context·concurrency 1로 적재부터
        ▼
[6] 한 개만 고르고 싶을 때               best-pick/*.md
     구성별 "지금 가장 강한 것 하나" — 순위와 적합성 표
```

이 흐름에서 **`sources.md`는 어느 단계에도 속하지 않고 [1]~[4]의 모든 수치를 뒤에서 받칩니다.**
그리고 `upcoming/`은 [1]의 미래 입력, `uncensored-large-models/`는 [1]~[5]를 커뮤니티 파생 모델로 한 번 더 돌린 병렬 트랙입니다.

## 4. 문서 7종의 역할 분담

과제에서 지목한 표준 7종은 서로 겹치지 않는 역할을 맡습니다. 겹쳐 보이는 곳은 **관점이 다른 것**입니다.

| 문서 | 한 줄 역할 | 답하는 질문 | 표 / 행 |
|---|---|---|---:|
| [model-options.md](model-options.md) | 카탈로그 — 무엇이 존재하는가 | "쓸 수 있는 체크포인트와 그 크기는?" | 5표 / 55행 |
| [hardware-matrix.md](hardware-matrix.md) | 판정기 — 내 하드웨어에 맞는가 | "이 GPU 구성에서 되는가, 조건은?" | 8표 / 73행 |
| [coding-matrix.md](coding-matrix.md) | 코딩 전용 렌즈 | "코드 작업만 기준이면 1순위는?" | 3표 / 27행 |
| [engine-selection.md](engine-selection.md) | 엔진 선택기 | "vLLM/SGLang/Ollama/llama.cpp 중 뭘?" | 7표 / 45행 |
| [memory-sizing.md](memory-sizing.md) | 계산법 — 왜 그 판정인가 | "VRAM 숫자는 어떻게 나오는가?" | 7표 / 37행 |
| [training-sizing.md](training-sizing.md) | 학습 자원 분기 | "파인튜닝에 몇 장이 필요한가?" | 8표 / 29행 |
| [sources.md](sources.md) | 근거 — 수치가 어디서 왔는가 | "이 숫자를 믿어도 되는가?" | 0표 (링크 목록) |

역할 분담이 헷갈리기 쉬운 세 쌍을 명시합니다.

- **model-options vs hardware-matrix**: 전자는 *모델을 행*으로 두고 크기를 나열합니다. 후자는 *GPU 구성을 열*로 두고 같은 모델에 판정 기호를 붙입니다. 같은 397B INT4 235.7GB라는 사실이 앞에서는 카탈로그 한 줄, 뒤에서는 `2장 ❌ / 4장 ✅ / 8장 ✅`가 됩니다.
- **hardware-matrix vs coding-matrix**: 전자는 범용 적재 가능성입니다. 후자는 **적재 가능한 것 중 코딩 성능만으로 다시 정렬**한 것이라 1순위가 달라집니다. 예를 들어 8×A100의 "단일 대형 모델" 픽인 397B는 자사 보고 코딩 성적이 15분의 1 크기인 3.6-27B와 사실상 같다는 단서가 coding-matrix에만 붙어 있습니다.
- **memory-sizing vs hardware-matrix §전제**: 전자는 예산을 *만드는 법*(GPU당 예약값 → 구성별 예산), 후자는 그 결과를 *가져다 쓰는* 표입니다. 두 표의 숫자는 동일한 계산에서 나옵니다(CODE.md 4.2절에서 재계산으로 확인).

## 5. 확장 디렉터리 4종

코어 7종 밖에도 저장소 단어 수의 44%가 있습니다. 이들은 코어를 대체하지 않고 **특정 축으로 깊게 판 것**입니다.

| 디렉터리 | 축 | 코어와의 관계 |
|---|---|---|
| `serving/` (4종, 4,179단어) | 실행 명령 | hardware-matrix·coding-matrix의 각 행이 여기 앵커로 연결됩니다. 판정 → 명령의 마지막 한 칸 |
| `best-pick/` (5종, 1,129단어) | "하나만 고른다면" | 코어가 목적별로 여러 행을 제시하는 것과 정반대. 6×H100·8×H100·16×H100·8×MI300X 4개 구성만 다룹니다 |
| `uncensored-large-models/` (6종+스크립트 5, 3,315단어) | 커뮤니티 파생 모델 | 코어 구조(카탈로그·하드웨어 매트릭스·서빙·출처)를 **그대로 복제**한 병렬 트랙. 유일하게 실행 스크립트를 가집니다 |
| `upcoming/` (1종, 518단어) | 아직 안 나온 모델 | Qwen3.8 준비 문서. 공개 시 수정할 파일을 순서까지 지정한 뒤 **자기 자신을 삭제**하도록 설계 |

`uncensored-large-models/`가 코어 구조를 복제한 것은 우연이 아닙니다. 근거의 성격이 다르기 때문입니다.
코어는 개발사 공식 저장소를 우선하지만, 파생 모델은 업로더 자체 보고치만 있어 "refusal·KL·benchmark 수치는 독립 결과로 취급하지 않는다"는 규칙을 별도 `sources.md`에 따로 두어야 했습니다.
**두 트랙의 수치를 섞으면 안 된다는 것이 이 분리의 요점입니다.**

## 6. 문서 관계 지도

실제 상대 링크를 추출해 그린 연결도입니다. 모든 상대 경로 링크가 실존 파일을 가리키는 것은 확인했습니다(깨진 내부 링크 0건).

```text
                                README.md
                                    │  (문서 목록 + 구성별 대표 시작점 8표)
        ┌───────────┬───────────┬───┴───────┬───────────┬──────────────┐
        ▼           ▼           ▼           ▼           ▼              ▼
  coding-matrix  hardware-   engine-    model-      memory-      training-
      .md        matrix.md  selection    options     sizing        sizing
        │           │  ▲        .md        .md        .md           .md
        │           │  │         │          │          │
        │  ┌────────┘  └─────────┼──────────┘          │
        │  │  (상호 참조: 27B vs 35B-A3B 결정표, 4×A100 M2.7,
        │  │   §8×H100 목적별 표, 벤치마크 비교표 앵커)
        ▼  ▼                     ▼
     serving/README.md ──────────┴───► serving/llama-cpp.md
        │  (GPU 구성별 바로가기 18행, 앵커 21개 전부 유효)  serving/vllm.md
        │                                                 serving/sglang.md
        ▼
     best-pick/README.md ──► 6xh100 · 8xh100 · 16xh100 · 8xmi300x
        │   └─ 역참조: ../model-options.md, ../hardware-matrix.md,
        │              ../memory-sizing.md, ../engine-selection.md, ../serving/*
        ▼
     upcoming/qwen3.8.md ──► (공개 시 수정 대상으로 model-options → README →
                              hardware-matrix → best-pick → sources 순서 지정)

     uncensored-large-models/README.md ──► catalog · hardware-matrix · serving
                                          · rtx-4090 · sources · scripts/*.sh
        (코어를 참조하지 않는 독립 트랙. 코어 쪽에서는 model-options.md와
         README.md가 이 디렉터리를 한 번씩 가리킴)

     sources.md ◄──── 코어 전 문서의 수치가 근거로 삼는 종착점
                      (단, best-pick의 외부 순위 인용은 여기에 등재되어 있지 않음)
```

## 7. 학습 분기가 따로 있는 이유

`training-sizing.md`만 다른 축을 씁니다. 나머지 문서가 **체크포인트 파일 크기**를 입력으로 받는 반면 이 문서는 **파라미터 수**를 입력으로 받습니다.
Full fine-tuning의 GPU 상주 상태는 파라미터당 16바이트(BF16 가중치 2 + BF16 grad 2 + FP32 master 4 + Adam m 4 + Adam v 4)로 고정되기 때문에, 양자화 포맷이나 실제 파일 크기와 무관합니다.

그래서 이 문서는 대상 GPU를 A100 80GB·H100 80GB·MI300X 192GB·B300 288GB **4종으로만** 좁혔습니다. 소비자 GPU(2080 Ti·4090)는 QLoRA 각주에만 등장합니다.
추론 문서들이 2×2080 Ti부터 다루는 것과 대비됩니다. 학습에서는 소비자 GPU가 애초에 후보가 아니기 때문입니다.

또한 MoE의 의미가 뒤집힙니다. 추론에서 `35B-A3B`는 "저장은 35B, 연산은 3B"라 유리한 쪽이지만,
학습에서는 **optimizer 상태가 전체 35B 기준**이라 메모리는 가장 크고 연산 시간만 가장 짧습니다. 병목이 메모리·통신으로 이동한다는 단서가 6절에 붙어 있습니다.

## 8. 설계 결정과 이유

문서 전반에 일관되게 적용된 규칙들입니다. 새 내용을 추가할 때 이 결정들을 깨지 않아야 합니다.

**결정 1 — 크기는 "현재 Hugging Face 파일 합계"로 통일한다.**
이론적 `파라미터 × bits ÷ 8`이 아니라 Hub API의 `siblings[].size` 중 `.safetensors`/`.gguf` 합계를 씁니다.
이유: 저장소 과거 commit의 LFS 용량을 제외하고, scale·zero point·codebook·embedding·vision encoder 같은 실제 오버헤드를 반영하기 때문입니다.
그 오버헤드는 무시할 수준이 아닙니다 — 실측하면 FP8은 이론 대비 +2~7%, INT4 계열은 +12~19%입니다(CODE.md 4.1절).

**결정 2 — 명목 VRAM으로 판정하지 않고 "실용 가중치 예산"을 둔다.**
GPU당 예약값(2080 Ti 2~3GB, 4090 3~5GB, A100 40GB 4~7GB, 80GB급 8~12GB)을 빼고 남은 범위만 가중치에 배정합니다.
이유: CUDA context, activation, KV cache, NCCL 버퍼, CUDA Graph, 엔진 workspace, vision encoder, speculative draft가 모두 같은 메모리를 씁니다.

**결정 3 — 판정은 이진값이 아니라 4단계 기호로 낸다.**
README가 정의한 `✅ / △ / 🧪 / ❌`는 각각 "여유 있는 적재", "짧은 context·낮은 concurrency·특정 kernel 필요", "서드파티 양자화·비네이티브 정밀도·CPU offload 실험", "GPU 단독 적재 불가"입니다.
`△`와 `🧪`를 구분한 것이 핵심입니다. 전자는 **용량 문제**, 후자는 **kernel·품질 보증 문제**입니다.

**결정 4 — GPU 세대를 정밀도와 분리해서 본다.**
같은 파일 크기라도 A100은 FP8 Tensor Core가 없고, Hopper의 FP4는 Blackwell 네이티브 경로와 다르며, CDNA 3는 FP4 미지원에 CUDA 전용 커널이 비호환일 수 있습니다.
그래서 "파일이 들어간다"와 "그 포맷으로 제 성능이 난다"를 항상 두 단계로 씁니다.

**결정 5 — 여러 GPU의 메모리는 자동 합산되지 않는다고 전제한다.**
2×24GB는 48GB GPU 하나와 다릅니다. 그래서 NVLink가 없는 2×4090에서는 모델이 한 장에 들어가면 TP=2보다 **GPU당 독립 복제본**을 먼저 권합니다.
6×H100처럼 TP=6이 divisibility 때문에 안 되는 경우까지 표에 조건으로 박아 두었습니다.

**결정 6 — 하드웨어는 행, 모델은 갱신 대상으로 둔다.**
"새 GPU가 나오면 행 하나만 추가하면 된다"가 README와 training-sizing 양쪽에 명시된 설계 의도입니다. 실제로 6-GPU 구성과 MI300X·B300이 나중에 행 단위로 추가된 이력이 git log에 남아 있습니다.

**결정 7 — 자사 보고 벤치마크는 참고치로 격리한다.**
MiniMax-M3의 SWE-bench Pro 59.0, Qwen 계열 비교표, 업로더 refusal 수치 모두 "자사 보고", "교차 검증 전 참고치", "독립 결과로 취급하지 않음"이라는 꼬리표를 답니다.
`upcoming/qwen3.8.md`는 여기서 한 발 더 나가 "자사 주장만으로는 best-pick을 변경하지 않는다"를 명문화했습니다.

**결정 8 — 최종 판정은 적재 여부가 아니라 3항목이다.**
`memory-sizing.md` 8절이 저장소 전체의 결론입니다: 목표 context를 제공하는가, 목표 동시 요청을 처리하는가, 목표 latency와 tokens/s를 만족하는가.
표의 모든 ✅는 이 3항목의 **출발점**이지 결론이 아니라는 뜻입니다.

## 9. 이 자료의 경계

문서에 명시되어 있거나 구조상 분명한 범위 한계입니다.

- **추론 범위는 ≤16×H100입니다.** Kimi K3(MXFP4 1,560.9GB)처럼 이 범위를 넘는 모델은 전 문서에서 일관되게 ❌ 처리하고 외부 cookbook으로 넘깁니다. 예외적으로 README·memory-sizing·best-pick만 8×MI300X(1.54TB)·8×B300(2.30TB)을 함께 다룹니다.
- **학습 범위는 Qwen 7B·27B·35B, GPU 4종입니다.** 다른 계열이나 context 32K 이상 학습은 "별도 산정이 필요하다"고 명시적으로 범위 밖입니다.
- **성능 수치는 대부분 실측이 아닙니다.** 이 저장소가 직접 측정한 tokens/s는 없습니다. 8×H200 GLM-5.2 W4A8의 75/118 tok/s처럼 인용된 값은 전부 출처가 붙어 있고, 나머지는 "실제 workload로 측정하라"로 넘깁니다.
- **라이선스는 요약만 있습니다.** MiniMax M2 계열의 상업 사용 사전 서면 허가, Laguna의 OpenMDW-1.1, Kimi K3 License 등은 조건을 적어 두었을 뿐 "Hub metadata만으로 법률 검토를 대신할 수 없다"고 못 박습니다.

## 10. 알려진 구조적 균열

읽는 사람이 먼저 알아야 할 정합성 문제입니다. 각 항목의 실측 근거와 정확한 위치는 [CODE.md 7절 대조표](CODE.md#7-불일치-대조표)에 있습니다.

1. **판정 기호 체계가 두 계통입니다.** README가 정의한 `✅ △ 🧪 ❌`와, `best-pick/`·`upcoming/`이 쓰는 `◎ ○ △ ✗`가 공존하며 후자는 어디에도 정의가 없습니다. `best-pick/8xmi300x.md`는 두 계통을 한 표에서 섞어 씁니다.
2. **"잔여 VRAM"의 기준선이 두 개입니다.** best-pick과 README 각주는 **명목 VRAM**에서 빼고, hardware-matrix §전제와 memory-sizing은 **85%급 실용 예산**을 씁니다. 같은 8×H100 GLM-5.2가 어디서는 "여유 240GB", 어디서는 "예산 544~576GB 안"으로 표현됩니다.
3. **하드웨어 커버리지가 문서마다 다릅니다.** README 17행 → hardware-matrix 15행(MI300X·B300 없음) → memory-sizing 예산표 9행(6-GPU 행도 없음) → serving 바로가기 18행(6×H100·MI300X·B300 없음)으로 아래로 갈수록 줄어듭니다.
4. **`best-pick/8xh100.md`가 상위 문서와 충돌합니다.** GLM-5.2 W4A8을 "vLLM TP=8"로 권하며 `serving/vllm.md`를 링크하지만, 그 문서는 "W4A8 경로는 SGLang 전용이라 스크립트를 두지 않았다"고 명시합니다. README·hardware-matrix·engine-selection도 전부 SGLang입니다.
5. **근거 없는 항목이 있습니다.** `Qwen3-Coder-480B-A35B`(SWE-bench Verified 69.6% 포함)는 best-pick 한 곳에만 있고 카탈로그·출처·매트릭스 어디에도 없습니다. HLE 56/54.7 순위는 외부 3개 사이트를 인용하면서 "출처 목록은 sources.md에 준함"이라 적었지만 실제로는 등재되어 있지 않습니다.
6. **`sources.md`에 stale 조항이 남아 있습니다.** 175행의 "Kimi K3는 아직 이론 하한 사용"은 같은 문서 62행과 전 문서가 실측 1,560.9GB를 쓰는 현재 상태와 어긋납니다.
7. **실행 스크립트의 VRAM 게이트가 2×4090을 통과하지 못하는 조합이 있습니다.** `laguna118-mini`·`mistral128-iq2m`의 `MIN_VRAM_GIB=48`은 2×4090 실측 49,128 MiB보다 24 MiB 큽니다.

---

- 다음 문서: [CODE.md](CODE.md) — 표 스키마, 공식·상수 재계산, 출처 대응, 스크립트 구조
- 사용 절차: [USAGE.md](USAGE.md) — 질문별 진입 경로, 추가·갱신 규약, 자주 틀리는 지점

## 구현 구조와 검증 경로

Open-weight LLM deployment, quantization, hardware sizing, and inference engine guide


### 실행과 구성

`docs/uncensored-large-models/scripts/common.sh`, `docs/uncensored-large-models/scripts/serve_gguf.sh`, `docs/uncensored-large-models/scripts/serve_minimax_m3.sh`, `docs/uncensored-large-models/scripts/serve_qwen36_bf16.sh`, `docs/uncensored-large-models/scripts/serve_qwen36_fp8.sh`

### 소스 배치

추적 파일이 있는 주요 경로는 `docs/`입니다.

### 적용 문서

- `docs/ARCHITECTURE.md` (238행)

### 설계 경계

배포 대상은 읽기용 가이드입니다. 본문의 모델 분류 및 외부 참조와 Markdown 검사 설정이 편집 과정의 주요 경계입니다.

검토 기준 커밋은 `8fea3ebef8090e6948b0b2a7c42fb4417e0b1245`입니다.
