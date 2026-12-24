# 대용량 메모리 PC: RTX PRO 6000 · DGX Spark · Mac · Ryzen AI Max

메모리 64~512GB를 한 GPU나 통합 메모리로 쓰는 장비에서 실행할 모델을 정리합니다. RTX 3050~5090 구성은 [로컬 추론 가이드](local-inference.md)에서 다룹니다.

> 기준일: 2026-12-25
>
> 이 저장소에서 장비를 실측하지 않았습니다. 공개 속도에는 측정 주체를 표시합니다.
>
> 관련 문서: [서버용 신규 모델](models-2026-h2.md) · [개인 PC 엔진](serving/local-moe.md) · [출처](sources.md#대용량-메모리-pc)

## 장비 비교

| 장비 | 메모리 | 대역폭 | 적합한 용도 |
|---|---:|---:|---|
| RTX PRO 6000 Blackwell | 96GB 전용 | 1,792GB/s | 여러 명이 쓰는 API, 75GB 이하 모델 |
| Mac Studio M5 Ultra | 96~512GB 통합 | 1,200GB/s | 개인용 대형 모델, 저소음 |
| Mac Studio M5 Max | 36~128GB 통합 | 460~614GB/s | 27B~35B급 개인용 |
| DGX Spark | 64GB 또는 128GB 통합 | 273GB/s | CUDA 개발, MoE 모델 |
| Ryzen AI Max+ 395 | 최대 128GB 통합 | 256GB/s | MoE 모델, Windows·Linux 겸용 PC |

통합 메모리는 운영체제와 앱도 함께 사용합니다. 128GB 장비에서 128GB 모델을 실행할 수는 없습니다.

## 속도를 결정하는 값

토큰 하나를 만들 때 활성 가중치를 모두 읽으므로 생성 속도의 상한은 대략 `메모리 대역폭 ÷ 활성 가중치 크기`입니다. 실제 속도는 이보다 낮고, speculative decoding을 쓰면 높아질 수 있습니다.

밀집 모델인 Muse Glimmer 1.5 30B NVFP4 17.4GB를 기준으로 계산한 상한입니다. Mac과 Ryzen에서는 비슷한 크기의 GGUF나 MLX 파일을 쓴다고 가정했습니다.

| 장비 | 이론 상한 |
|---|---:|
| RTX PRO 6000 | 약 103 tok/s |
| M5 Ultra | 약 69 tok/s |
| M5 Max, 614GB/s | 약 35 tok/s |
| DGX Spark | 약 16 tok/s |
| Ryzen AI Max+ 395 | 약 15 tok/s |

DGX Spark와 Ryzen AI Max는 메모리 용량에 비해 대역폭이 낮습니다. 밀집 모델보다 활성 파라미터가 적은 Qwen4-35B-A3B나 Qwen3.8-Flash-Next 같은 MoE가 유리합니다.

## 장비별 모델

| 장비 | 모델 | 포맷·크기 | 근거 |
|---|---|---|---|
| RTX PRO 6000 | [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) | NVFP4 17.4GB | vLLM·SGLang 공식 지원 |
| RTX PRO 6000 | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | FP8 60.2GB 또는 NVFP4 46.9GB | n-gram 표까지 GPU에 적재 가능 |
| RTX PRO 6000 | [Nemotron 3.5 Super VL 120B-A12B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4) | NVFP4 75.0GB | SGLang에서 짧은 입력으로 실행 확인 |
| DGX Spark 128GB | Qwen4-35B-A3B | FP8 60.2GB | vLLM·SGLang 공식 지원 |
| DGX Spark 128GB | Nemotron 3.5 Super VL 120B-A12B | NVFP4 75.0GB | SGLang에서 GSM8K 300문항 실행 확인 |
| Mac 128GB | Muse Glimmer 1.5 30B | BF16 59.6GB | vLLM recipe에 Apple 128GB 구성 제공 |
| Mac 32GB 이상 | Qwen3.8-27B, Qwen4-35B-A3B | 4bit MLX | [Splash](https://github.com/incoai/splash), llama.cpp |
| Ryzen AI Max+ 395 128GB | [Qwen3.8-Flash-Next](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF) | UD-IQ4_XS 93.7GB | Strata 사용자 측정 |

DGX Spark에서 Qwen3.8-27B도 공식 지원되지만 위의 계산처럼 단일 요청 속도가 낮습니다.

## 공개된 속도

장비, 모델, 입력 길이가 달라 행 사이의 순위로 사용하지 않습니다.

| 장비 | 모델·엔진 | 결과 | 측정 주체 |
|---|---|---:|---|
| RTX PRO 6000 | Qwen4 NVFP4, SGLang, MTP | 204 tok/s | SGLang |
| RTX PRO 6000 | 위 구성에서 n-gram 표를 RAM에 배치 | 200 tok/s | SGLang |
| Ryzen AI Max+ 395, 70W 노트북 | Flash-Next UD-IQ4_XS, Strata, 입력 8K | 입력 969, 생성 59 tok/s | 사용자 |
| Ryzen AI Max+ 395, 70W 노트북 | 위 구성, 입력 128K | 입력 1,031, 생성 42 tok/s | 사용자 |
| M5 Pro, GPU 20코어 | 27B, llama.cpp / Splash | 16 / 74 tok/s | Splash |
| M5 Pro, GPU 20코어 | 35B-A3B, llama.cpp / Splash | 69 / 175 tok/s | Splash |

SGLang 결과는 요청 하나씩 처리한 전체 출력 속도이며, n-gram 표를 RAM으로 옮기면 GPU 메모리 최고 사용량이 46.9GiB에서 27.9GiB로 줄었습니다.

## 실행 명령

명령은 2026-12-25의 [vLLM recipes](https://recipes.vllm.ai/)를 기준으로 합니다.

### RTX PRO 6000에서 Muse Glimmer 1.5

```bash
vllm serve meta-models/Muse-Glimmer-1.5-30B-NVFP4 \
  --generation-config auto \
  --max-model-len auto \
  --tensor-parallel-size 1 \
  --enable-auto-tool-choice \
  --tool-call-parser muse_glimmer \
  --reasoning-parser muse_glimmer \
  --max-num-seqs 64 \
  --speculative-config '{"method":"dflash","model":"meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant","num_speculative_tokens":15}'
```

DGX Spark에서는 `--gpu-memory-utilization 0.7`을 추가합니다.

### DGX Spark에서 Qwen4

```bash
vllm serve Qwen/Qwen4-35B-A3B-FP8 \
  --trust-remote-code \
  --enable-prefix-caching \
  --tensor-parallel-size 1 \
  --max-model-len auto \
  --disable-flashinfer-autotune \
  --kv-cache-dtype nvfp4 \
  --attention-config.indexer_kv_dtype fp8 \
  --gpu-memory-utilization 0.75 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen4 \
  --reasoning-parser qwen4 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3,"index_share_for_mtp_iteration":true}'
```

DGX Spark에서 GPU 메모리 비율을 0.85로 높이면 운영체제에 약 8GB만 남아 서버가 강제 종료될 수 있다고 SGLang 문서가 안내합니다. 0.75 안팎에서 시작합니다.

### Mac에서 Qwen3.8-27B

Splash는 M3 이상과 macOS 26.4 이상이 필요합니다.

```bash
splash serve --model unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M
```

## 구매 전 확인

1. 사용할 모델의 파일 크기에 KV cache와 운영체제 몫을 더합니다.
2. 여러 명이 동시에 쓰면 대역폭과 vLLM 지원이 중요하므로 RTX PRO 6000을 먼저 비교합니다.
3. 긴 문서를 자주 넣는다면 생성 속도와 별도로 입력 처리 속도를 확인합니다.
4. CUDA 전용 코드가 필요하면 Mac과 Ryzen AI Max는 제외합니다.
