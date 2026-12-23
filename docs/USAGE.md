# 사용 방법 (USAGE)

이 저장소를 **질문에서 출발해** 쓰는 방법, 새 모델·하드웨어를 넣는 절차, 수치를 갱신하는 규약, 그리고 실제로 자주 틀리는 지점을 정리합니다.

> 구조 개요는 [ARCHITECTURE.md](ARCHITECTURE.md), 표 스키마와 검산 결과는 [CODE.md](CODE.md).

## 1. 질문별 진입 경로

문서 목록을 훑지 말고 **질문에 맞는 문 하나**로 들어가십시오. 각 경로는 실제 문서 앵커까지 지정했습니다.

### Q1. "이 GPU에 이 모델이 올라가나?"

가장 빈번한 질문이며 **정확히 4단계**입니다.

```text
1) model-options.md 「크기 순 정리」에서 모델 행을 찾아 '현재 파일 크기' 확인
2) hardware-matrix.md §전제에서 내 구성의 '실용 가중치 예산' 확인
3) 크기 ≤ 예산 하한  → 여유,  예산 범위 안 → 조건부,  예산 상한 초과 → 재검토
4) hardware-matrix.md 구성별 표에서 그 모델 행의 판정 기호와 '조건' 열을 읽는다
```

**작동 예 — 8×H100(640GB)에 Qwen3.5-397B-A17B FP8:**

| 단계 | 값 | 출처 |
|---|---|---|
| 파일 크기 | 406.2GB | [model-options.md](model-options.md) 크기 순 정리 |
| 실용 예산 | 544~576GB | [hardware-matrix.md](hardware-matrix.md) §전제 |
| 비교 | 406.2 < 544 → 여유 | 예산 하한 대비 −137.8GB |
| 판정 | `✅`, 8장/16장 모두 | hardware-matrix H100 표 |
| 실행 | TP=8, `--kv-cache-dtype fp8`, 65536 | [serving/vllm.md](serving/vllm.md#8x-h100-qwen35-397b) |

**반례 — 같은 구성에 Kimi K2.6 Native INT4:** 595.2GB는 예산 상한 576GB를 **넘습니다**. 그래서 판정이 `✅`가 아니라 `△`이고, 조건이 "TP=8, 4K~8K, concurrency 1부터"로 붙습니다.
명목 640GB만 보면 44.8GB가 남는 것처럼 보이지만 그 44.8GB에 CUDA context·activation·통신 버퍼·KV가 전부 들어가야 합니다.

> 명목 VRAM에서 뺀 "잔여"와 실용 예산은 다른 기준선입니다. 문서 안에 두 표기가 섞여 있으니(CODE.md D-2) **판정은 항상 실용 예산으로** 하십시오.

### Q2. "이 구성에서 지금 뭘 띄우는 게 제일 낫나?"

목적이 하나로 정해져 있지 않다면 README, 하나만 고르고 싶다면 best-pick입니다.

- 목적별 여러 후보: [README.md 구성별 대표 시작점](../README.md) — 구성마다 `목표 / 모델 / 포맷·가중치 / 엔진` 4열
- **하나만**: [best-pick/README.md](best-pick/README.md) — 6×H100 / 8×H100 / 16×H100 / 8×MI300X 4개 구성만 존재
- 목적별 결정표(더 상세): [hardware-matrix.md §8×H100](hardware-matrix.md#8h100), [§Qwen3.6 27B vs 35B-A3B](hardware-matrix.md#qwen36-27b-dense-vs-35b-a3b-결정표)

**"1순위"가 하나가 아닌 것이 정상입니다.** 8×H100만 해도 장문 context는 GLM-5.2 W4A8, agent 품질은 Kimi 계열 경계 구성, 최신 대형 MoE는 DeepSeek V4 Flash, 안정 서비스는 397B FP8, coding agent 처리량은 MiniMax-M2.7 TP=4 복제본 두 개로 갈립니다.

### Q3. "코드 작업만 시킬 건데?"

[coding-matrix.md](coding-matrix.md)로 **직행**하십시오. hardware-matrix를 거치면 답이 달라집니다.

이유: coding-matrix는 코드 생성·repository 수정·terminal 작업·tool calling·장시간 agent loop만으로 다시 정렬한 표입니다. 범용 순위와 결과가 갈리는 대표 사례가 문서에 명시되어 있습니다 — 8×A100의 Qwen3.5-397B-A17B는 자사 보고 코딩 성적이 총 파라미터 **15분의 1**인 Qwen3.6-27B와 사실상 같습니다(SWE-bench Verified 76.4 대 77.2).
코딩 정확도만 목표라면 27B 복제본 여러 개가 대안이고, 397B는 지식 폭과 KV 여유가 목적일 때 고릅니다.

`구성별 코딩 1순위` 표(19행)에서 **같은 GPU 구성에 행이 여러 개**인 이유는 코딩 정확도 / 단일 요청 지연 / 여러 agent 총 처리량이 서로 다른 목표이기 때문입니다.

### Q4. "vLLM이야 SGLang이야?"

[engine-selection.md 「결론」](engine-selection.md) 표(8행)에서 환경 한 줄을 찾으면 1·2순위가 나옵니다. 그다음 「기능 비교」(15행)로 필요한 기능이 있는지 확인합니다.

빠른 기준:

| 상황 | 선택 |
|---|---|
| H100/A100 프로덕션 API, 높은 동시성 | vLLM |
| 대형 MoE · 반복 prefix · agent · 구조화 출력 | SGLang (RadixAttention, EP, PD 분리) |
| 4090/2080 Ti GGUF, CPU offload | llama.cpp |
| 가장 간단한 로컬 실행 | Ollama |
| 16×H100 multi-node | 둘 다 후보 — 실제 workload로 벤치마크 |

**모델이 엔진을 강제하는 경우가 있습니다.** GLM-5.2 W4A8은 SGLang 전용 경로로 보는 것이 안전하고(제작자가 0.5.13.post1 이상만 검증), DeepSeek V4 Flash의 H100 검증 구성은 SGLang TP=8, Kimi K2.7 Code는 vLLM 공식 recipe가 기준입니다.

### Q5. "학습(파인튜닝)에 얼마 드나?"

[training-sizing.md](training-sizing.md)로 분기합니다. **추론 문서의 수치를 학습에 쓰면 안 됩니다.** 입력이 파일 크기가 아니라 파라미터 수이기 때문입니다.

```text
1) §1에서 대상 모델을 7B / 27B / 35B 중 하나에 매핑
2) §2에서 방식 선택 → 상태 메모리 확인
      Full FT  = params × 16 bytes   (7B 112GB · 27B 432GB · 35B 560GB)
      LoRA     = params × 2 + α
      QLoRA    = params × 0.55 + α
3) §4에서 GPU별 '최소'(이론)와 '권장'(실무) 장수 확인
4) §6에서 학습 시간(GPU일) 확인 → 달력 일수 = GPU일 ÷ 장수
```

**작동 예 — 27B를 H100으로 full fine-tuning:**
상태 432GB → 최소 7장(432 ÷ 68) → 권장 8장(노드 단위) → 47 GPU일 ÷ 8장 = **약 6일**.

주의: §6 표의 MFU가 행마다 다릅니다(A100·MI300X 35%, H100 40%). GPU 간 배수를 그대로 믿지 말고 같은 MFU로 환산해서 비교하십시오(CODE.md C-6).

### Q6. "이 숫자 믿어도 되나?"

[sources.md](sources.md)에서 해당 계열 섹션을 찾습니다. 크기 수치라면 「체크포인트 크기 측정」 절이 방법론입니다 — Hub API `siblings[].size` 중 `.safetensors`/`.gguf` 합산.

**신뢰도 등급을 이렇게 읽으십시오.**

| 표기 | 뜻 | 대응 |
|---|---|---|
| `공식 FP8`, `공식 Native INT4` | 개발사 체크포인트 | 그대로 사용 |
| `서드파티`, `커뮤니티 AWQ`, `community quant` | 제3자 양자화 | 자체 test suite로 회귀 검증 필수 |
| `자사 보고`, `업로더 자체 측정` | 교차 검증 안 됨 | 참고치로만 |
| sources.md에 없음 | 근거 미확인 | CODE.md 7절 B 항목 확인 |

### Q7. "검열 없는(uncensored) 모델을 로컬에 올리고 싶다"

[uncensored-large-models/README.md](uncensored-large-models/README.md)의 **독립 트랙**으로 가십시오. 코어 문서의 수치와 섞지 마십시오 — 근거의 성격이 다릅니다(공식 릴리스가 아니라 커뮤니티 파생 체크포인트).

이 트랙만 실행 스크립트가 있습니다.

```bash
cd docs/uncensored-large-models
export API_KEY='replace-with-a-long-random-secret'

# 먼저 리허설: 실제 실행 없이 명령만 출력
DRY_RUN=1 MODEL=qwen27 PROFILE=4090x2 ./scripts/serve_qwen36_fp8.sh

# 다운로드만
DOWNLOAD_ONLY=1 MODEL=qwen40-q6 GPU_COUNT=2 ./scripts/serve_gguf.sh

# 기동
MODEL=qwen27 PROFILE=4090x2 ./scripts/serve_qwen36_fp8.sh
```

`DRY_RUN=1`을 먼저 돌리는 것을 권합니다. `run()`이 실제 실행 없이 `%q` 이스케이프된 명령만 출력하므로 인자를 눈으로 확인할 수 있습니다.

### Q8. "Qwen3.8이나 Qwen4를 로컬에서 돌리려면?"

[장비별 선택](local-inference.md) → [파일별 용량](local-model-files.md) → [Strata·Magnitude·Basalt 실행](serving/local-moe.md) 순서로 확인합니다. 27B와 Flash-Next는 [실제 배포 파일](model-options.md#로컬-추론-팩)을 사용합니다. [당시 2.4T 전망](upcoming/qwen3.8.md)은 과거 기록으로 남깁니다.

## 2. 새 모델 추가 절차

순서를 지켜야 합니다. 카탈로그가 먼저이고 판정이 나중입니다.

```text
[1] 크기 실측
      curl -fsSL 'https://huggingface.co/api/models/ORG/REPO?blobs=true' |
        jq -r '.siblings[] | [.rfilename, .size] | @tsv'
      → .safetensors / .gguf 합산, byte ÷ 1e9 = decimal GB
[2] sources.md 에 계열 섹션 추가 (링크 + 구조 + 크기 + 버전 요구 + 라이선스)
[3] model-options.md 「크기 순 정리」에 행 추가  ← 크기 순 위치를 지켜서 삽입
[4] model-options.md 에 계열 절 추가 (파라미터·활성·context·포맷별 크기·링크)
[5] hardware-matrix.md 해당 구성 표에 행 추가 + 판정 기호 부여
[6] 코딩 특화면 coding-matrix.md, 엔진 제약이 있으면 engine-selection.md
[7] 실행 명령이 필요하면 serving/{엔진}.md 에 절 추가 + serving/README.md 바로가기 행
[8] 구성 최강 후보면 best-pick/{구성}.md 순위표 갱신
[9] README.md 구성별 대표 시작점 · 모델 계열 목록
```

**판정 기호 부여 규칙** (README 정의 준수):

```text
크기 ≤ 실용 예산 하한          → ✅
크기가 예산 범위 안 또는 조건부  → △  (조건 열에 context·concurrency·kernel 조건 명시)
서드파티 양자화·비네이티브 정밀도·CPU offload → 🧪
크기 > 명목 VRAM               → ❌
```

`△`와 `🧪`를 구분하십시오. `△`는 **용량** 문제, `🧪`는 **커널·품질 보증** 문제입니다. 둘 다면 `✅/🧪`처럼 병기한 선례가 coding-matrix에 있습니다.

**빠뜨리기 쉬운 것:**

- `sources.md`를 건너뛰고 표에만 넣기 → 현재 미등재 저장소가 9개 있습니다(CODE.md 5.4)
- 크기 순 정리 표에 순서를 안 지키고 끝에 붙이기 → 현재 역전 2곳(CODE.md D-6)
- 자사 보고 벤치마크에 꼬리표를 안 달기 → "자사 보고", "교차 검증 전 참고치"를 반드시 병기

## 3. 새 하드웨어 추가 절차

"새 GPU가 나오면 행 하나만 추가한다"가 설계 의도입니다. 다만 **행을 넣어야 할 표가 여러 개**입니다.

```text
[1] memory-sizing.md §2  — GPU당 예약값 결정 (VRAM 규모에 맞춰: 80GB급은 8~12GB)
[2] memory-sizing.md §2  — 구성별 실용 예산 행 = 명목 − (장수 × 예약)
[3] memory-sizing.md §3  — 세대·네이티브 우선 정밀도·주의점
[4] hardware-matrix.md §전제 — 명목 VRAM / 실용 예산 / 정밀도·통신 특성
[5] hardware-matrix.md    — 모델 × 장수 매트릭스에 열 또는 절 추가
[6] README.md 「포함된 하드웨어」 — 명목 VRAM / 주 연결 방식 / 권장 용도
[7] README.md 구성별 대표 시작점 — 새 절
[8] training-sizing.md §3 — 학습 대상이면 VRAM·대역폭·BF16 피크
[9] training-sizing.md §4·§5·§6 — 장수 3표 + LoRA 표 + 시간 표에 행
[10] serving/README.md   — GPU 구성별 바로가기 행
[11] best-pick/          — 구성 전용 픽 문서가 필요하면 신규 파일 + README 목록
```

**현재 이 절차가 완결되지 않은 사례가 있습니다.** 8×MI300X와 8×B300은 README 표와 memory-sizing §3에는 있지만 hardware-matrix §전제·memory-sizing §2 예산표·serving 바로가기에는 **행이 없습니다**. 6-GPU 구성도 memory-sizing §2와 serving에 없습니다(CODE.md 7절 E).
새 하드웨어를 넣을 때 이 결손을 반복하지 마십시오.

**검산 필수**: 예산 행을 넣었으면 `명목 − 장수×예약`을 직접 계산해 대조하십시오. 기존 12행의 검산은 CODE.md 4.2에 있습니다. 단일 3050·4090·5090 예산은 같은 식으로 각각 3~4GB, 19~21GB, 26~28GB입니다.

## 4. 수치 갱신 규약

### 4.1 크기 수치

- 단위는 **decimal GB**(byte ÷ 1,000,000,000). GiB와 섞지 마십시오. 커뮤니티 트랙이 `854.18 GB = 795.6 GiB`를 병기한 것이 좋은 선례입니다.
- 소수 첫째 자리까지가 코어 관례, 커뮤니티 트랙은 둘째 자리입니다.
- 값이 바뀌면 **한 곳만 고치면 안 됩니다.** 크기 수치는 평균 3.1회 중복 참조됩니다. 예: `595.2`는 23곳, `55.6`은 21곳, `230.1`은 16곳에 있습니다.

```bash
# 갱신 전 반드시 영향 범위 확인
grep -rn "595\.2" --include=*.md .
```

### 4.2 기준일

- 수치를 바꾸면 그 문서의 기준일 블록을 함께 올립니다.
- 코어 7종 중 `engine-selection.md`·`hardware-matrix.md`·`memory-sizing.md`에는 기준일 블록이 아예 없습니다. 추가할 때 함께 넣는 것이 좋습니다.
- README는 `기준일: YYYY-MM-DD (최근 갱신 YYYY-MM-DD)` 형식으로 두 날짜를 유지합니다.

### 4.3 벤치마크

- 반드시 출처와 성격을 병기: "자사 보고", "교차 검증 전 참고치", "업로더 자체 측정".
- 서로 다른 모델 카드의 값을 비교할 때는 **공통 보고 항목만** 씁니다. model-options의 397B vs 27B 비교표가 선례입니다 — HMMT는 시험 연도가 달라(2025 대 2026), GPQA는 한쪽이 SuperGPQA만 보고해서 제외했다고 명시합니다.
- 자사 주장만으로 best-pick 순위를 바꾸지 않습니다(`upcoming/qwen3.8.md`가 명문화).

### 4.4 판정 기호

- 코어 문서는 README 정의 4종(`✅ △ 🧪 ❌`)을 씁니다.
- `best-pick/`·`upcoming/`은 별도 4종(`◎ ○ △ ✗`)을 쓰며 정의가 없습니다. 새로 쓸 때는 **문서 안에 범례를 넣거나**(upcoming이 그렇게 함) 코어 기호로 통일하십시오. 한 표에서 `❌`와 `✗`를 섞지 마십시오.

### 4.5 링크

- SGLang 문서는 `docs.sglang.io`로 통일하십시오. 현재 `docs.sglang.ai`(1회)·`cookbook.sglang.io`(1회)가 섞여 있습니다.
- vLLM 문서는 `docs.vllm.ai/en/latest/`가 다수이고 `stable`이 1회입니다.
- 상대 링크는 현재 전부 유효합니다(깨진 링크 0건). 파일을 옮기면 앵커까지 확인하십시오.

## 5. 자주 틀리는 지점

실제 문서에 경고로 박혀 있는 함정들입니다.

### 5.1 파일 크기 = 필요 VRAM이 아니다

가장 큰 오해입니다. 파일이 명목 VRAM보다 작아도 CUDA context, KV cache, activation, NCCL 버퍼, CUDA Graph, 엔진 workspace, vision encoder, speculative draft가 같은 메모리를 씁니다.
그래서 hardware-matrix가 판정 전에 §전제부터 두었습니다.

### 5.2 여러 GPU의 메모리는 자동 합산되지 않는다

2×24GB ≠ 48GB GPU 하나입니다. NVLink bridge가 있어도 VRAM이 합쳐지지 않습니다. 엔진이 가중치와 KV를 분할해야 합니다.

### 5.3 NVLink 없는 2×4090에서 "두 장 다 쓰기"가 항상 빠른 것은 아니다

모델이 한 장에 들어가면 **GPU당 독립 복제본**이 대체로 낫습니다(PCIe 통신 제거).
한 복제본이 필요하면 vLLM 공식 지침대로 **PP=2를 먼저** 비교하고, 안 되면 TP=2로 측정합니다.

### 5.4 A100에서 FP8 성능을 기대하지 않는다

A100(Ampere)에는 FP8 Tensor Core가 없습니다. software fallback이나 weight-only kernel로 **적재는 되더라도** H100과 같은 연산 경로가 아닙니다.
스크립트도 이를 강제합니다 — `serve_qwen36_fp8.sh`는 `PROFILE=a100*`을 받으면 즉시 종료하고 BF16 스크립트로 보냅니다.

### 5.5 FP4/NVFP4/MXFP4는 세대별로 다른 것이다

- NVFP4 체크포인트는 **Blackwell용**입니다. H100의 1순위로 두지 마십시오.
- H100에서 DeepSeek V4의 원본 FP4 expert는 **W4A16 Hopper 경로**로 실행됩니다. 그래서 파일이 159.6GB여도 4×H100으로 정하지 않고 공식 검증 구성인 TP=8을 따릅니다.
- CDNA 3(MI300X)는 FP4 미지원이고 CUDA 전용 INT4 kernel이 비호환일 수 있습니다.

### 5.6 TP=N이 항상 되는 것은 아니다

**6장 구성이 대표적입니다.** attention head 수·expert 수가 6으로 나눠지지 않는 모델이 많습니다.
모델 카드에서 divisibility를 확인하고, 안 되면 TP=2×PP=3 또는 4장+2장 분리 운용으로 갑니다.
MiniMax는 pure TP=8을 공식 지원하지 않으므로 8 GPU 한 복제본이 필요하면 TP4+EP 또는 DP+EP 구성을 따릅니다 — `--tensor-parallel-size 8`만 쓰면 안 됩니다.

### 5.7 parser 이름은 엔진마다 철자가 다르다

같은 모델인데 엔진이 다르면 이름이 바뀝니다.

| 모델 | vLLM | SGLang |
|---|---|---|
| MiniMax M2.7 | `minimax_m2` | `minimax-m2` / reasoning은 `minimax-append-think` |
| MiniMax M3 | `minimax_m3` | `minimax-m3` |
| Kimi K2 계열 | `kimi_k2` | `kimi_k2` (underscore 동일) |

**MiniMax는 hyphen, Kimi는 underscore**가 기억법입니다. OOM 조정 중에도 parser 인자는 제거하지 마십시오 — 응답 형식의 일부입니다.

### 5.8 OOM이 나면 줄이는 순서가 정해져 있다

| 순서 | llama.cpp | vLLM | SGLang |
|---:|---|---|---|
| 1 | `--ctx-size` 축소 | `--max-model-len` 축소 | `--context-length` 축소 |
| 2 | `--parallel` 축소 | `--max-num-seqs` 축소 | `--max-running-requests` 축소 |
| 3 | `--fit-target` 증가 | `--gpu-memory-utilization` 축소 | `--mem-fraction-static` 축소 |
| 4 | 더 작은 GGUF quant | FP8 KV 또는 더 작은 checkpoint | FP8 KV, `--chunked-prefill-size` 축소 |
| 5 | GPU layer 일부 CPU offload | GPU·노드 수 증가 | GPU·노드 수 증가 |

`--mem-fraction-static`은 "높을수록 빠름"이 아닙니다. 너무 높으면 CUDA graph와 runtime buffer 공간이 사라지므로 0.80~0.90에서 조정합니다.

### 5.9 context는 모델 카드 최대값에서 시작하지 않는다

`8K → 16K → 32K → 64K → 128K` 순서로 올리며 단계마다 peak VRAM과 최대 concurrency를 다시 측정합니다.
Qwen이 128K 이상을 권해도 그 공식 예시는 **8 GPU 기준**입니다. 2×4090에서는 16K~32K로 시작합니다.

### 5.10 체크포인트 캐시가 오래되면 기본값이 없을 수 있다

GLM-5.2 W4A8의 sampling 기본값(temperature 1.0·top_p 0.95)은 **2026-07-07에야** 체크포인트에 추가되었습니다. 그 전에 받은 로컬 캐시로 서빙하면 기본값이 비어 repetition loop가 날 수 있습니다.
체크포인트는 2026-07-21에도 갱신되었으므로 배포 전 로컬 캐시 revision을 Hub와 대조하거나 요청마다 `top_p=0.95`를 명시하십시오.
`Huihui-Qwen3.6-35B-A3B-abliterated`도 2026-05-03 이전 체크아웃은 vision tensor prefix 문제가 있습니다.

### 5.11 커뮤니티 quant는 공개 benchmark로 판정하지 않는다

공식 품질 보증 체크포인트가 아니므로 **자신의 repository test suite**로 봅니다. coding-matrix가 지정한 확인 항목:

- repository 단위 수정 성공률
- tool-call JSON과 reasoning parser 정상 동작
- 긴 diff에서 반복·누락 여부
- SWE-style test 통과율
- 30분 이상 agent loop의 OOM과 출력 손상

### 5.12 스크립트 VRAM 게이트가 2×4090을 막을 수 있다

`laguna118-mini`와 `mistral128-iq2m`은 `MIN_VRAM_GIB=48`이라 **49,152 MiB**를 요구합니다. RTX 4090의 `memory.total`은 보통 24,564 MiB이므로 2장 합계 49,128 MiB로 **24 MiB 부족**해 기동 전에 종료됩니다.

```bash
# 내 카드가 얼마로 보고하는지 먼저 확인
nvidia-smi --query-gpu=index,name,memory.total --format=csv
```

문서(`rtx-4090.md`, `uncensored/hardware-matrix.md`)는 두 모델을 2×4090 실험 옵션으로 안내하므로 안내와 게이트가 어긋납니다. 우회하려면 `MIN_VRAM_GIB` 상수를 조정하거나 문서 권고대로 Qwen3.6·Agents-A1을 쓰십시오.

### 5.13 문서 간 충돌을 만나면

CODE.md 7절 대조표를 먼저 확인하십시오. 현재 알려진 충돌 중 실무에 바로 영향을 주는 것:

| 충돌 | 어느 쪽을 따를 것인가 |
|---|---|
| Qwen3-32B BF16 66.9GB(README) vs 65.5GB(나머지) | **65.5GB**. 66.9GB는 Laguna XS 2.1 값이며 이론 하한(64GB)과도 65.5 쪽이 정합 |
| GLM-5.2 W4A8을 vLLM으로(best-pick) vs SGLang으로(나머지 전부) | **SGLang**. `serving/vllm.md`가 해당 스크립트를 두지 않았다고 명시 |
| Kimi K3 크기 이론 하한(sources.md:175) vs 실측 1,560.9GB | **1,560.9GB**. 같은 문서 62행과 전 문서가 실측을 사용 |

## 6. 점검 체크리스트

문서를 고친 뒤 아래를 돌려 회귀를 확인하십시오. 전부 저장소 루트에서 실행합니다.

```bash
# 1) markdownlint (설정: MD013·MD060 off, MD024 siblings_only)
npx markdownlint-cli2 "**/*.md"

# 2) 상대 링크 대상 존재 확인
grep -rnoE '\]\([^)#h][^)]*\.md[^)]*\)' --include=*.md . | while IFS= read -r l; do
  src=$(echo "$l"|cut -d: -f1); tgt=$(echo "$l"|sed 's/.*](//;s/)$//;s/#.*//')
  [ -f "$(dirname "$src")/$tgt" ] || echo "BROKEN: $src -> $tgt"
done

# 3) 크기 수치 중복 반영 확인 (예: 595.2 를 바꿨다면)
grep -rn "595\.2" --include=*.md .

# 4) 표 행 수 변화 확인
grep -c '^|' docs/model-options.md docs/hardware-matrix.md

# 5) 스크립트 문법 + 리허설
bash -n docs/uncensored-large-models/scripts/*.sh
DRY_RUN=1 MODEL=qwen27 PROFILE=4090x2 \
  ./docs/uncensored-large-models/scripts/serve_qwen36_fp8.sh
```

계산식을 손댔다면 [CODE.md 4절](CODE.md#4-재계산-검증)의 재계산 표와 다시 대조하십시오. 현재 상태에서는 하한식·예산식·K3 표·학습 상태식·최소 장수식이 **전부 일치**합니다.

## 7. 배포 전 최종 확인

`memory-sizing.md` §8이 저장소 전체의 결론입니다. 표의 `✅`는 출발점이지 결론이 아닙니다.

```text
1. 체크포인트 크기를 현재 파일 기준으로 확인
2. GPU 세대가 그 포맷의 kernel을 지원하는지 확인
3. 짧은 context, batch 1로 적재
4. idle 잔여 VRAM 기록
5. 목표 input length의 prefill 측정
6. concurrency를 하나씩 증가
7. p95 latency와 peak VRAM 기록
8. OOM 직전이 아닌 5~10% 여유 설정을 운영값으로 선택
```

최종 판정은 "들어간다/안 들어간다"가 아니라 **세 항목**입니다.

- 목표 context를 제공하는가
- 목표 동시 요청을 처리하는가
- 목표 latency와 tokens/s를 만족하는가

---

- 구조 개요: [ARCHITECTURE.md](ARCHITECTURE.md)
- 스키마·검산·대조표: [CODE.md](CODE.md)
