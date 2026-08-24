# 구성 상세 (CODE)

표의 스키마, 수치를 만든 공식과 상수, 출처 대응, 실행 스크립트의 내부 구조를 정리합니다.
이 문서의 모든 계산은 **문서에 적힌 값을 그대로 믿지 않고 직접 재계산해 대조**했습니다. 결과는 4절과 7절에 있습니다.

> 대상 커밋 `4557a83` (2026-08-04) / 검산일 2026-08-24
> 전체 구조는 [ARCHITECTURE.md](ARCHITECTURE.md), 사용 절차는 [USAGE.md](USAGE.md).

## 1. 표 인벤토리

저장소 전체에 표 **74개, 데이터 행 521개**가 있습니다. 문서별 분포입니다.

| 문서 | 표 | 행 | 가장 큰 표 |
|---|---:|---:|---|
| `README.md` | 11 | 60 | 포함된 하드웨어 (4열 × 17행) |
| `docs/model-options.md` | 5 | 55 | 크기 순 정리 (5열 × 29행) |
| `docs/hardware-matrix.md` | 8 | 73 | H100 80GB (5열 × 14행) |
| `docs/engine-selection.md` | 7 | 45 | 기능 비교 (5열 × 15행) |
| `docs/coding-matrix.md` | 3 | 27 | 구성별 코딩 1순위 (6열 × 19행) |
| `docs/memory-sizing.md` | 7 | 37 | 구성별 실용 예산 (3열 × 9행) |
| `docs/training-sizing.md` | 8 | 29 | LoRA·QLoRA 장수 (7열 × 4행) |
| `docs/sources.md` | 0 | 0 | 표 없음 — 중첩 목록만 |
| `docs/serving/*` (4종) | 8 | 63 | GPU 구성별 바로가기 (3열 × 18행) |
| `docs/best-pick/*` (5종) | 4 | 25 | 8×H100 순위와 적합성 (4열 × 8행) |
| `docs/uncensored-large-models/*` (6종) | 11 | 96 | A100 매트릭스 (4열 × 12행) |
| `docs/upcoming/qwen3.8.md` | 2 | 12 | 2.4T 적재 추정 (4열 × 6행) |

`sources.md`가 유일하게 표를 쓰지 않습니다. 근거는 순위나 비교가 아니라 **출처 목록**이므로 중첩 불릿으로 링크와 인용값을 함께 답니다.

## 2. 표 스키마

### 2.1 카탈로그 축 — `model-options.md` 「크기 순 정리」

전 저장소에서 가장 많이 참조되는 표입니다. 다른 문서의 크기 수치는 원칙적으로 여기서 파생됩니다.

| 컬럼 | 단위·형식 | 실제 값의 범위 |
|---|---|---|
| 모델 | 문자열 | 29행, 중복 있음(같은 모델의 다른 포맷이 별도 행) |
| 포맷 | enum + 수식어 | `MXFP4` `GGUF Q4_K_M` `QAT Q4_0 GGUF` `FP8` `BF16` `GPTQ INT4` `NVFP4` `커뮤니티 AWQ W4A16` `GGUF UD-Q4_K_S` `FP4+FP8` `공식 FP8` `서드파티 W4A8` `공식 Native INT4` `Native INT4` `FP8 mixed` `공식 MXFP4` |
| 현재 파일 크기 | decimal GB, 우측 정렬 | 16.8 ~ 1560.9. 두 행은 수치 대신 문장(`공식 runtime 16GB 이내`, `공식 H100 80GB 한 장`) |
| 추천 최소 구성 | 자유 문자열 | `2×2080 Ti 또는 1×4090`, `4×80GB 또는 8×40GB`, `8×H100 경계, H200 권장` 등 조건부 표현 포함 |
| Hugging Face | 링크 1~2개 | `[공식](...)` · `[GGUF](...)` / `[FP8](...)` / `[INT4](...)` 라벨 |

**포맷 컬럼의 수식어가 의미를 바꿉니다.** `공식` / `서드파티` / `커뮤니티`는 품질 보증 주체를 나타내는 사실상의 신뢰도 등급이고,
`coding-matrix.md`의 판정 `✅/🧪` 병기(`✅/🧪`)와 직접 연결됩니다.

### 2.2 판정 축 — `hardware-matrix.md`

두 가지 스키마가 섞여 있습니다.

**(a) 구성 전제 표** (§전제, 4열 × 15행)

| 컬럼 | 단위 | 비고 |
|---|---|---|
| 구성 | `N×GPU VRAM` | `2×RTX 2080 Ti 11GB` ~ `16×H100 80GB`. **MI300X·B300 행 없음** |
| 명목 VRAM | GB 또는 TB, 우측 정렬 | 22GB ~ 1.28TB |
| 실용 가중치 예산 | `약 A~BGB` 범위, 우측 정렬 | 명목에서 GPU당 예약을 뺀 값 (4.2절에서 재계산) |
| 정밀도·통신 특성 | 자유 문자열 | 아키텍처명 + 지원 정밀도 + 인터커넥트 |

**(b) 모델 × 장수 매트릭스** (A100 40GB / A100 80GB / H100 80GB)

| 컬럼 | 값 도메인 |
|---|---|
| 모델 | 링크 + 포맷 + 크기가 한 셀에 결합 (`[Qwen3.5-397B-A17B](...) INT4 235.7GB`) |
| N장 XXXGB (2~4열) | `✅` `△` `🧪` `❌`, 그리고 예외적으로 `INT4만 △` |
| 권장 포맷 | 포맷명 또는 조건 (`MXFP4 kernel 검증`, `A100용 W4A16 재양자화 권장`, `-`) |

**(c) 목적별 결정표** (§8×H100, 2×4090 §결정표)는 다시 다른 스키마입니다: `목표 | 1순위 | 크기·정밀도 | 시작 조건 | 엔진`.
여기서 **`시작 조건`은 운영 시작점**이지 상한이 아닙니다 — `TP=8, FP8 KV, 128K부터 확장` 형태로 TP 크기·KV dtype·초기 context를 한 셀에 넣습니다.

### 2.3 판정 기호 enum — **두 계통이 공존**

README 「판정 기호」 절이 정의하는 공식 enum은 4개입니다.

| 기호 | 정의 (README 원문) | 사용 문서 | 총 출현 |
|---|---|---|---:|
| `✅` | GPU 단독 적재와 실용적인 런타임 공간 확보 | hardware-matrix(60), engine-selection(16), coding-matrix(5), memory-sizing(2), README(1) | 84 |
| `△` | 짧은 context, 낮은 concurrency, 특정 kernel 또는 양자화 필요 | hardware-matrix(11), best-pick(5), upcoming(4), coding-matrix·README(각 1) | 22 |
| `🧪` | 서드파티 양자화·비네이티브 정밀도·CPU offload 실험 | hardware-matrix(4), coding-matrix(4), README(1) | 9 |
| `❌` | GPU 단독 적재 불가 | hardware-matrix(44), 8xmi300x(2), memory-sizing(2), coding-matrix·README(각 1) | 50 |

그런데 `best-pick/`과 `upcoming/`은 **정의되지 않은 별도 4단계**를 씁니다.

| 기호 | 문맥상 의미 | 사용처 | 출현 |
|---|---|---|---:|
| `◎` | 여유 있는 권장 픽 | best-pick 4종, upcoming | 8 |
| `○` | 가능·대안 픽 | best-pick 4종, upcoming | 10 |
| `△` | 조건부 (위 enum과 기호는 같음) | best-pick 3종, upcoming | 9 |
| `✗` | 불가 (`❌`와 의미 동일, 기호만 다름) | best-pick 3종, upcoming | 14 |

`docs/best-pick/8xmi300x.md`는 **한 표 안에서 `❌`(2회)와 `✗`를 함께** 씁니다. `upcoming/qwen3.8.md`는 자체 범례(`◎ 여유 / ○ 가능 / △ 조건부 / ✗ 불가`)를 문서 안에 따로 적어 두었습니다.

### 2.4 엔진 축 — `engine-selection.md` 「기능 비교」 (5열 × 15행)

| 컬럼 | 값 도메인 |
|---|---|
| 항목 | 기능명 15종 (OpenAI 호환 API, Continuous batching, TP, PP, EP, Multi-node, Prefix cache, 구조화 출력, HF Safetensors, GPTQ/AWQ, GGUF, CPU offload, 구형 GPU, 운영 난이도, 주 용도) |
| vLLM / SGLang / Ollama / llama.cpp | `✅` · `강점` · `제한적` · `비권장` · `자동 분할, 세부 제어 적음` 등 **불균일 어휘** |

이 표는 `✅`를 README 정의(적재 판정)와 **다른 뜻**으로 씁니다. 여기서는 "지원함"이라는 의미입니다.
정도 표현이 `✅ / 강점 / 지원하나 주 경로 아님 / 제한적 / 비권장 / 없음`으로 6단계에 가깝게 벌어져 있어 순서 비교에는 쓸 수 없습니다.

### 2.5 학습 축 — `training-sizing.md`

| 표 | 스키마 | 단위 규칙 |
|---|---|---|
| §1 대상 모델 매핑 | `크기 \| 실제 체크포인트 \| 구조 \| 비고` | 구조 enum: `dense` / `MoE, 활성 3B` |
| §2 방식별 바이트 | `방식 \| 파라미터당 바이트 \| 7B \| 27B \| 35B` | 파라미터당 바이트: `16` / `2 + α` / `0.55 + α`. 결과는 GB, LoRA·QLoRA는 `+` 접미(하한) |
| §3 GPU 스펙 | `GPU \| VRAM \| 메모리 대역폭 \| BF16 dense 피크 \| 비고` | GB / TB/s / TFLOPS |
| §4 장수 (3표) | `GPU \| 최소 \| 권장 \| 메모` | `장` 단위 정수. **최소=이론(공식 산출), 권장=실무값(노드 단위 반영)** |
| §5 LoRA·QLoRA | `GPU \| 7B LoRA \| … \| 35B QLoRA` (7열) | 전부 `1장`/`2장` |
| §6 학습 시간 | `GPU \| 7B dense \| 27B dense \| 35B-A3B (활성 3B)` | `약 N GPU일`. B300만 `N GPU일 이하`(상한 표기) |

**`GPU일`은 파생 단위입니다.** `GPU일 ÷ 장수 = 달력 일수`라고 문서가 정의합니다.

### 2.6 커뮤니티 트랙 — `uncensored-large-models/catalog.md`

| 컬럼 | 단위·형식 | 코어와 다른 점 |
|---|---|---|
| 별칭 | 소문자 slug | **스크립트의 `MODEL` 환경변수 값과 1:1** (`qwen27` `qwen35` `qwen40-q6` `agents-a1-quality` `laguna118-mini` `laguna118-balanced` `mistral128-iq2m` `mistral128-q4` `glm52-ds4` `deepseek-v4-q2` `deepseek-v4-q4` `kimi-k2.6-q2`) |
| 포맷·선택 파일 | quant 라벨 | GGUF는 **저장소가 아니라 파일 하나**를 지정 (`Q6_K`, `APEX I-Quality`, `IQ2_M`, `DS4 단일 GGUF`, `Q2 8개 shard`) |
| 크기 | decimal GB, 소수 둘째 자리 | 코어(소수 첫째 자리)보다 정밀. byte 원값이 본문에 병기됨 |
| 라이선스 메타데이터 | Hub `license:` 값 | `Apache-2.0` `MIT` `OpenMDW-1.1` `other, modified MIT` `other, MiniMax terms 확인` |

크기 단위 규칙이 코어보다 엄격하게 명문화되어 있습니다: **byte ÷ 1,000,000,000 = decimal GB**.
`MiniMax-M3` 항목이 이 규칙의 검증 사례입니다 — `854,176,400,688 bytes = 854.18 decimal GB = 약 795.6 GiB`이며 카드 표기 796GB와 같은 값임을 본문이 직접 설명합니다.

## 3. 공식과 상수

문서에 명시된 계산식 전부입니다. 각 식의 검산은 4절에 있습니다.

### 3.1 가중치 하한 (`memory-sizing.md` §1)

```text
weight_bytes = parameter_count × bits_per_weight ÷ 8
```

| 정밀도 | bits/weight | 파라미터당 바이트 |
|---|---:|---:|
| BF16 / FP16 | 16 | 2 |
| FP8 / INT8 | 8 | 1 |
| INT4 / FP4 | 4 | 0.5 |
| MXFP4 (K3 표 기준) | 4 | 0.5 |

### 3.2 실용 가중치 예산 (`memory-sizing.md` §2)

```text
실용 예산 = 명목 VRAM − (GPU 수 × GPU당 예약)
```

GPU당 예약 상수:

| GPU | 예약 (GB) |
|---|---|
| RTX 2080 Ti 11GB | 2 ~ 3 |
| RTX 4090 24GB | 3 ~ 5 |
| A100 40GB | 4 ~ 7 |
| A100 / H100 80GB | 8 ~ 12 |

예약 대상 항목(문서 열거): CUDA context와 allocator fragmentation, activation, KV cache, NCCL·TP/EP 통신 버퍼, CUDA Graph, 엔진 workspace, vision encoder, speculative decoding draft model.

### 3.3 KV 비례식 (`memory-sizing.md` §7)

```text
KV memory ∝ layers × KV heads × head dimension × context × concurrency × KV bytes
```

비례식이므로 절대량 산출용이 아니라 **증가 요인 식별용**입니다. 문서가 드는 증가 요인: 8K→128K context, 동시 요청 1→16, FP8 KV 대신 FP16 KV, multimodal image/video token.
context 확장 절차는 `8K → 16K → 32K → 64K → 128K` 단계로 고정되어 있습니다.

### 3.4 학습 상태 메모리 (`training-sizing.md` §2)

```text
state_bytes = params × 16 bytes
            = BF16 weights(2) + BF16 grads(2) + FP32 master(4) + Adam m(4) + Adam v(4)
```

부수 상수: LoRA는 `2 + α`, QLoRA는 `0.55 + α` (α = adapter·optimizer 1% 미만 + activation).

### 3.5 학습 장수 (`training-sizing.md` §4)

```text
최소 장수 = ceil( state_bytes / (VRAM × 0.85) )
```

`0.85`는 "명목 VRAM의 85%를 사용 가능 예산으로 잡는다"는 §2의 상수입니다. 전제: ZeRO-3/FSDP 균등 분산, gradient checkpointing 사용, sequence 4~8K.

### 3.6 학습 시간 (`training-sizing.md` §6)

```text
total_FLOPs ≈ 6 × 활성 파라미터 수 × 학습 토큰 수
학습 시간   = total_FLOPs / (BF16 피크 × MFU)
```

상수: 학습 토큰 10B, MFU 35~40% 가정, BF16 dense 피크는 A100 312 / H100 989 / MI300X 1,307 TFLOPS.

## 4. 재계산 검증

문서 값을 보지 않고 3절 공식과 상수만으로 재계산한 뒤 대조했습니다.

### 4.1 이론 하한 vs 실제 파일 — **전 항목 일치, 오버헤드 정량화**

| 모델·포맷 | 파라미터 | bits | 계산한 이론 하한 | 문서의 실제 파일 | 오버헤드 |
|---|---:|---:|---:|---:|---:|
| Qwen3.5 397B FP8 | 397B | 8 | 397.0GB | 406.2GB | +2.3% |
| Qwen3.5 397B GPTQ INT4 | 397B | 4 | 198.5GB | 235.7GB | +18.7% |
| Qwen3.6 35B-A3B FP8 | 35B | 8 | 35.0GB | 37.5GB | +7.1% |
| Kimi K3 MXFP4 | 2.8T | 4 | 1,400.0GB | 1,560.9GB | +11.5% |
| Qwen3-235B-A22B BF16 | 235B | 16 | 470.0GB | 470.2GB | +0.0% |
| Qwen3.6-27B BF16 | 27B | 16 | 54.0GB | 55.6GB | +3.0% |
| DeepSeek V4 Pro | 1.6T | 4(혼합) | 800.0GB | 864.7GB | +8.1% |
| DeepSeek V4 Flash | 284B | 4(혼합) | 142.0GB | 159.6GB | +12.4% |

`memory-sizing.md` §1의 「실제 예」 4행(397B FP8·INT4, 35B FP8, K3 MXFP4)은 계산과 완전히 일치합니다.
**정량적 결론: BF16은 오버헤드가 사실상 0, FP8은 +2~7%, 4bit 계열은 +8~19%입니다.** 4bit에서 오버헤드가 큰 이유는 scale·zero point가 가중치 대비 상대적으로 커지고 embedding·vision encoder가 고정밀도로 남기 때문이며, 문서 서술과 부합합니다.

### 4.2 실용 가중치 예산 — **전 12행 일치**

| 구성 | 명목 | 계산 (명목 − 장수×예약) | 문서 값 | 판정 |
|---|---:|---|---|---|
| 2×2080 Ti | 22GB | 22 − 2×(2~3) = 16~18 | 16~18GB | 일치 |
| 2×4090 | 48GB | 48 − 2×(3~5) = 38~42 | 38~42GB | 일치 |
| 2×A100 40GB | 80GB | 80 − 2×(4~7) = 66~72 | 66~72GB | 일치 |
| 4×A100 40GB | 160GB | 160 − 4×(4~7) = 132~144 | 132~144GB | 일치 |
| 8×A100 40GB | 320GB | 320 − 8×(4~7) = 264~288 | 264~288GB | 일치 |
| 2×80GB | 160GB | 160 − 2×(8~12) = 136~144 | 136~144GB | 일치 |
| 4×80GB | 320GB | 320 − 4×(8~12) = 272~288 | 272~288GB | 일치 |
| 8×80GB | 640GB | 640 − 8×(8~12) = 544~576 | 544~576GB | 일치 |
| 16×80GB | 1.28TB | 1280 − 16×(8~12) = 1088~1152 | 1.09~1.15TB | 일치(반올림) |
| 6×A100 40GB †| 240GB | 240 − 6×(4~7) = 198~216 | 198~216GB | 일치 |
| 6×A100 80GB †| 480GB | 480 − 6×(8~12) = 408~432 | 408~432GB | 일치 |
| 6×H100 †| 480GB | 480 − 6×(8~12) = 408~432 | 408~432GB | 일치 |

† 표시 3행은 `hardware-matrix.md` §전제에만 있고 `memory-sizing.md` §2 예산표에는 **행 자체가 없습니다**. 그럼에도 같은 상수로 산출된 값이라 계산 규칙은 일관됩니다.

### 4.3 Kimi K3 비트별 표 — **7행 전부 일치**

`memory-sizing.md` §6. 최소 장수는 `ceil(하한 ÷ 80GB)`로 재현됩니다.

| bits | 계산한 하한 | 문서 | 계산한 장수 | 문서 | 판정 |
|---:|---:|---|---:|---:|---|
| 16 | 5,600.0GB | 5.60TB | 70.00 → 70 | 70 | 일치 |
| 8 | 2,800.0GB | 2.80TB | 35.00 → 35 | 35 | 일치 |
| 4 | 1,400.0GB | 1.40TB | 17.50 → 18 | 18 | 일치 |
| 3 | 1,050.0GB | 1.05TB | 13.13 → 14 | 14 | 일치 |
| 2 | 700.0GB | 700GB | 8.75 → 9 | 9 | 일치 |
| 1.5 | 525.0GB | 525GB | 6.56 → 7 | 7 | 일치 |
| 1.25 | 437.5GB | 437.5GB | 5.47 → 6 | 6 | 일치 |

단일 노드 판정도 검산됩니다: 8×MI300X = 1,536GB < 1,560.9GB이므로 **경계 미달이 맞습니다**(문서 ❌). 16×H200 = 2,256GB, 8×B300 = 2,304GB로 둘 다 적재 가능(문서 ✅).

### 4.4 학습 상태 메모리와 최소 장수 — **12행 전부 일치**

`state = params × 16`: 7B → 112GB, 27B → 432GB, 35B → 560GB. 문서와 동일합니다.

`최소 = ceil(state ÷ (VRAM × 0.85))` 재계산:

| 모델 | GPU | 예산 (VRAM×0.85) | 계산 | 문서 | 판정 |
|---|---|---:|---:|---:|---|
| 7B (112GB) | A100/H100 80GB | 68.0GB | 1.65 → 2 | 2 | 일치 |
| 7B | MI300X 192GB | 163.2GB | 0.69 → 1 | 1 | 일치 |
| 7B | B300 288GB | 244.8GB | 0.46 → 1 | 1 | 일치 |
| 27B (432GB) | A100/H100 80GB | 68.0GB | 6.35 → 7 | 7 | 일치 |
| 27B | MI300X | 163.2GB | 2.65 → 3 | 3 | 일치 |
| 27B | B300 | 244.8GB | 1.76 → 2 | 2 | 일치 |
| 35B-A3B (560GB) | A100/H100 80GB | 68.0GB | 8.24 → 9 | 9 | 일치 |
| 35B-A3B | MI300X | 163.2GB | 3.43 → 4 | 4 | 일치 |
| 35B-A3B | B300 | 244.8GB | 2.29 → 3 | 3 | 일치 |

LoRA·QLoRA 파생값도 확인했습니다: LoRA `params×2` = 14 / 54 / 70GB (문서와 일치),
QLoRA `params×0.55` = 3.85 / 14.85 / **19.25GB**인데 문서는 `4GB+ / 15GB+ / 20GB+`로 적습니다. 앞 두 개는 반올림, 35B는 상향 반올림입니다(`+` 접미가 α를 흡수하므로 표기상 문제는 아님).

### 4.5 학습 시간 — **값은 재현되나 MFU가 행마다 다름**

`t = 6 × 활성파라미터 × 10B tokens ÷ (피크 × MFU)`로 계산한 결과입니다.

| GPU | 모델 | MFU 35% | MFU 40% | 문서 값 | 문서가 실제로 쓴 MFU |
|---|---|---:|---:|---:|---|
| A100 80GB | 7B | 44.5일 | 39.0일 | 45 | **35%** |
| A100 80GB | 27B | 171.7일 | 150.2일 | 172 | **35%** |
| A100 80GB | 35B-A3B | 19.1일 | 16.7일 | 19 | **35%** |
| H100 80GB | 7B | 14.0일 | 12.3일 | 12 | **40%** |
| H100 80GB | 27B | 54.2일 | 47.4일 | 47 | **40%** |
| H100 80GB | 35B-A3B | 6.0일 | 5.3일 | 5 | **40%** |
| MI300X | 7B | 10.6일 | 9.3일 | 11 | **35%** |
| MI300X | 27B | 41.0일 | 35.9일 | 41 | **35%** |
| MI300X | 35B-A3B | 4.6일 | 4.0일 | 5 | **35%** |

**개별 값은 전부 재현되지만 MFU가 균일하지 않습니다.** A100과 MI300X는 보수적인 35%, H100만 낙관적인 40%를 씁니다.
문서가 "MFU 35~40% 가정"이라고 밴드로 밝혔으므로 각 값 자체는 범위 안이지만, **행 간 비교는 왜곡됩니다.**
표대로면 7B에서 H100이 A100의 3.75배(45÷12)로 보이나, 동일 MFU를 적용하면 피크 비율인 3.17배(989÷312)입니다. 표가 H100 우위를 약 18% 과장합니다.

파생값 검산: "27B를 8×H100로 학습하면 약 6일"은 47÷8 = 5.88일로 일치합니다.
B300 행(`6 / 24 / 3 GPU일 이하`)은 H100 값의 절반(12→6, 47→23.5→24, 5→2.5→3)이며, 문서가 밝힌 "H100 2배+ 가정의 상한 표기"와 부합합니다.

### 4.6 잔여 VRAM 서술 — **전부 명목 VRAM 기준으로 일치**

| 서술 위치 | 계산 | 문서 표기 | 판정 |
|---|---|---|---|
| best-pick 6×H100 GLM-5.2 W4A8 | 480 − 399.7 = 80.3GB | 잔여 ~80GB | 일치 |
| best-pick 6×H100 Qwen397B FP8 | 480 − 406.2 = 73.8GB | 잔여 ~74GB | 일치 |
| best-pick 6×H100 MiniMax-M3 | 480 − 430 = 50.0GB | 잔여 ~50GB | 일치 |
| best-pick 8×H100 GLM-5.2 W4A8 | 640 − 399.7 = 240.3GB | 약 240GB | 일치 |
| hardware-matrix·best-pick 8×H100 Kimi K2.6 | 640 − 595.2 = 44.8GB | 44.8GB | 일치 |
| README·hardware-matrix 8×H100 MiniMax-M3 | 640 − 430 = 210.0GB | 잔여 ~200GB | 보수적 표기 |
| coding-matrix 4×A100 80GB M2.7 FP8 | 320 − 230.1 = 89.9GB | 약 89.9GB | 일치 |
| coding-matrix 4×A100 40GB M2.7 W4A16 | 160 − 119.8 = 40.2GB | 약 40.2GB | 일치 |
| hardware-matrix 27B vs 35B FP8 여유차 | 37.5 − 30.9 = 6.6GB | 약 6.6GB | 일치 |

**단, 이 계산은 전부 명목 VRAM 기준입니다.** §전제의 실용 예산(8×H100 = 544~576GB)을 쓰면 같은 GLM-5.2 W4A8의 여유는 240GB가 아니라 144~176GB가 됩니다. 두 기준선이 문서 간에 섞여 있습니다(7절 D-2).

### 4.7 하드웨어 명목 용량 — 전부 일치

`8×MI300X = 8×192 = 1,536GB → 1.54TB` · `8×B300 = 8×288 = 2,304GB → 2.30TB` · `16×H200 = 16×141 = 2,256GB → 2.25TB` · `16×H100 = 1,280GB → 1.28TB`. 모두 문서 표기와 일치합니다.

## 5. 수치 출처 대응

### 5.1 `sources.md`의 구조

표 없이 8개 계열 섹션 + 엔진 + 측정 기준으로 구성됩니다. 각 링크 아래 중첩 불릿에 **그 링크에서 가져온 값**을 적는 방식입니다.

```text
- [모델 저장소 링크]
  - 구조 (파라미터/활성/context)
  - 포맷과 현재 safetensors 크기      ◄── model-options.md 「크기 순 정리」의 근거
  - 버전 요구사항 (vLLM/SGLang 최소)   ◄── engine-selection.md·serving/* 의 근거
  - 라이선스·주의사항                  ◄── coding-matrix.md 라이선스 절의 근거
```

### 5.2 측정 방법론 (`sources.md` 「체크포인트 크기 측정」)

- Hugging Face Hub API의 현재 `siblings[].size` 중 `.safetensors`와 `.gguf`를 합산
- 장점 3가지 명시: 과거 commit LFS 용량 제외 / 실제 다운로드 크기에 근접 / 이론 bits-per-weight보다 scale·고정밀 tensor 오버헤드 반영
- 예외 3가지: GGUF 저장소는 특정 파일 하나 / gpt-oss는 공식 runtime 적재 조건 우선 / **Kimi K3는 이론 하한 사용**

커뮤니티 트랙은 같은 방법을 재현 가능한 명령으로 적어 두었습니다(`uncensored-large-models/sources.md`):

```bash
curl -fsSL 'https://huggingface.co/api/models/ORG/REPO?blobs=true' |
  jq -r '.siblings[] | [.rfilename, .size] | @tsv'
```

### 5.3 표 ↔ 출처 대응

| 표 | 근거 위치 | 상태 |
|---|---|---|
| model-options 「크기 순 정리」 29행 | sources.md 각 계열 섹션의 safetensors 크기 | 대부분 대응. 미등재 저장소 9개(5.4절) |
| model-options 「27B vs 35B-A3B」 벤치마크 9행 | sources.md Qwen3.6 — "같은 표에서 공개된 코딩·추론 벤치마크 비교" | 대응 |
| model-options 「397B vs 27B 비교」 8행 | 두 모델 카드 공통 항목만. 문서가 제외 사유 명시(HMMT 시험 연도 상이, GPQA↔SuperGPQA 불일치) | 대응 |
| hardware-matrix §전제 실용 예산 | memory-sizing §2 상수에서 파생 (4.2절 검산 완료) | 대응 |
| hardware-matrix 판정 기호 | 크기 비교 + 모델 카드 요구 버전 | 대응 |
| engine-selection 「기능 비교」 15행 | sources.md 「추론 엔진」 8개 링크 | 대응 |
| training-sizing §3 GPU 스펙 (대역폭·TFLOPS) | **sources.md에 근거 없음** | 미대응 (5.5절) |
| best-pick 순위 (HLE 점수) | **sources.md에 근거 없음** | 미대응 (5.5절) |
| uncensored catalog 크기 | uncensored/sources.md + byte 원값 본문 병기 | 대응 (자체 완결) |

### 5.4 `sources.md`에 없는 Hugging Face 저장소

본문에서 링크되지만 `sources.md`에 등재되지 않은 저장소 **9개**입니다(코어 문서 기준, 고유 49개 중 40개만 등재).

| 저장소 | 등장 위치 | 성격 |
|---|---|---|
| `Qwen/Qwen3.5-27B` | training-sizing §1 | 학습 대상 모델인데 sources Qwen3.5 절에 없음 |
| `unsloth/Qwen3.5-35B-A3B-GGUF` | model-options Qwen3.5 §35B-A3B | GGUF 변형 |
| `MiniMaxAI/MiniMax-M2` `M2.1` `M2.5` | coding-matrix 「MiniMax M2 계열」 | 구세대 3종 |
| `ayysasha/MiniMax-M2.7-AWQ-G32-STRIX-2H` | coding-matrix 4×A100 40GB 표 (155.3GB, △) | 커뮤니티 quant, 크기 수치 포함 |
| `nvidia/MiniMax-M2.7-NVFP4` | coding-matrix 4×A100 40GB 표 (139.9GB, 비추천) | 크기 수치 포함 |
| `nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16` | model-options Nemotron 3 | sources는 Super·Nano만 등재 |
| `huggingface.co/collections/Qwen` | README 모델 계열 | 컬렉션 링크 |

**크기 수치까지 실린 두 행**(AWQ G32 155.3GB, NVFP4 139.9GB)이 출처 없이 표에 있는 것이 실질적 문제입니다.

### 5.5 출처가 아예 없는 수치

| 수치 | 위치 | 문제 |
|---|---|---|
| A100 2.0TB/s·312TF, H100 3.35TB/s·989TF, MI300X 5.3TB/s·1,307TF, B300 8.0TB/s | training-sizing §3 | `sources.md` 「하드웨어」 절은 H100·A100·RTX 4090·RTX 2080 Ti의 **제품 페이지**만 링크. **대역폭·TFLOPS 수치의 출처가 없고 MI300X·B300 항목 자체가 없음** |
| Kimi K3 HLE 56, GLM-5.2 HLE 54.7 | best-pick/8xh100.md | 본문이 "Thunder Compute·kingy.ai·tech-insider" 인용 후 "출처 목록은 sources에 준함"이라 적었으나 **sources.md에 해당 사이트 없음** |
| Qwen3-Coder-480B-A35B, SWE-bench Verified 69.6% | best-pick/8xh100.md (표 1행 + 본문 1회) | **저장소 전체에서 이 두 곳에만 등장.** model-options 카탈로그·hardware-matrix·sources 어디에도 없고 HF 링크조차 없음 |
| DeepSeek V3.2 "INT4만 △" | hardware-matrix H100 표 8장 열 | **V3.2 INT4 체크포인트가 문서 어디에도 정의되지 않음.** model-options는 `FP8 mixed 689GB`만 기재 |
| B300 BF16 피크 2,250~3,500 TFLOPS | training-sizing §6 각주 | "자료마다 다름"이라 밝혔으나 어느 자료인지 없음 |

## 6. 실행 코드 구조

실행 코드는 `docs/uncensored-large-models/scripts/` 5개 파일, 588줄이 전부입니다. 전부 bash이며 `set -Eeuo pipefail`로 시작합니다.

### 6.1 `common.sh` (111줄) — 공통 라이브러리

단독 실행되지 않고 나머지 4개가 `source`합니다. 함수 9개입니다.

| 함수 | 역할 | 비고 |
|---|---|---|
| `log()` | 타임스탬프 로그 | `printf '%(%Y-%m-%dT%H:%M:%S%z)T'` — bash 4.2+ 필요 |
| `die()` | 로그 후 exit 1 | 모든 검증 실패의 종점 |
| `on_error()` | ERR trap 핸들러 | 실패한 `line` / `BASH_COMMAND` / `status`를 함께 기록 |
| `setup_logging()` | `logs/<name>-<타임스탬프>-<PID>.log`로 tee 리다이렉트 + ERR trap 설치 | `exec > >(tee -a …) 2>&1`. `set -E`라 trap이 함수까지 상속됨 |
| `print_command()` | `%q`로 이스케이프한 실행 명령 출력 | 재현용 — 로그만 봐도 명령 복원 가능 |
| `run()` | `print_command` 후 실제 실행 | **`DRY_RUN=1`이면 출력만** — 전 스크립트의 리허설 스위치 |
| `require_command()` | 실행 파일 존재 확인 | `DRY_RUN=1`이면 건너뜀 |
| `make_cuda_visible_devices()` / `make_tensor_split()` / `make_fit_targets()` | GPU 수 → `0,1,2,…` / `1,1,1,…` / `2048,2048,…` 생성 | 장수 변경 시 수동 편집 제거 |
| `visible_gpu_ids()` | `CUDA_VISIBLE_DEVICES` 파싱 또는 `nvidia-smi` 질의 | `all` `-1` `NoDevFiles` 특수값 처리 |
| `require_gpu_count()` | 보이는 GPU 수가 정확히 일치하는지 | `==` 비교라 **초과도 실패** |
| `require_total_vram_gib()` | `memory.total` 합이 기준 이상인지 | MiB 합산 후 `>= required×1024` |

**설계 의도**: 판정 실패를 서버 기동 전에 잡고(`die`), 실제로 실행한 명령을 로그에 남기며(`print_command`), GPU 수를 바꿔도 인자 문자열이 자동 생성되게 하는 것입니다.

### 6.2 `serve_gguf.sh` (162줄) — llama.cpp 경로

구조: `MODEL` 별칭 `case` → 엔진 바이너리 결정 → 경로·인자 생성 → 다운로드 → 검증 → `llama-server` 실행.

별칭 10종이 각각 `REPO` / `FILE` / `MIN_VRAM_GIB` / `DEFAULT_CONTEXT`를 정의합니다.

| MODEL | MIN_VRAM_GIB | DEFAULT_CONTEXT | 특수 처리 |
|---|---:|---:|---|
| `qwen40-q6` | 40 | 16384 | |
| `agents-a1-quality` | 32 | 16384 | |
| `laguna118-mini` | 48 | 4096 | Laguna 아키텍처 경고 로그 |
| `laguna118-balanced` | 96 | 16384 | 동일 |
| `mistral128-iq2m` | 48 | 4096 | |
| `mistral128-q4` | 96 | 16384 | |
| `glm52-ds4` | 224 | 8192 | 하위 폴더 파일 지정(`DS4/…`) |
| `deepseek-v4-q2` | 128 | 8192 | CUDA fork 바이너리 + `--no-warmup` + `FLASH_ATTN=on` |
| `deepseek-v4-q4` | 192 | 8192 | 동일 |
| `kimi-k2.6-q2` | 400 | 8192 | `KIMI_SPLIT=1` — 8-shard 다운로드 후 `llama-gguf-split --merge` |

분기 로직 세 곳이 핵심입니다.

1. **엔진 바이너리 분기**: `MODEL == deepseek-v4-*`이면 `LLAMA_SERVER_BIN`을 CUDA fork 경로(`$HOME/src/llama.cpp-deepseek-v4-flash-cuda/build/bin/llama-server`)로 바꾸고 `ENGINE_NOTE`를 로그에 남깁니다. 일반 llama.cpp를 기본 지원으로 가정하지 않는다는 카탈로그 서술을 코드로 강제한 부분입니다.
2. **Kimi shard 병합**: `--include 'UD-Q2_K_XL-MXFP4/*.gguf'`로 8개를 받고 첫 shard를 `llama-gguf-split --merge`로 합쳐 `MODEL_PATH`를 만듭니다. `VISION=1`이면 `mmproj-BF16.gguf`를 추가로 받아 `--mmproj`로 전달합니다.
3. **기동 전 3중 검증**: `API_KEY` 존재 → `require_command "$LLAMA_SERVER_BIN"` → `require_gpu_count` → `require_total_vram_gib`. 하나라도 실패하면 서버를 띄우지 않습니다.

### 6.3 `serve_qwen36_fp8.sh` (105줄) / `serve_qwen36_bf16.sh` (96줄) — vLLM 경로

둘 다 `MODEL`(qwen27/qwen35) × `PROFILE` 이중 `case` 구조입니다.

| 스크립트 | PROFILE | 병렬 인자 | 방어 로직 |
|---|---|---|---|
| `serve_qwen36_fp8.sh` | `4090x2` | `--pipeline-parallel-size 2` | `ENABLE_MTP=auto`면 **0** (PP+MTP 비호환 가능) |
| | `h100x1` | 없음 | `ENABLE_MTP=auto`면 **1** |
| | `h100x2-tp` | `--tensor-parallel-size 2` | `ENABLE_MTP=auto`면 **1** |
| | `custom` | TP+PP 둘 다 | `GPU_COUNT` 필수 |
| | `a100*` | — | **즉시 `die`** — "A100 has no native FP8 Tensor Core path" |
| `serve_qwen36_bf16.sh` | `a100-40x2` / `a100-80x1` / `a100-80x2` / `a100-40x4` / `a100-80x4` / `h100-80x1,2,4` / `custom` | TP만 | `qwen35`(BF16 71.90GB)는 `a100-40x2`·`a100-80x1`·`h100-80x1`에서 **`die`** |

**모델별 인자 비대칭은 의도적입니다.** `qwen27`은 `--trust-remote-code`만, `qwen35`는 `--reasoning-parser qwen3 --enable-auto-tool-choice --tool-call-parser qwen3_coder`를 붙입니다. 각 모델 카드가 요구한 것이 다르기 때문이며 catalog.md 서술과 일치합니다.
또 `qwen27`은 **compressed-tensors 설정이 체크포인트에 내장되어 있어 `--quantization fp8`을 추가하면 안 된다**고 문서가 경고하는데, 스크립트가 실제로 그 인자를 넣지 않습니다.

MTP는 `qwen35`에서만, `ENABLE_MTP=1`일 때 `--speculative-config '{"method":"qwen3_next_mtp","num_speculative_tokens":2}'`로 들어갑니다.

### 6.4 `serve_minimax_m3.sh` (114줄) — 대형·이종 하드웨어 경로

`VARIANT`(bf16/nvfp4)로 **엔진 자체가 갈립니다.**

| VARIANT | 엔진 | PROFILE | 병렬 |
|---|---|---|---|
| `bf16` | 로컬 vLLM | `h100-80x16` / `a100-80x16` | TP=8, PP=2 |
| | | `gpu-160x8` | TP=8, PP=1 |
| | | `custom` | `TP_SIZE` 필수 |
| `nvfp4` | **Docker + SGLang (digest 고정)** | `blackwell-96x4`만 허용 | `--tp-size 4` |

NVFP4 분기는 `lmsysorg/sglang@sha256:8cc6e6f9…`로 이미지 digest를 고정하고, 모델 저장소 안의 패치 파일 2개(`modelopt_quant.py`, `flashinfer_trtllm.py`)를 컨테이너 내부 경로에 read-only 마운트한 뒤,
`--moe-runner-backend flashinfer_cutlass --fp4-gemm-backend flashinfer_cutlass --attention-backend flashinfer` 및 4개의 `--disable-*` 플래그를 붙입니다. 모델 카드가 지정한 재현 경로를 그대로 옮긴 것이며 `PROFILE`이 다르면 즉시 `die`합니다.

**parser 이름 규칙이 엔진별로 다릅니다.** vLLM 분기는 `minimax_m3`(underscore), SGLang 분기는 `minimax-m3`(hyphen)입니다.
이는 `serving/sglang.md`가 명시한 규칙("MiniMax는 hyphen, Kimi는 underscore")과 일치하며, 같은 문서의 문제 해결 표에도 "parser가 동작하지 않으면 철자 확인" 항목으로 들어 있습니다.

### 6.5 스크립트 계층의 방어 수준 차이

| 스크립트 | API_KEY | GPU 수 | VRAM 총량 | 크기 기반 거부 |
|---|---|---|---|---|
| `serve_gguf.sh` | 검사 | 검사 | **검사** | `MIN_VRAM_GIB` 상수 |
| `serve_qwen36_fp8.sh` | 검사 | 검사 | 없음 | `a100*` PROFILE 자체를 거부 |
| `serve_qwen36_bf16.sh` | 검사 | 검사 | 없음 | PROFILE 블랙리스트(qwen35 3종) |
| `serve_minimax_m3.sh` | 검사 | **없음** | 없음 | PROFILE 화이트리스트 |

GGUF 경로만 실측 VRAM을 확인하고, vLLM 경로는 하드코딩된 PROFILE 규칙에 의존합니다. `serve_minimax_m3.sh`의 bf16 분기는 `require_gpu_count`조차 호출하지 않습니다(nvfp4 분기만 `require_gpu_count 4`).

## 7. 불일치 대조표

실측으로 확인한 항목만 싣습니다. `근거` 열은 재현 방법입니다.

### A. 문서 간 수치 충돌

| # | 항목 | 값 A | 값 B | 실측 판단 | 근거 |
|---|---|---|---|---|---|
| A-1 | **Qwen3-32B BF16 크기** | `README.md:58` → **66.9GB** | `model-options.md:18,184` · `hardware-matrix.md:135` → **65.5GB** | **README가 오류.** 66.9GB는 Laguna XS 2.1(33B-A3B)의 BF16 크기이며 model-options:19·354, coding-matrix:28,39, sources:126에서 그 모델 값으로 쓰임. 이론 하한 32B×2 = 64GB와도 65.5 쪽이 정합(+2.3%) | `grep -rn "66\.9\|65\.5"` — 66.9는 6곳 중 5곳이 Laguna |
| A-2 | **GLM-5.2 파라미터** | `model-options.md:332` · best-pick → **753B** | `uncensored/catalog.md:101` → **754B급** | 파생 모델 카드 기준 차이로 보이나 표기 불일치 | `grep -rn "753B\|754B"` |
| A-3 | **Kimi K2.7 Code 파라미터** | `model-options.md:240` → **약 1.1T** | `best-pick/8xh100.md:15` · `16xh100.md:16` → **1T** (K2.6과 묶어 표기) | best-pick이 K2.6(1T)과 K2.7(1.1T)을 한 행으로 합치며 1T로 표기 | 두 파일 대조 |

### B. 근거 없는 수치

| # | 항목 | 위치 | 문제 |
|---|---|---|---|
| B-1 | **Qwen3-Coder-480B-A35B** (INT4, SWE-bench Verified 69.6%) | `best-pick/8xh100.md:19,26` | 저장소 전체에서 이 2줄에만 존재. model-options 카탈로그 29행에 없고, hardware-matrix 판정에 없고, sources.md에 없고, **HF 링크조차 없음**. 크기가 없어 8×H100 적재 판정을 검산할 수 없음 |
| B-2 | **HLE 56 / 54.7** | `best-pick/8xh100.md:7,31` | "Thunder Compute·kingy.ai·tech-insider" 인용 후 `출처 목록은 [sources](../sources.md)에 준함`이라 적었으나 sources.md에 해당 사이트 **없음**. sources.md의 외부 호스트는 nvidia.com·kimi.com·artificialanalysis.ai·morphllm.com뿐 |
| B-3 | **GPU 대역폭·연산 피크** | `training-sizing.md:43-46` | A100 2.0TB/s·312TF, H100 3.35TB/s·989TF, MI300X 5.3TB/s·1,307TF, B300 8.0TB/s. sources.md 하드웨어 절은 제품 페이지 4개만 링크하며 **수치 인용 없음**. MI300X·B300은 sources.md에 **항목 자체가 없음** |
| B-4 | **DeepSeek V3.2 INT4** | `hardware-matrix.md:185` | 8장 열에 `INT4만 △`. 그러나 V3.2 INT4 체크포인트가 model-options·sources 어디에도 정의되지 않음(FP8 mixed 689GB만 존재) |
| B-5 | **MiniMax-M2.7 AWQ G32 155.3GB / NVFP4 139.9GB** | `coding-matrix.md:52-53` | 크기 수치가 실린 2행인데 두 저장소 모두 sources.md 미등재 |
| B-6 | **B300 BF16 피크 2,250~3,500 TFLOPS** | `training-sizing.md:115` | "자료마다 달라"라고만 적고 자료 미지정 |

### C. 계산식과 표 값의 관계

| # | 항목 | 실측 결과 |
|---|---|---|
| C-1 | memory-sizing §1 하한식 | **4행 전부 일치** (4.1절) |
| C-2 | memory-sizing §2 예산식 | **12행 전부 일치**, 6-GPU 행 포함 (4.2절) |
| C-3 | memory-sizing §6 K3 표 | **7행 전부 일치**, 장수 올림까지 재현 (4.3절) |
| C-4 | training-sizing §2 상태식 | **일치**. 단 35B QLoRA는 19.25GB → 표기 `20GB+`(상향 반올림) |
| C-5 | training-sizing §4 최소 장수식 | **12행 전부 일치** (4.4절) |
| C-6 | **training-sizing §6 MFU 불균일** | 값은 재현되나 **A100·MI300X는 35%, H100은 40%** 적용. 밴드(35~40%) 안이지만 행 간 비교가 왜곡됨 — 표상 H100/A100 = 3.75배, 동일 MFU 시 3.17배로 **약 18% 과장** (4.5절) |
| C-7 | **training-sizing §4 27B 메모 기준선 혼용** | "H100 8장이면 activation 여유 208GB"는 **명목 640GB** 기준(640−432). 같은 절의 최소 장수는 **85% 예산** 기준. 예산(544GB)으로 계산하면 112GB (검산: 640−432=208 / 544−432=112) |
| C-8 | 잔여 VRAM 서술 9건 | **전부 명목 VRAM 기준으로 일치** (4.6절) |

### D. 기준·체계 불일치

| # | 항목 | 내용 |
|---|---|---|
| D-1 | **판정 기호 2계통** | README 정의 `✅ △ 🧪 ❌`(총 165회) vs best-pick·upcoming의 `◎ ○ △ ✗`(총 41회, **정의 없음**). `best-pick/8xmi300x.md`는 한 표에서 `❌`와 `✗`를 혼용 |
| D-2 | **"잔여 VRAM" 기준선 2종** | best-pick·README 각주는 **명목 VRAM**, hardware-matrix §전제·memory-sizing은 **실용 예산**. 8×H100 GLM-5.2 W4A8이 "여유 240GB"(명목)와 "예산 544~576GB 내"(예산)로 병존 |
| D-3 | **실용 예산을 초과하는 △ 판정** | 8×H100·8×A100 80GB의 Kimi K2.6/K2.7 **595.2GB > 예산 상한 576GB**인데 ❌가 아닌 △. 문서가 "적재 경계"라 명시하므로 의도적이나, §전제 규칙의 유일한 예외 |
| D-4 | **엔진 권고 충돌 (GLM-5.2 W4A8)** | `best-pick/8xh100.md:24` → "vLLM TP=8" + `../serving/vllm.md` 링크. 그러나 `serving/vllm.md:20`은 "**W4A8 경로는 SGLang 전용이라 이 문서에 스크립트를 두지 않는다**"고 명시. `engine-selection.md:34,40`·`hardware-matrix.md:222`·`README.md:96`·`coding-matrix.md:30` 전부 SGLang |
| D-5 | **sources.md stale 조항** | `sources.md:175` "Kimi K3는 아직 실제 체크포인트 크기 대신 파라미터 × bits 이론 하한 사용". 그러나 같은 문서 `:62`가 "현재 safetensors 약 1560.9GB"라 적고, model-options·memory-sizing·hardware-matrix·engine-selection·best-pick 전부 실측 1,560.9GB를 사용 |
| D-6 | **`크기 순 정리` 정렬 역전 2곳** | 표 제목이 크기 순인데 ① MiniMax-M2.7 AWQ **119.8GB**가 124.5GB·127.2GB **뒤**(`model-options.md:25`) ② Qwen3.5-397B FP8 **406.2GB**가 MiniMax-M3 430GB **뒤**(`:33`) |
| D-7 | **기준일 표기 누락** | 코어 7종 중 `engine-selection.md`·`hardware-matrix.md`·`memory-sizing.md`에 기준일 블록 없음. model-options는 본문 첫 줄 "2026-07-19 기준"만 |

### E. 하드웨어 커버리지 결손

| 구성 | README | hardware-matrix §전제 | memory-sizing §2 | serving/README | best-pick |
|---|:-:|:-:|:-:|:-:|:-:|
| 2×2080 Ti · 2×4090 | O | O | O | O | — |
| A100 40GB 2·4·8장 | O | O | O | O | — |
| **A100 40/80GB 6장** | O | O | **없음** | **없음** | — |
| A100 80GB 2·4·8장 | O | O | O | O | — |
| H100 2·4·8·16장 | O | O | O | O | 8·16 |
| **H100 6장** | O | O | **없음** | **없음** | O |
| **8×MI300X** | O | **없음** | **없음** | **없음** | O |
| **8×B300** | O | **없음** | **없음** | **없음** | **없음** |

행 수로 보면 README 17행 → hardware-matrix 15행 → memory-sizing 9행 → serving 18행(단 6×H100·MI300X·B300 부재)입니다.
**8×B300은 README 표(2행)에만 있고 판정·예산·서빙 문서 어디에도 대응 항목이 없습니다.**

### F. 실행 코드 문제

| # | 항목 | 실측 |
|---|---|---|
| F-1 | **2×4090 VRAM 게이트 실패** | `laguna118-mini`·`mistral128-iq2m`의 `MIN_VRAM_GIB=48` → 필요 49,152 MiB. RTX 4090의 `memory.total`은 통상 24,564 MiB이므로 2장 = **49,128 MiB로 24 MiB 부족** → `require_total_vram_gib`가 `die`. 그런데 `rtx-4090.md`·`uncensored/hardware-matrix.md`·`serving.md`는 두 모델을 **2×4090 실험 옵션으로 안내**. (24,576 MiB로 보고하는 카드면 정확히 경계 통과) |
| F-2 | 게이트가 파일 크기와 무관 | 위 두 모델의 실제 파일은 41.32 / 40.03 GiB인데 게이트는 48 GiB로 **명목 전량**을 요구. 나머지 8개 별칭은 파일 대비 20~26% 여유를 둔 값이라 규칙이 균일하지 않음 |
| F-3 | `VISION=1` + `DOWNLOAD=0` | `serve_gguf.sh`의 mmproj 다운로드는 `DOWNLOAD=1` 블록 안에만 있으나 `--mmproj` 인자는 밖에서 추가됨 → 파일 없이 인자만 붙을 수 있음 |
| F-4 | 미문서화 PROFILE | `serve_minimax_m3.sh`의 `gpu-160x8`(TP=8, PP=1)이 `serving.md`에 없음. 문서는 `h100-80x16`과 `blackwell-96x4`만 안내 |
| F-5 | 방어 수준 불균일 | `serve_minimax_m3.sh` bf16 분기는 `require_gpu_count` 미호출. vLLM 계열 3종 모두 VRAM 실측 없음 (6.5절) |

### G. 링크·표기

| # | 항목 | 실측 |
|---|---|---|
| G-1 | **내부 상대 링크** | **깨진 링크 0건.** `.md` 상대 링크 전부 실존, `scripts/*.sh` 링크 전부 실존 |
| G-2 | **앵커 링크** | serving/README의 21개 앵커 + README·coding-matrix·model-options의 교차 앵커 전부 대상 제목 존재 (GitHub 앵커 규칙으로 대조) |
| G-3 | **SGLang 도메인 3종 혼용** | `docs.sglang.io`(19회) / `docs.sglang.ai`(1회, `sources.md:151`) / `cookbook.sglang.io`(1회, `model-options.md:236`). 같은 cookbook을 `docs.sglang.io/cookbook/autoregressive/…`와 `cookbook.sglang.io/autoregressive/…` 두 형태로 참조 |
| G-4 | **vLLM 문서 버전 경로 혼용** | `docs.vllm.ai/en/**latest**/…`(6회) vs `docs.vllm.ai/en/**stable**/…`(1회, `sources.md:147`) |
| G-5 | URL 중복 | 고유 139개가 429회 참조(평균 3.1회). 최다 `MiniMaxAI/MiniMax-M2.7` 15회 — 중복 자체는 문서 독립성 확보 목적이라 문제 아님 |

### H. 시의성

| # | 항목 | 실측 |
|---|---|---|
| H-1 | 저장소 기준일 | 코어 기준일 **2026-07-20**, 최근 갱신 **2026-08-04**(마지막 커밋 `4557a83`). 검산일 2026-08-24 기준 **20일 경과** |
| H-2 | **`upcoming/qwen3.8.md` 기한 경과** | 제목이 "다음 주 작업용", 작성일 2026-08-03. 그 "다음 주"가 **약 3주 지났고** 문서는 그대로 있음. 문서 자체가 "공개 시 6단계 수정 후 이 문서 삭제"를 지시하므로 현재 상태는 미처리 |
| H-3 | 기준일 3종 병존 | 2026-07-20(코어 5종) / 2026-07-30(training-sizing) / 2026-08-03(best-pick 5종·upcoming) / 2026-08-04(README 갱신·uncensored 6종) |
| H-4 | 단종·구세대 표기 | 명시적으로 "구세대"로 표기된 항목: DeepSeek V3.2(16xh100 표 "구세대, V4 Pro로 대체"), MiniMax M2/M2.1/M2.5(coding-matrix "기존 회귀 호환성이 필요할 때만"), Qwen3 계열(model-options "Qwen3.5/3.6보다 오래됐지만"). **RTX 2080 Ti(Turing, 2018년 세대)는 단종 GPU지만 별도 표기 없이 정규 구성으로 유지** — 의도된 범위(저사양 로컬 지원)로 판단 |

---

- 상위 구조: [ARCHITECTURE.md](ARCHITECTURE.md)
- 사용 절차와 갱신 규약: [USAGE.md](USAGE.md)
