# 모델·양자화 카탈로그

2026년 8월 이후 공개된 서버용 모델은 [서버용 신규 모델](models-2026-h2.md)에 따로 정리했으며 아래 순위에는 반영하지 않았습니다.

기존 표는 2026-07-19 기준입니다. Muse Glimmer 1.5, Qwen3.8과 Qwen4의 로컬 팩은 2026-12-24 기준이며 [전체 24종의 파일 크기와 합산 조건](local-model-files.md)을 따로 정리했습니다. 저장소 전체 history 용량이 아니라 현재 체크포인트 파일을 기준으로 했습니다.

> Uncensored, abliterated 파생 모델은 [최신 uncensored 모델 전용 카탈로그](uncensored-large-models/README.md)에서 별도로 다룹니다. Qwen3.6 27B/35B의 2×RTX 4090 실행부터 A100/H100와 MiniMax-M3급 클러스터까지 현재 모델 카드 기준으로 분리했습니다.

## 크기 순 정리

| 모델 | 포맷 | 현재 파일 크기 | 추천 최소 구성 | Hugging Face |
|---|---|---:|---|---|
| gpt-oss-20b | MXFP4 | 공식 runtime 16GB 이내 | GPU 16GB+ | [공식](https://huggingface.co/openai/gpt-oss-20b) |
| Qwen4-35B-A3B | Strata Compact-v3 | 본체 15.26GB | 1×4090 + RAM | [팩](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata/tree/7075570aadec5c33168c9295521d032bc2b83c48) |
| Muse Glimmer 1.5 30B | 공식 GGUF INT4-Q4_K | 본체 15.69GB | [1×4090](local-inference.md#rtx-4090-한-장) | [Meta](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa) |
| Qwen3.6-27B | GGUF Q4_K_M | 16.8GB | 2×2080 Ti 또는 1×4090 | [공식](https://huggingface.co/Qwen/Qwen3.6-27B) · [GGUF](https://huggingface.co/unsloth/Qwen3.6-27B-GGUF) |
| Qwen3.8-27B | Magnitude GGUF UD-Q4_K_XL | 본체 17.56GB | 1×4090 | [GGUF](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/tree/4ca720788d1e01f1bff70c033e0d0028fd02e502) |
| Gemma 3 27B | QAT Q4_0 GGUF | 18.1GB | 2×2080 Ti 또는 1×4090 | [QAT GGUF](https://huggingface.co/google/gemma-3-27b-it-qat-q4_0-gguf) |
| Qwen3-32B | GGUF Q4_K_M | 19.8GB | 1×4090 | [공식](https://huggingface.co/Qwen/Qwen3-32B) · [GGUF](https://huggingface.co/unsloth/Qwen3-32B-GGUF) |
| Qwen3.6-35B-A3B | GGUF Q4_K_M | 22.1GB | 1×4090, 짧은 context | [공식](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) · [GGUF](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF) |
| Qwen3.6-27B | FP8 | 30.9GB | 2×4090 | [FP8](https://huggingface.co/Qwen/Qwen3.6-27B-FP8) |
| Qwen3.6-35B-A3B | FP8 | 37.5GB | 2×4090 | [FP8](https://huggingface.co/Qwen/Qwen3.6-35B-A3B-FP8) |
| Qwen3-32B | BF16 | 65.5GB | 2×A100 40GB | [공식](https://huggingface.co/Qwen/Qwen3-32B) |
| Qwen3.8-Flash-Next | Strata GGUF Q2_0 | 조회 표 포함 66.42GB | 1×4090 + RAM 64GB + SSD | [GGUF](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF/tree/c3e6af47c7b11706ce9e81bf93044468c696c2aa) |
| Laguna XS 2.1 | BF16 (33B-A3B) | 66.9GB | 1×H100 또는 2×4090 양자화 | [공식](https://huggingface.co/poolside/Laguna-XS-2.1) |
| Qwen3.5-122B-A10B | GPTQ INT4 | 78.9GB | 2×A100/H100 80GB | [INT4](https://huggingface.co/Qwen/Qwen3.5-122B-A10B-GPTQ-Int4) |
| Nemotron-3-Super-120B-A12B | NVFP4 | 80.3GB | Blackwell 우선, Hopper는 W4A16 경로 확인 | [공식](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4) |
| gpt-oss-120b | MXFP4 | 공식 H100 80GB 한 장 | 1×H100 또는 2×A100 | [공식](https://huggingface.co/openai/gpt-oss-120b) |
| Qwen3-235B-A22B | GPTQ INT4 | 124.5GB | 2×80GB 또는 4×40GB | [INT4](https://huggingface.co/Qwen/Qwen3-235B-A22B-GPTQ-Int4) |
| Qwen3.5-122B-A10B | FP8 | 127.2GB | 2×H100 | [FP8](https://huggingface.co/Qwen/Qwen3.5-122B-A10B-FP8) |
| MiniMax-M2.7 | 커뮤니티 AWQ W4A16 | 119.8GB | 4×A100 40GB | [AWQ](https://huggingface.co/demon-zombie/MiniMax-M2.7-AWQ-4bit) |
| MiniMax-M2.7 | GGUF UD-Q4_K_S | 131.0GB | 4×A100 40GB | [GGUF](https://huggingface.co/unsloth/MiniMax-M2.7-GGUF) |
| DeepSeek V4 Flash | FP4+FP8 | 159.6GB | 8×H100, Hopper W4A16 TP=8 | [공식](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash) |
| MiniMax-M2.7 | 공식 FP8 | 230.1GB | 4×A100 80GB 또는 4×H100 | [공식](https://huggingface.co/MiniMaxAI/MiniMax-M2.7) |
| Qwen3.5-397B-A17B | GPTQ INT4 | 235.7GB | 4×80GB 또는 8×40GB | [INT4](https://huggingface.co/Qwen/Qwen3.5-397B-A17B-GPTQ-Int4) |
| Qwen3-235B-A22B | FP8 | 239.0GB | 4×H100 | [FP8](https://huggingface.co/Qwen/Qwen3-235B-A22B-FP8) |
| GLM-5.2 | 서드파티 W4A8 | 399.7GB | 8×H100 | [W4A8](https://huggingface.co/PhalaCloud/GLM-5.2-W4AFP8) |
| MiniMax-M3 | 공식 FP8 | 약 430GB | 8×H100 (KV 여유 ~200GB) | [공식](https://huggingface.co/MiniMaxAI/MiniMax-M3) |
| Qwen3.5-397B-A17B | FP8 | 406.2GB | 8×H100 | [FP8](https://huggingface.co/Qwen/Qwen3.5-397B-A17B-FP8) |
| Kimi K2.6 | 공식 Native INT4 | 595.2GB | 8×H100 경계, H200 권장 | [공식](https://huggingface.co/moonshotai/Kimi-K2.6) |
| Kimi K2.7 Code | Native INT4 | 595.2GB | 8×H100 경계, 16×H100 권장 | [공식](https://huggingface.co/moonshotai/Kimi-K2.7-Code) |
| DeepSeek V3.2 | FP8 mixed | 689GB | 16×H100 | [공식](https://huggingface.co/deepseek-ai/DeepSeek-V3.2) |
| GLM-5.2 | FP8 | 755.6GB | 16×H100 | [공식](https://huggingface.co/zai-org/GLM-5.2-FP8) |
| DeepSeek V4 Pro | FP4+FP8 | 864.7GB | 16×H100 | [공식](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) |
| Kimi K3 | 공식 MXFP4 | 1560.9GB | 16×H200/8×B300급, 공식 권장 64 accelerators | [공식](https://huggingface.co/moonshotai/Kimi-K3) |

## 로컬 추론 팩

[장비별 모델 선택표](local-inference.md) · [Strata](local-model-files.md#strata) · [Magnitude](local-model-files.md#magnitude) · [Basalt](local-model-files.md#basalt) · [원본과 라이선스](sources.md#qwen38과-qwen4)

| 계열 | 구조 | Basalt 카탈로그의 최대 컨텍스트 | 팩별 차이 |
|---|---|---:|---|
| Qwen3.8-27B | 27B 밀집 | 262,144 | Magnitude Q4 본체 17.56GB, Q6 25.30GB. Basalt QUASAR NVFP4 21.15GB |
| Qwen3.8-Flash-Next | 125B-A6B + 조회 표와 MTP | 262,144 | Strata Q2_0 66.42GB, Magnitude Q2_0과 초안 69.21GB. Basalt는 별도 변환 팩 |
| Qwen4-35B-A3B | 35B-A3B MoE | 1,048,576 | Strata Compact-v3와 보조 파일 28.20GB부터. Magnitude IQ2_S 조합 36.84GB, Basalt NVFP4 34.38GB |

실제 컨텍스트는 GPU, KV 정밀도와 동시 요청 수에 따라 줄어든다. Qwen3.8-27B와 Flash-Next의 용량을 서로 대입하지 않는다. [실행 전 확인](serving/local-moe.md)에서 엔진별 배치와 현재 장비에서 가능한 길이를 확인한다.

## Qwen3.6

Qwen3.6은 공식 오픈웨이트로 27B dense와 35B-A3B MoE가 제공됩니다. 코딩, agentic workflow, thinking preservation과 멀티모달을 중시합니다.

### 27B Dense vs 35B-A3B

| 항목 | Qwen3.6-27B | Qwen3.6-35B-A3B | 판단 |
|---|---:|---:|---|
| 전체/활성 파라미터 | 27B / 27B | 35B / 약 3B | 35B-A3B가 토큰당 연산량에 유리 |
| FP8 가중치 | 약 30.9GB | 약 37.5GB | 27B가 KV·runtime 공간에 유리 |
| GGUF Q4_K_M | 약 16.8GB | 약 22.1GB | 27B만 24GB 한 장에 여유 있게 적재 |
| GGUF Q3_K_M | 약 13.6GB | 약 16.6GB | 둘 다 24GB 한 장에 적재 가능 |
| SWE-bench Verified | 77.2 | 73.4 | 27B 우세 |
| SWE-bench Pro | 53.5 | 49.5 | 27B 우세 |
| Terminal-Bench 2.0 | 59.3 | 51.5 | 27B 우세 |
| LiveCodeBench v6 | 83.9 | 80.4 | 27B 우세 |
| GPQA Diamond | 87.8 | 86.0 | 27B 우세 |

벤치마크 값은 Qwen이 같은 모델 카드 표에서 공개한 결과입니다. 속도는 공식 tokens/s 비교값이 아니라 활성 파라미터와 배포 구조로 판단한 후보이므로, 실제 prompt 길이와 PCIe 토폴로지에서 측정해야 합니다. 이전 세대 최대 모델과의 비교는 [Qwen3.5 397B-A17B의 비교표](#qwen36-27b와-벤치마크-비교)를 참고하세요.

2×4090에서는 목적별 1순위가 달라집니다.

| 목적 | 1순위 | 포맷·배치 | 이유 |
|---|---|---|---|
| 코딩·추론 정확도 | Qwen3.6-27B | FP8, 2 GPU, 1 replica | 공식 코딩·추론 벤치마크 우세 |
| 단일 요청 생성 속도·agent loop | Qwen3.6-35B-A3B | FP8, 2 GPU, 1 replica | 약 3B만 활성화되는 MoE |
| 최대 총 처리량 | Qwen3.6-35B-A3B | Q3_K_M, GPU당 1 replica | PCIe GPU 간 통신 제거, 양자화 품질 손실 감수 |
| 품질을 유지한 2 replicas | Qwen3.6-27B | Q4_K_M, GPU당 1 replica | 16.8GB라 KV 캐시 여유가 더 큼 |
| 가장 간단한 로컬 실행 | Qwen3.6-27B | Q4_K_M, llama.cpp/Ollama | 한 GPU 완전 적재와 운영 편의 |

단일 사용자에게 하나만 고르면 27B FP8이 기본 추천입니다. 짧은 응답 지연과 긴 agent 반복이 더 중요하면 35B-A3B FP8을 먼저 벤치마크하고, 여러 요청의 총 처리량이 중요하면 GPU 간 분산보다 단일 GPU 복제본 두 개를 우선합니다.

### Qwen3.6-27B

- 27B dense
- native context 262,144
- BF16: 약 55.6GB
- FP8: 약 30.9GB
- GGUF Q4_K_M: 약 16.8GB
- GGUF Q3_K_M: 약 13.6GB

선택:

- 2×2080 Ti: Q4_K_M, llama.cpp layer split
- 2×4090: Q4 복제본 두 개 또는 FP8 한 복제본
- 2×A100 40GB 이상: BF16
- H100: FP8 또는 BF16 복제본

링크:

- [Qwen/Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B)
- [Qwen/Qwen3.6-27B-FP8](https://huggingface.co/Qwen/Qwen3.6-27B-FP8)
- [unsloth/Qwen3.6-27B-GGUF](https://huggingface.co/unsloth/Qwen3.6-27B-GGUF)

### Qwen3.6-35B-A3B

- 35B total, 약 3B activated
- BF16: 약 71.9GB
- FP8: 약 37.5GB
- GGUF Q4_K_M: 약 22.1GB
- GGUF Q3_K_M: 약 16.6GB

선택:

- 2×2080 Ti: Q3_K_M만 현실적
- 2×4090: FP8 한 복제본 또는 Q4를 GPU별 배치
- A100: BF16 또는 INT4/GGUF
- H100: FP8

링크:

- [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)
- [Qwen/Qwen3.6-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen3.6-35B-A3B-FP8)
- [unsloth/Qwen3.6-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF)

## Qwen3.5

### 35B-A3B

- 공식 GPTQ INT4: 약 24.4GB
- 4090 한 장의 24GB보다 파일 자체가 커서 단일 GPU 완전 적재는 불가
- 2×4090 TP/PP 또는 GGUF Q4 한 장 적재

링크:

- [Qwen3.5-35B-A3B](https://huggingface.co/Qwen/Qwen3.5-35B-A3B)
- [GPTQ INT4](https://huggingface.co/Qwen/Qwen3.5-35B-A3B-GPTQ-Int4)
- [GGUF](https://huggingface.co/unsloth/Qwen3.5-35B-A3B-GGUF)

### 122B-A10B

- FP8: 약 127.2GB
- GPTQ INT4: 약 78.9GB
- H100 2장에서는 FP8
- A100 40GB 4장 또는 A100 80GB 2장에서는 INT4

링크:

- [Qwen3.5-122B-A10B](https://huggingface.co/Qwen/Qwen3.5-122B-A10B)
- [FP8](https://huggingface.co/Qwen/Qwen3.5-122B-A10B-FP8)
- [GPTQ INT4](https://huggingface.co/Qwen/Qwen3.5-122B-A10B-GPTQ-Int4)

### 397B-A17B

- 397B total, 약 17B activated
- FP8: 약 406.2GB
- GPTQ INT4: 약 235.7GB
- 4×H100/A100 80GB: INT4
- 8×H100: FP8
- 8×A100 40GB/80GB: INT4

#### Qwen3.6-27B와 벤치마크 비교

두 모델 카드가 공통으로 보고한 항목만 비교합니다. 모두 자사 보고치이며 2026-08-03 기준입니다.

| 벤치마크 | Qwen3.5-397B-A17B (2026-02) | Qwen3.6-27B (2026-04) | 우세 |
|---|---:|---:|---|
| SWE-bench Verified | 76.4 | 77.2 | 27B |
| LiveCodeBench v6 | 83.6 | 83.9 | 사실상 동률 |
| AIME 2026 | 93.3 | 94.1 | 사실상 동률 |
| MMLU-Pro | 87.8 | 86.2 | 397B |
| MMLU-Redux | 94.9 | 93.5 | 397B |
| C-Eval | 93.0 | 91.4 | 397B |
| MMMU | 85.0 | 82.9 | 397B |
| VideoMME (자막) | 87.5 | 87.7 | 동률 |

- 코딩·agent 성능은 두 달 뒤에 나온 3.6-27B가 총 파라미터 15분의 1로 대등하거나 근소 우세합니다. 다만 활성 파라미터는 27B(전부) 대 17B라 토큰당 연산은 27B가 더 많습니다.
- 폭넓은 지식(MMLU 계열, C-Eval)과 비전은 397B가 1.5~2점 우세합니다.
- HMMT는 두 카드의 시험 연도가 달라(397B는 2025, 27B는 2026) 비교에서 제외했고, 397B 카드는 GPQA Diamond 대신 SuperGPQA만 보고해 이 항목도 제외했습니다.

링크:

- [Qwen3.5-397B-A17B](https://huggingface.co/Qwen/Qwen3.5-397B-A17B)
- [FP8](https://huggingface.co/Qwen/Qwen3.5-397B-A17B-FP8)
- [GPTQ INT4](https://huggingface.co/Qwen/Qwen3.5-397B-A17B-GPTQ-Int4)
- [vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen3.5-397B-A17B)

## Qwen3

Qwen3는 Qwen3.5/3.6보다 오래됐지만 dense와 MoE 크기 선택지가 넓고 엔진 지원이 안정적입니다.

### Qwen3-32B

- BF16: 약 65.5GB
- GGUF Q4_K_M: 약 19.8GB
- GGUF Q3_K_M: 약 16.0GB
- 2×2080 Ti에서는 Q3, 1×4090에서는 Q4
- 2×A100 40GB 이상에서는 BF16

링크:

- [Qwen/Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B)
- [unsloth/Qwen3-32B-GGUF](https://huggingface.co/unsloth/Qwen3-32B-GGUF)

### Qwen3-235B-A22B

- BF16: 약 470.2GB
- FP8: 약 239.0GB
- GPTQ INT4: 약 124.5GB
- H100 4장: FP8
- H100/A100 80GB 2장 또는 A100 40GB 4장: INT4

링크:

- [Qwen/Qwen3-235B-A22B](https://huggingface.co/Qwen/Qwen3-235B-A22B)
- [FP8](https://huggingface.co/Qwen/Qwen3-235B-A22B-FP8)
- [GPTQ INT4](https://huggingface.co/Qwen/Qwen3-235B-A22B-GPTQ-Int4)
- [GGUF](https://huggingface.co/unsloth/Qwen3-235B-A22B-GGUF)

## Kimi

### Kimi K2.6

- 1T total, 32B activated MoE
- 384 experts 중 routed expert 8개와 shared expert 1개 활성
- 멀티모달: text, image, video
- native context 256K
- 공식 Native INT4 compressed-tensors
- 체크포인트 약 595.2GB

8×H100 80GB의 명목 640GB에는 들어가지만 가중치 파일 기준 여유가 전체 약 44.8GB, GPU당 평균 약 5.6GB뿐입니다. 따라서 “실행 가능 최소선”이지 256K context 프로덕션 구성은 아닙니다.

권장 시작점:

- TP=8
- context 4K~8K, batch/concurrency 1부터
- tool call에는 `kimi_k2`, reasoning에는 `kimi_k2` parser 사용
- vLLM 0.19.1 또는 SGLang 0.5.10.post1 이상
- OOM이면 vision 입력 비활성화, context/KV dtype 조정 또는 H200/16×H100로 이동

공식 배포 예시는 8×H200 TP=8을 기준으로 합니다. 8×H100은 체크포인트 적재와 짧은 context의 smoke test부터 검증하고, 장기 agent 운영과 넓은 context는 H200 또는 더 많은 H100을 권장합니다.

- [공식 체크포인트](https://huggingface.co/moonshotai/Kimi-K2.6)
- [공식 배포 가이드](https://huggingface.co/moonshotai/Kimi-K2.6/blob/main/docs/deploy_guidance.md)
- [vLLM Kimi K2.5/K2.6 recipe](https://recipes.vllm.ai/moonshotai/Kimi-K2.5)
- [SGLang Kimi K2.6 cookbook](https://cookbook.sglang.io/autoregressive/Moonshotai/Kimi-K2.6)

### Kimi K2.7 Code

- 약 1.1T 파라미터
- Native INT4
- 체크포인트 약 595.2GB
- 설정상 최대 context 262,144

8×H100/A100 80GB에서는 체크포인트 적재 후 여유가 매우 작습니다. 16×H100에서는 안정적인 KV 공간을 확보할 수 있습니다.

- [공식 체크포인트](https://huggingface.co/moonshotai/Kimi-K2.7-Code)
- [vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K2.7-Code)

### Kimi K3

2026-07-27 오픈웨이트로 공개되었습니다.

- 2.8T total, 활성 104B (896 experts 중 16개 + KDA·gated MLA)
- 공식 체크포인트는 MXFP4 weights + MXFP8 activations의 QAT — 현재 safetensors 약 1560.9GB
- 1M context, MoonViT-V2 vision encoder(401M) 내장
- 라이선스: Kimi K3 License (HF `license:other`)
- 공식 권장: 64개 이상 accelerator supernode

가중치만 약 1.56TB이므로 16×H100 80GB(1.28TB)에는 들어가지 않습니다. SGLang cookbook은
H100/H200(multi-node), B200/GB200, B300/GB300, MI350X/MI355X를 다루며, 단일 노드 후보는
8×B300(2.3TB)·16×H200(2.25TB)급부터입니다. speculative decoding은 EAGLE이 아니라 전용
DSPARK draft(`RadixArk/Kimi-K3-DSpark`)를 사용합니다. 장문 context recipe는 PP 활성화와
DSPARK 비활성이 세트입니다.

- [공식 체크포인트](https://huggingface.co/moonshotai/Kimi-K3)
- [SGLang cookbook](https://docs.sglang.io/cookbook/autoregressive/Moonshotai/Kimi-K3)
- [vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K3)
- [Kimi K3 공식 블로그](https://www.kimi.com/blog/kimi-k3)

## MiniMax M2

MiniMax M2 계열은 약 230B total, 10B activated MoE이며 코딩 agent, tool use와 repository 작업에 초점을 둡니다. M2/M2.1/M2.5/M2.7의 현재 공식 체크포인트는 모두 약 230.1GB이고 같은 SGLang/vLLM 배포 가이드를 사용합니다.

## MiniMax M3

MiniMax M3(2026-06 공개)는 428B total, 약 23B activated MoE로, 오픈웨이트 최초로 frontier급 코딩 + 1M context + 네이티브 이미지·비디오 입력을 한 모델에 담았다고 주장합니다. MSA 구조로 1M context에서 prefill 약 9× 가속을 보고합니다.

- 공식 FP8: 약 430GB — 8×H100 적재, 잔여 ~200GB로 1M context KV 운용
- 벤치마크(자사 보고): SWE-bench Pro 59.0 — 자사 인프라 측정이므로 교차 검증 전 참고치
- [공식 체크포인트](https://huggingface.co/MiniMaxAI/MiniMax-M3)

### MiniMax M2.7

- 공식 포맷: block FP8, 약 230.1GB
- 최대 sequence length: 약 196K
- 4×A100 80GB: 공식 FP8 TP=4
- 4×A100 40GB: 공식 FP8 불가, community W4A16 약 119.8GB
- 4×A100 40GB GGUF 대안: UD-Q4_K_S 약 131.0GB
- 권장 엔진: SGLang 또는 vLLM

공식 M2.7 FP8은 A100 40GB 4장에는 들어가지 않습니다. 4×40GB의 W4A16/AWQ는 community quant이므로 코드 수정 성공률, tool call, 장문 반복과 OOM을 별도로 검증합니다.

라이선스상 개인 자체 호스팅과 비상업 연구는 허용되지만 상업적 사용은 MiniMax의 사전 서면 허가가 필요합니다.

- [MiniMaxAI/MiniMax-M2.7](https://huggingface.co/MiniMaxAI/MiniMax-M2.7)
- [M2.7 공식 GitHub](https://github.com/MiniMax-AI/MiniMax-M2.7)
- [공식 SGLang 배포 가이드](https://github.com/MiniMax-AI/MiniMax-M2.7/blob/main/docs/sglang_deploy_guide.md)
- [공식 vLLM 배포 가이드](https://github.com/MiniMax-AI/MiniMax-M2.7/blob/main/docs/vllm_deploy_guide.md)
- [vLLM recipe](https://github.com/vllm-project/recipes/blob/main/MiniMax/MiniMax-M2.md)
- [community AWQ W4A16](https://huggingface.co/demon-zombie/MiniMax-M2.7-AWQ-4bit)
- [Unsloth GGUF](https://huggingface.co/unsloth/MiniMax-M2.7-GGUF)
- [공식 LICENSE](https://github.com/MiniMax-AI/MiniMax-M2.7/blob/main/LICENSE)

## DeepSeek

### V4 Flash

- 284B total, 13B activated
- 1M context
- expert FP4 + 나머지 FP8
- 약 159.6GB
- H100은 원본 FP4 expert를 W4A16 Hopper 경로로 실행하므로 SGLang 검증 구성인 TP=8 권장
- 파일 크기만으로 4×H100 가능 판정을 내리지 않음

- [공식 체크포인트](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- [vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Flash)
- [SGLang DeepSeek V4 cookbook](https://docs.sglang.io/cookbook/autoregressive/DeepSeek/DeepSeek-V4)

### V4 Pro

- 1.6T total, 49B activated
- 약 864.7GB
- 16×H100 권장
- multi-node에서는 TP=8 + PP=2 또는 모델별 EP 비교

- [공식 체크포인트](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)
- [vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Pro)

## GLM-5.2

- 753B
- 공식 FP8: 약 755.6GB
- 서드파티 W4A8: 약 399.7GB (safetensors 파일 합계 기준)
- FP8은 16×H100
- W4A8은 Hopper 전용이며 8×H100/H200에서 SGLang으로 실행
- 제작자 기준 8×H100에서 가중치 적재 후 약 400K context 공간
- 8×H200 실측: MTP 미사용 단일 stream 75 tok/s, EAGLE 사용 118 tok/s
- W4A8은 SGLang 0.5.13.post1 이상만 검증됨, GLM-5.2 자체는 0.5.14부터 SGLang 공식 지원
- sampling 기본값(temperature 1.0·top_p 0.95)은 2026-07-07에야 W4A8 체크포인트에 추가됨 — 그 전에 받은 캐시는 재다운로드하거나 `top_p=0.95` 명시 (repetition loop 방지)

8×H100에서는 FP8 원본이 들어가지 않으므로 W4A8이 현실적인 경로입니다. `w4afp8`, FP8 KV cache, TP=8을 사용하고, NVFP4 체크포인트는 Blackwell용이므로 H100의 1순위로 두지 않습니다. 서드파티 양자화인 만큼 코딩, tool call, 장문 context 회귀를 자체 workload로 확인해야 합니다.

- [공식 FP8](https://huggingface.co/zai-org/GLM-5.2-FP8)
- [서드파티 W4A8](https://huggingface.co/PhalaCloud/GLM-5.2-W4AFP8)
- [NVIDIA NVFP4](https://huggingface.co/nvidia/GLM-5.2-NVFP4) — B200/Blackwell 우선, SGLang 0.5.15에서 프로덕션 튜닝(8×B300 단일 사용자 500+ tok/s 보고)
- [SGLang GLM-5.2 공식 cookbook](https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.2) — BF16·FP8·NVFP4 경로, MTP preset, multi-node 구성 (W4A8은 미포함)

## Laguna XS 2.1

Poolside의 agentic coding 특화 MoE입니다 (2026-07-02 공개).

- 33B total, 활성 3B
- BF16 약 66.9GB — 1×H100/MI300X 적재, 4bit 양자화 시 24GB급 가능
- 라이선스: OpenMDW-1.1
- 장시간 로컬 agent 작업이 목표라 소형 GPU 코딩 용도에서 Qwen3.6-35B-A3B의 대안

- [공식 체크포인트](https://huggingface.co/poolside/Laguna-XS-2.1)

## Nemotron 3

NVIDIA의 오픈 학습자료 공개 계열입니다. 배포 최적화 NVFP4 변형이 2026-07-06에 추가되었습니다.

- Super 120B-A12B NVFP4: 약 80.3GB — NVFP4는 Blackwell 네이티브, Hopper는 W4A16 경로 여부를 배포 전 확인
- Nano 30B-A3B BF16: 약 63.2GB — 1×H100/MI300X급
- Ultra 550B-A55B도 BF16/NVFP4로 공개되어 있음

- [Super 120B-A12B NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4)
- [Nano 30B-A3B BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16)
- [Ultra 550B-A55B BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16)

## gpt-oss

### gpt-oss-20b

- 약 22B total
- MXFP4
- 공식적으로 16GB 이내 실행
- 2080 Ti에서는 GGUF Q4와 llama.cpp/Ollama가 안전
- 4090에서는 GPU당 한 복제본

- [공식](https://huggingface.co/openai/gpt-oss-20b)
- [GGUF](https://huggingface.co/unsloth/gpt-oss-20b-GGUF)

### gpt-oss-120b

- 117B total, 5.1B activated
- 공식적으로 H100 80GB 한 장
- 8×H100에서는 GPU당 최대 8개 독립 복제본 구성 가능
- A100은 MXFP4 software kernel을 먼저 검증

- [공식](https://huggingface.co/openai/gpt-oss-120b)

## 양자화 선택 규칙

| GPU 세대 | 1순위 | 2순위 | 피할 것 |
|---|---|---|---|
| Turing, RTX 2080 Ti | GGUF Q4/Q3, GPTQ | AWQ | FP8/MXFP4 전용 최신 kernel 가정 |
| Ada, RTX 4090 | FP8, GPTQ/AWQ, GGUF Q4 | BF16 소형 모델 | NVLink를 전제로 한 TP |
| Ampere, A100 | BF16, GPTQ/AWQ INT4 | INT8, weight-only FP8 fallback | FP8 W8A8 네이티브 성능 가정 |
| Hopper, H100 | FP8, GPTQ/AWQ, INT4 | FP4 software/mixed kernel | 체크포인트가 들어간다는 이유로 KV 공간 무시 |
