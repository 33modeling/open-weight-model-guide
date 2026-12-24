# 서버용 신규 모델 (2026년 8~12월)

vLLM과 SGLang으로 서빙할 신규 모델의 파일 크기, GPU 구성, 공식 실행 명령, 라이선스를 정리합니다. 개인 PC의 Strata·Basalt·Magnitude 구성은 [로컬 추론 가이드](local-inference.md)에서 다룹니다.

> 기준일: 2026-12-24 (Hy4.1-flash, INTELLECT-4, Nemotron-Labs Cascade 3은 2026-12-25 추가)
>
> 크기는 Hugging Face의 현재 `.safetensors` 또는 `.gguf` 파일 합계(decimal GB)입니다. 벤치마크는 별도 표기가 없으면 제작사 모델 카드의 값이며, 이 저장소에서 재현하지 않았습니다.
>
> 관련 문서: [이전 모델 카탈로그](model-options.md) · [로컬 추론 가이드](local-inference.md) · [출처](sources.md#서버용-신규-모델)

## 구성별 시작점

| GPU 구성 | 먼저 시도할 모델 | 포맷·크기 | 비고 |
|---|---|---|---|
| 2×RTX 2080 Ti | [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | [GGUF UD-Q4_K_M](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF) 16.6GB | llama.cpp layer split |
| 1×RTX 4090 | [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | [NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) 17.4GB | vLLM 공식 recipe에 RTX 4090 포함 |
| 2×RTX 4090 | Muse Glimmer 1.5 NVFP4 복제본 2개 또는 [Qwen3.8-27B FP8](https://huggingface.co/Qwen/Qwen3.8-27B-FP8) | GPU당 17.4GB / 전체 30.9GB | 코딩은 Muse를 GPU별로 배치. Qwen FP8은 한국어 문서 비교용 분산 구성 |
| 1×H100 | [Qwen4-35B-A3B FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | 60.2GB | GPU 39.7GB, n-gram 표는 RAM 20.5GB |
| 1~2×H100 | [Mistral 5 Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | 63.3GB | 모델 카드는 1장, vLLM recipe는 TP=2 |
| 8×H100, 모델 하나 | [GLM-5.3 W4A8](https://huggingface.co/PhalaCloud/GLM-5.3-W4AFP8) | 399.7GB | 서드파티 양자화이므로 정확도 확인 필요 |
| 8×H100, 공식 체크포인트 | [MiniMax-M3.1-Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) | 252.4GB | 상업 이용 조건 확인 |
| 8×H100, MIT 라이선스 | [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | 510.3GB | Engram 표 약 197GB를 RAM에 둠 |
| 16×H100 | [GLM-5.3](https://huggingface.co/zai-org/GLM-5.3) | 755.6GB | 공식 FP8, 2노드 TP=16 |
| 8×B300 | [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) 또는 [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) | 780.2GB / 1561.3GB | 둘 다 TP=8 recipe 제공 |

A100은 확인한 신규 모델의 공식 recipe에 없습니다. Qwen3.8-27B는 BF16이 55.6GB로 이전 27B와 같아 2×A100 40GB의 우선 시험 대상입니다.

## 모델 목록

| 모델 | 공개일 | 전체 / 활성 | 공식 파일 크기 | context | 라이선스 |
|---|---|---:|---:|---:|---|
| [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | 2026-08 | 27B / 27B | BF16 55.6GB · FP8 30.9GB | 262K, 최대 1M 확장 | Apache-2.0 |
| [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) | 2026-08 | 125B / 6B + n-gram 51B | BF16 360.0GB · FP8 185.5GB | 262K, 최대 1M 확장 | Qwen Community 1.0 |
| [Qwen3.8-2.4T-A95B](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B) | 2026-08 | 2.4T / 95B | BF16 4892.4GB · FP8 2496.1GB | 262K, 최대 1M 확장 | Qwen3.8-Max |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 2026-12 | 35B / 3B + n-gram 20B | BF16 113.6GB · FP8 60.2GB | 1M | Apache-2.0 |
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | 2026-12 | 30B / 30B | BF16 59.6GB · NVFP4 17.4GB | 1M | Apache-2.0 |
| [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | 2026-11 | 26B / 3.4B, 반복 포함 5.4B | 20.2GB | 1M | Apache-2.0 |
| [Mistral 5 Nano Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | 2026-12 | 95B / 6.7B | 63.3GB | 1M | Mistral 5 Ecosystem |
| [Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air) | 2026-11 | 124B / 5.5B | 129.3GB | 1M | MIT |
| [Nemotron-Labs Cascade 3 30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | 2026-12 | 30B / 3B | 63.2GB | 1M | OpenMDW 1.1 |
| [INTELLECT-4](https://huggingface.co/PrimeIntellect/INTELLECT-4) | 2026-12 | 284B / 13B | 296.3GB | 1M | MIT |
| [ERNIE 5.5 Flash Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) | 2026-11 | 280B / 14B | 165.9GB | 1M | Apache-2.0 |
| [GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) | 2026-08 | 320B / 18B | 328.3GB | 1M | MIT |
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | 2026-12 | 220B / 12B, Engram 64B 포함 | BF16 440.5GB | 1M | Tencent Hy |
| [Hy4-flash](https://huggingface.co/tencent/Hy4-flash) | 2026-11 | 220B / 12B, Engram 64B 포함 | BF16 440.5GB | 1M | Tencent Hy |
| [MiniMax-M3.1-Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) | 2026-10 | 428B / 23B | 252.4GB | 1M | MiniMax Community |
| [Mistral 5 Flash Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | 2026-12 | 422B / 24B | 258.3GB | 1M | Mistral 5 Ecosystem |
| [Inkling 2 Small](https://huggingface.co/thinkingmachines/Inkling-2-Small) | 2026-11 | 594B / 17B | 393.5GB | 1M | Apache-2.0 |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | 2026-12 | 552B / 입력 8B·생성 16B + Engram 197B | 510.3GB | 1M | MIT |
| [GLM-5.3](https://huggingface.co/zai-org/GLM-5.3) | 2026-08 | 744B / 40B | FP8 755.6GB | 1M | GLM-5.3 |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | 2026-12 | 744B, Loop 구조 | FP8 780.2GB | 1M | GLM-5.4 |
| [DeepSeek-V4-Pro-0813](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro-0813) | 2026-08 | V4 Pro 후속 가중치 | 892.7GB | 1M | MIT |
| [Mistral Large 4](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B) | 2026-09 | 1T / 52B | 1060.6GB | 1M | Mistral Ecosystem |
| [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) | 2026-11 | 2.8T / 104B | 1561.3GB | 1M | Kimi K3.1 Pro |

### n-gram 표가 있는 모델

Qwen3.8-Flash-Next, Qwen4, DeepSeek V4.1, Hy4는 큰 n-gram(Engram) 표를 사용합니다. 이 표는 RAM이나 SSD에 둘 수 있어 체크포인트 전체 크기만으로 GPU 요구량을 판단하지 않습니다.

- Qwen4-35B-A3B FP8: GPU 39.7GB, RAM 20.5GB. 실행 중 KV cache와 여유 메모리는 별도입니다.
- Qwen3.8-Flash-Next FP8: H100에서는 표를 RAM으로 옮기는 설정이 필요합니다.
- DeepSeek V4.1 Flash: 표가 약 197GB이고, 8×H100 recipe는 이를 RAM에 둡니다.

## 성능

### 27B~35B급

[Meta 모델 카드](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4/blob/main/README.md)에 실린 `xhigh` 비교입니다. `AA`는 Artificial Analysis 평가이며 나머지 항목은 Meta가 보고한 값입니다.

| 평가 | Muse Glimmer 1.5 | Qwen4-35B-A3B | Qwen3.8-27B | Inkling 2 Mini |
|---|---:|---:|---:|---:|
| Intelligence Index v5.0.2 (AA) | 34 | 25 | 20 | 20 |
| Terminal-Bench 4.1 (AA) | 34.9 | 21.2 | 5.6 | 5.6 |
| FrontierCode 2.0 (AA) | 26.2 | 16.1 | 14.9 | 15.1 |
| DeepSWE v1.1 | 74.1 | 63.0 | 49.1 | 48.2 |
| MMMU Pro | 80 | 76 | 76 | 75 |

이 다섯 지표에서는 Muse Glimmer 1.5가 앞섭니다. [한국어 문서 평가와 추가 지표](local-inference.md#추천-근거)에서는 결과가 달라집니다. [4090에서 Strata 또는 Magnitude를 쓸 때](local-inference.md#rtx-4090-한-장)는 위 vLLM용 NVFP4와 별개로 공식 INT4 GGUF를 확인합니다.

### Qwen3.6-27B에서 Qwen3.8-27B로 교체

Qwen 모델 카드의 비교입니다. FP8 크기는 두 모델 모두 30.9GB입니다.

| 평가 | Qwen3.8-27B | Qwen3.6-27B |
|---|---:|---:|
| SWE-bench Pro | 61.7 | 53.5 |
| Terminal-Bench 2.1 | 73.0 | 63.4 |
| DeepSWE 1.1 | 42.2 | 13.3 |
| LiveCodeBench v6 | 90.3 | 83.9 |
| GPQA Diamond | 89.2 | 87.8 |

### 대형 모델

모델 카드마다 실행 환경과 benchmark 버전이 다르므로 서로 다른 행의 출처를 섞어 순위를 만들지 않습니다.

| 출처 | 비교 |
|---|---|
| GLM-5.3 모델 카드 | DeepSWE 1.1: GLM-5.3 66.9, GLM-5.2 46.2, Kimi K3 67.5, DeepSeek-V4-Pro-0813 62.7 |
| MiniMax 모델 카드 | DeepSWE 1.1: M3.1 Flash 73.7, DeepSeek V4.1-Flash-1017 77.0, GLM-5.3 66.9 |
| DeepSeek 모델 카드 | Terminal-Bench 4.1: V4.1-Flash-1214 61.1, V4.1-Flash-1017 39.2, Kimi K3.1 Pro 68.2 |
| Mistral 모델 카드(AA) | Terminal-Bench 4.1: DeepSeek V4.1-Flash-1214 53.0, Mistral 5 Flash 44.4, GLM-5.3 40.9 |

DeepSeek V4.1-Flash-1214의 Terminal-Bench 4.1은 자사 보고 61.1, Mistral이 인용한 AA 결과 53.0으로 다릅니다.

## 실행 명령

아래 명령은 2026-12-24의 [vLLM recipes](https://recipes.vllm.ai/)를 기준으로 합니다. 최신 이미지와 버전은 각 링크에서 확인합니다. 외부에 공개할 때는 `--api-key`를 추가합니다.

### RTX 4090: Muse Glimmer 1.5

Docker 이미지는 `vllm/vllm-openai:muse-glimmer-15`입니다. RTX 4090은 NVFP4 가중치를 읽을 수 있지만 Blackwell의 FP4 연산 가속은 사용하지 못합니다.

```bash
vllm serve meta-models/Muse-Glimmer-1.5-30B-NVFP4 \
  --generation-config auto \
  --max-model-len auto \
  --tensor-parallel-size 1 \
  --max-num-seqs 16 \
  --language-model-only \
  --enable-auto-tool-choice \
  --tool-call-parser muse_glimmer \
  --reasoning-parser muse_glimmer
```

[공식 recipe](https://recipes.vllm.ai/meta-models/Muse-Glimmer-1.5-30B)

### 2×RTX 2080 Ti: Qwen3.8-27B

기존 Qwen3.6-27B 설정에서 모델만 바꾼 시작점이며 이 구성에서 실행하지는 않았습니다.

```bash
llama-server \
  -hf unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M \
  -ngl 999 \
  --split-mode layer \
  --tensor-split 1,1 \
  --ctx-size 8192 \
  --parallel 1 \
  --jinja
```

### 1×H100: Qwen4-35B-A3B

vLLM nightly 또는 `vllm/vllm-openai:qwen4` 이미지가 필요합니다.

```bash
vllm serve Qwen/Qwen4-35B-A3B-FP8 \
  --trust-remote-code \
  --enable-prefix-caching \
  --tensor-parallel-size 1 \
  --max-model-len auto \
  --disable-flashinfer-autotune \
  --kv-cache-dtype nvfp4 \
  --attention-config.indexer_kv_dtype fp8 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen4 \
  --reasoning-parser qwen4 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3,"index_share_for_mtp_iteration":true}'
```

[공식 recipe](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B)

### 8×H100: Qwen3.8-Flash-Next

FP8 체크포인트는 일반 TP=8로 실행할 수 없으며 expert parallel을 함께 사용합니다.

```bash
vllm serve Qwen/Qwen3.8-Flash-Next-FP8 \
  --tensor-parallel-size 8 \
  --enable-expert-parallel \
  --moe-backend triton \
  --max-num-seqs 256 \
  --enable-prefix-caching \
  --kv-cache-dtype fp8 \
  --attention-config.indexer_kv_dtype fp8 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3}' \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3
```

[공식 recipe](https://recipes.vllm.ai/Qwen/Qwen3.8-Flash-Next)

### 8×H100: MiniMax-M3.1-Flash

H100에서는 DSpark speculative decoding을 사용할 수 없습니다. 이미지는 `vllm/vllm-openai:minimax-m31-flash`입니다.

```bash
vllm serve MiniMaxAI/MiniMax-M3.1-Flash \
  --tensor-parallel-size 8 \
  --reasoning-parser minimax_m3 \
  --block-size 128 \
  --kv-cache-dtype fp8 \
  --attention-config '{"indexer_kv_dtype":"fp8"}' \
  --compilation-config '{"cudagraph_mode":"FULL_AND_PIECEWISE"}' \
  --max-model-len 262144 \
  --max-num-seqs 80 \
  --limit-mm-per-prompt '{"video":0}' \
  --disable-hybrid-kv-cache-manager \
  --moe-backend marlin \
  --enable-auto-tool-choice \
  --tool-call-parser minimax_m3
```

[공식 recipe](https://recipes.vllm.ai/MiniMaxAI/MiniMax-M3.1-Flash)

### 8×H100: DeepSeek-V4.1-Flash-1214

Engram 표를 담을 RAM 약 197GB와 별도 여유가 필요합니다. 공식 recipe의 H100 기본 모델은 1017 버전이며, 1214는 구조와 설정이 같은 후속 가중치입니다.

```bash
export VLLM_ENGINE_READY_TIMEOUT_S=3600
export VLLM_USE_V2_MODEL_RUNNER=1

vllm serve deepseek-ai/DeepSeek-V4.1-Flash-1214 \
  --tokenizer-mode deepseek_v41 \
  --engram-config '{"cpu_offload":true}' \
  --max-num-batched-tokens 4096 \
  --tensor-parallel-size 8 \
  --tool-call-parser deepseek_v41 \
  --enable-auto-tool-choice \
  --reasoning-parser deepseek_v41 \
  --mm-encoder-tp-mode data
```

[공식 recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash)

### 8×H100: Hy4.1-flash

2026-12-22에 공개된 Hy4-flash의 후속 모델입니다. 이미지는 `vllm/vllm-openai:hy41-flash`입니다.

```bash
vllm serve tencent/Hy4.1-flash \
  --dtype bfloat16 \
  --max-model-len 131072 \
  --max-num-batched-tokens 8192 \
  --limit-mm-per-prompt '{"image":1,"video":0}' \
  --tensor-parallel-size 8 \
  --reasoning-parser hy_v4 \
  --tool-call-parser hy_v4 \
  --speculative-config '{"num_speculative_tokens":7,"method":"dfly"}'
```

[공식 recipe](https://recipes.vllm.ai/tencent/Hy4.1-flash)

### 8×H100: GLM-5.3-Flash

```bash
vllm serve zai-org/GLM-5.3-Flash \
  --tokenizer-mode glm5_next \
  --tensor-parallel-size 8 \
  --disable-flashinfer-autotune \
  --tool-call-parser glm47 \
  --enable-auto-tool-choice \
  --reasoning-parser glm47
```

[공식 recipe](https://recipes.vllm.ai/zai-org/GLM-5.3-Flash)

### 16×H100: GLM-5.3

두 노드에서 아래 명령을 실행하고 `NODE_RANK`를 각각 0과 1로 지정합니다. 1번 노드에는 `--headless`를 추가합니다.

```bash
export GLOO_SOCKET_IFNAME="${IFACE_NAME}"
export NCCL_SOCKET_IFNAME="${IFACE_NAME}"

vllm serve zai-org/GLM-5.3 \
  --tokenizer-mode glm5_next \
  --tensor-parallel-size 16 \
  --nnodes 2 \
  --node-rank "${NODE_RANK}" \
  --master-addr "${HEAD_IP}" \
  --kv-cache-dtype fp8 \
  --tool-call-parser glm47 \
  --enable-auto-tool-choice \
  --reasoning-parser glm47
```

[공식 recipe](https://recipes.vllm.ai/zai-org/GLM-5.3)

GLM-5.4도 SGLang에 2×8 H100 구성이 있으나 2026-12-24 현재 `Not Verified`입니다. Kimi K3.1 Pro의 SGLang H100 구성은 TP=32입니다.

## 라이선스 확인

| 모델 | 주요 조건 |
|---|---|
| Qwen3.8-Flash-Next | 모델 API 사업이나 AI 업무 도구 사업에 사용하려면 별도 계약 필요. 내부 사용은 예외 |
| Qwen3.8-2.4T | 위 사업을 하면서 계열사 포함 연 매출이 5천만 달러를 넘으면 별도 계약 필요. 내부 사용은 예외 |
| MiniMax-M3.1-Flash | 상업 이용 시 모델 이름 표시와 통지 필요. 연 매출 2천만 달러 초과 제품은 사전 허가 필요 |
| Mistral 5 Nano·Flash | 모델 API 사업자 또는 연 매출 10억 달러 초과 기업은 별도 계약 필요. 임시 내부 평가는 예외 |
| Hy4-flash, Hy4.1-flash | 연 매출 5천만 달러를 넘는 모델 API 사업자, 또는 월 사용자 1억 명을 넘는 제품은 별도 계약 필요 |
| GLM-5.3 | 연 매출 100억 달러를 넘는 모델 API 사업자는 보안 심사 필요 |
| GLM-5.4 | 연 매출 10억 달러를 넘는 모델 API 사업자는 보안 심사 필요 |
| Kimi K3.1 Pro | 연 매출 2천만 달러를 넘는 모델 API 사업자는 별도 계약 필요. 월 사용자 1억 명 또는 월 매출 2천만 달러를 넘는 제품은 모델 이름 표시. 내부 사용은 예외 |

요약이므로 실제 사용 전에는 각 저장소의 라이선스 원문을 확인합니다.
