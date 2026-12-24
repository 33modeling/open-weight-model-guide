# 출처와 측정 기준

기존 서버 표의 기준일은 2026-07-20입니다. 로컬 엔진 자료는 2026-12-24에 따로 확인했습니다. 하드웨어는 NVIDIA 공식 사양, 모델은 개발사의 공식 Hugging Face 저장소, 엔진은 공식 문서를 우선했습니다.

## 국내 개발 모델

2026-12-25에 Hugging Face Hub API로 크기와 공개일을 확인했습니다. 성능, 실행 명령, 라이선스는 [모델 목록](korean-models.md#모델-목록)에 연결된 각 모델 카드와 라이선스 원문을 사용했습니다.

## 임베딩·OCR·음성 모델

- 크기와 언어: [용도별 모델](companion-models.md)에 연결된 각 모델 카드
- 한국어 검색 비교: [Kanana-2 Embedding](https://huggingface.co/kakaocorp/kanana-2-1.3b-embedding)
- 실행: [vLLM pooling models](https://docs.vllm.ai/en/latest/models/pooling_models/), [vLLM recipes](https://recipes.vllm.ai/)

## 대용량 메모리 PC

- 사양: [DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [RTX PRO 6000](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/), [Mac Studio](https://www.apple.com/mac-studio/specs/), [Ryzen AI Max+ 395](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html)
- Ryzen 대역폭은 256-bit LPDDR5x-8000에서 계산: `256 ÷ 8 × 8 = 256GB/s`
- 속도: [SGLang Qwen4](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B), [Strata 사용자 측정](https://github.com/Niko1221/Strata), [Splash](https://github.com/incoai/splash)

## 서버용 신규 모델

2026-12-24에 Hugging Face Hub API로 파일 크기와 공개일을 확인했습니다. 모델별 링크는 [서버용 신규 모델](models-2026-h2.md#모델-목록)에 있습니다.

- 성능: 각 제작사의 모델 카드. Artificial Analysis 수치는 Meta와 Mistral 모델 카드에 인용된 값
- 실행 명령: [vLLM recipes](https://recipes.vllm.ai/)
- 하드웨어 지원: [SGLang cookbook](https://docs.sglang.io/llms.txt)
- 라이선스: 각 Hugging Face 저장소의 라이선스 파일
- 그 밖의 로컬 도구: [llama.cpp server 인자](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md), [HyperQwen 측정 결과](https://github.com/syv-ai/HyperQwen/blob/main/qwen4/docs/results.md), [Project Maya 라이선스](https://github.com/mw00/project-maya/blob/main/LICENSES.md)

## 로컬 추론 엔진

[장비별 판정](local-inference.md) · [파일 크기 원장](local-model-files.md) · [실행 절차](serving/local-moe.md)

릴리스는 설치 기준, 커밋 링크는 조사한 소스 기준이다. 릴리스 바이너리와 이후 소스가 다를 수 있다. 모델 지원은 해당 버전의 카탈로그와 모델별 명령을 함께 확인한다.

| 엔진 | 릴리스와 코드 라이선스 | 확인한 원본 |
|---|---|---|
| Strata | [0.2.40](https://github.com/Niko1221/Strata/releases/tag/v0.2.40) · [MIT](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/LICENSE) | [지원 모델](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/README.md#models), [메모리 표](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/MODELS.md), [Qwen4 파일](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/terminal/strata_control/qwen4_family.py), [여러 GPU](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/MULTI_GPU.md) |
| Magnitude | [CLI 0.3.51](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev/cli%400.3.51) · [Apache-2.0](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/LICENSE) | [장치 요건](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/inference/docs/compatibility.md), [모델 및 보조 파일](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/inference/catalog/models.json), [저장소 리비전](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/inference/catalog/models.lock.json) |
| Basalt | [0.11.0](https://github.com/jesdga95/basalt/releases/tag/v0.11.0) · [MIT](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/LICENSE) | [장치 요건](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/README.md#requirements), [팩·입력·GPU 수](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/models/models.json), [GPU 모드와 예외](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/configuration/gpus.md) |

### Muse Glimmer 1.5

- [공식 평가 및 양자화 설명](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4/blob/main/README.md) · [평가 환경](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology) · [Meta GGUF와 라이선스](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa). 개발사가 보고한 평균 정확도 손실은 INT4 2.0%, NVFP4 1.3%다. 이 평균값을 개별 코딩 점수에서 일괄 차감하지 않는다.
- [한국어 문서 질의응답 독립 비교](https://bric.pe.kr/blog/muse-glimmer-1-5-30b-korean-document-rag-eval)는 299문항과 채점 모델 두 개를 사용했다. 3090과 Ollama의 결과다. [4090 참고 측정](https://blog.velstech.net/muse-glimmer-1-5-cloud-gpu-benchmark)은 llama.cpp와 Unsloth의 별도 조합이다.
- [Strata 파일 정의](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/terminal/strata_control/glimmer_family.py)와 [배치 계산](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/terminal/strata_control/glimmer_fit.py)을 같은 커밋에서 분리해 확인했다. `plan(24, 64, build="INT4-Q4_K", context=8192, parallel=1, sm_major=8, gpus=1)`에서 출발해 카드 수와 팩만 바꿔 [배치 표](local-inference.md#rtx-4090-두-장)를 검산했다. 실제 GPU에 모델을 올리거나 추론한 결과는 없다.

### Qwen3.8과 Qwen4

| 원본 모델 카드 | 구조 | 원본 사용 조건 | 확인한 배포 예시 |
|---|---|---|---|
| [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B/tree/37561816e66b5b9153b1b64c10968c18c1e6f4a0) | 27B 밀집 | Apache-2.0 | Magnitude UD-Q4_K_XL 본체 17.56GB |
| [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/tree/812d96e10a0dd82b69d749e68693698cf6c36daa) | 125B 중 6B 활성, n-gram 51B와 MTP 4B 별도 | Qwen Community 1.0 | Strata Q2_0 두 조각 66.42GB |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/c93e56b88723044caa5fb44d752795e41f7a0cc8) | 35B 중 3B 활성, PLE 사용 | Apache-2.0 | Strata Compact-v3 본체 15.26GB |

코드와 원본 가중치의 라이선스는 독립적이다. 양자화 팩·초안 모델·비전 가중치가 별도 저장소에서 오면 각 카드의 이용 및 재배포 조건을 함께 확인한다.

### 파일 합산과 판정 재현

- Hugging Face의 `/api/models/{owner}/{repo}/revision/{sha}?blobs=true`에서 해당 파일의 `siblings[].size`를 가져와 바이트로 합산한 후 10⁹으로 나눈다. 링크의 `tree/{sha}`가 산정에 쓴 버전이다. 파일 크기 표는 소수 둘째 자리까지 표시한다. 표시값끼리 더하면 반올림 차이가 생길 수 있다.
- Strata는 모델별 대표 팩 35개 조합을 골랐다. 본체, 필수 조회 표, 선택 보조 파일을 행마다 구분한다. Magnitude는 카탈로그의 18개 모델과 55개 양자화에 대해 잠긴 리비전의 모든 분할 조각과 공유 파일을 한 번씩 합산한다. 별도 초안과 비전 파일은 각각 더한다. Basalt는 14개 항목의 기성 파일 26개를 확인했고 직접 변환이 필요한 GLM은 크기를 미확인으로 표시한다.
- 비교표의 24종은 동일 모델의 양자화와 공급자를 한 행으로 묶은 수다. 날짜가 다른 DeepSeek는 한 행 안에서 구분한다. 모델명에 ‘Small’이 들어가도 규모는 실제 파라미터 수로 확인한다.
- [공개 속도](local-inference.md#공개-속도와-해석)는 엔진 개발자와 사용자 측정이다. 교차 검증 전 참고치이며 기존 코딩·서버 순위에는 반영하지 않았다.

## 하드웨어

- [NVIDIA RTX 3050 제품군](https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3050/) · 6GB 모델을 기준으로 산정
- [NVIDIA RTX 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/) · 32GB
- [NVIDIA CUDA GPU 세대와 Compute Capability](https://developer.nvidia.com/cuda-gpus)

- [NVIDIA H100 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/h100/)
  - H100 SXM 80GB
  - FP8, INT8 Tensor Core
  - NVLink 900GB/s
- [NVIDIA A100 Tensor Core GPU](https://www.nvidia.com/en-us/data-center/a100/)
  - 40GB/80GB SKU
  - BF16, FP16, INT8/INT4
  - A100 80GB SXM NVLink 600GB/s
- [NVIDIA RTX 4090](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4090/)
  - 24GB GDDR6X
  - Ada, compute capability 8.9
  - NVLink 미지원
- [NVIDIA 이전/현재 GeForce 비교](https://www.nvidia.com/en-gb/geforce/graphics-cards/compare/)
  - RTX 2080 Ti 11GB GDDR6
- [RTX 2080 Ti User Guide](https://www.nvidia.com/content/geforce-gtx/GEFORCE_RTX_2080_Ti_USER_GUIDE_v02.pdf)
  - NVLink bridge 구성

## Qwen3.6

- [Qwen/Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B)
  - 27B dense, native context 262,144
  - 35B-A3B와 같은 표에서 공개된 코딩·추론 벤치마크 비교
- [Qwen/Qwen3.6-27B-FP8](https://huggingface.co/Qwen/Qwen3.6-27B-FP8)
- [unsloth/Qwen3.6-27B-GGUF](https://huggingface.co/unsloth/Qwen3.6-27B-GGUF)
- [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)
  - 전체 35B, 약 3B activated, native context 262,144
- [Qwen/Qwen3.6-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen3.6-35B-A3B-FP8)
  - block size 128 fine-grained FP8, 원본과 거의 동일한 공식 성능 지표
- [unsloth/Qwen3.6-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF)

## Qwen3.5

- [Qwen/Qwen3.5-35B-A3B](https://huggingface.co/Qwen/Qwen3.5-35B-A3B)
- [Qwen/Qwen3.5-35B-A3B-GPTQ-Int4](https://huggingface.co/Qwen/Qwen3.5-35B-A3B-GPTQ-Int4)
- [Qwen/Qwen3.5-122B-A10B](https://huggingface.co/Qwen/Qwen3.5-122B-A10B)
- [Qwen/Qwen3.5-122B-A10B-FP8](https://huggingface.co/Qwen/Qwen3.5-122B-A10B-FP8)
- [Qwen/Qwen3.5-122B-A10B-GPTQ-Int4](https://huggingface.co/Qwen/Qwen3.5-122B-A10B-GPTQ-Int4)
- [Qwen/Qwen3.5-397B-A17B](https://huggingface.co/Qwen/Qwen3.5-397B-A17B)
- [Qwen/Qwen3.5-397B-A17B-FP8](https://huggingface.co/Qwen/Qwen3.5-397B-A17B-FP8)
- [Qwen/Qwen3.5-397B-A17B-GPTQ-Int4](https://huggingface.co/Qwen/Qwen3.5-397B-A17B-GPTQ-Int4)
- [Qwen3.5 397B vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen3.5-397B-A17B)

## Qwen3

- [Qwen/Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B)
- [unsloth/Qwen3-32B-GGUF](https://huggingface.co/unsloth/Qwen3-32B-GGUF)
- [Qwen/Qwen3-235B-A22B](https://huggingface.co/Qwen/Qwen3-235B-A22B)
- [Qwen/Qwen3-235B-A22B-FP8](https://huggingface.co/Qwen/Qwen3-235B-A22B-FP8)
- [Qwen/Qwen3-235B-A22B-GPTQ-Int4](https://huggingface.co/Qwen/Qwen3-235B-A22B-GPTQ-Int4)
- [unsloth/Qwen3-235B-A22B-GGUF](https://huggingface.co/unsloth/Qwen3-235B-A22B-GGUF)

## Kimi

- [moonshotai/Kimi-K3](https://huggingface.co/moonshotai/Kimi-K3) — 2026-07-27 오픈웨이트 공개
  - 2.8T total, 활성 104B (896 experts 중 16개), KDA·gated MLA, MoonViT-V2 vision
  - MXFP4 weights + MXFP8 activations QAT, 현재 safetensors 약 1560.9GB
  - 1M context, 라이선스 Kimi K3 License
- [SGLang Kimi K3 cookbook](https://docs.sglang.io/cookbook/autoregressive/Moonshotai/Kimi-K3)
  - H100/H200·B200/GB200·B300/GB300·MI350X/MI355X, unified/prefill/decode 3모드
  - speculative decoding은 DSPARK(`RadixArk/Kimi-K3-DSpark`), 장문 recipe는 PP 활성+DSPARK 비활성
- [Kimi K3 vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K3)
- [Kimi K3 공식 블로그](https://www.kimi.com/blog/kimi-k3)
  - 64개 이상 accelerator supernode 권장
- [moonshotai/Kimi-K2.6](https://huggingface.co/moonshotai/Kimi-K2.6)
  - 1T total, 32B activated, 256K context
  - 공식 Native INT4 compressed-tensors, 현재 safetensors 약 595.2GB
- [Kimi K2.6 공식 배포 가이드](https://huggingface.co/moonshotai/Kimi-K2.6/blob/main/docs/deploy_guidance.md)
  - vLLM 0.19.1, SGLang 0.5.10.post1 이상
  - 공식 예시는 8×H200 TP=8
- [moonshotai/Kimi-K2.7-Code](https://huggingface.co/moonshotai/Kimi-K2.7-Code)
- [Kimi K2.7 Code vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K2.7-Code)

## MiniMax

- [MiniMaxAI/MiniMax-M2.7](https://huggingface.co/MiniMaxAI/MiniMax-M2.7)
  - 약 230B total, 10B activated, block FP8
  - 현재 safetensors 약 230.1GB
  - SWE-Pro 56.22, Terminal Bench 2 57.0, NL2Repo 39.8
- [MiniMax M2.7 SGLang 배포 가이드](https://github.com/MiniMax-AI/MiniMax-M2.7/blob/main/docs/sglang_deploy_guide.md)
  - weights 약 220GB, KV cache 1M tokens당 약 240GB
  - 4-GPU TP=4 명령과 최대 개별 sequence 약 196K
- [MiniMax M2 vLLM recipe](https://github.com/vllm-project/recipes/blob/main/MiniMax/MiniMax-M2.md)
  - 4×A100/A800/H100/H200 TP=4 지원
- [demon-zombie/MiniMax-M2.7-AWQ-4bit](https://huggingface.co/demon-zombie/MiniMax-M2.7-AWQ-4bit)
  - community W4A16, 현재 safetensors 약 119.8GB
- [unsloth/MiniMax-M2.7-GGUF](https://huggingface.co/unsloth/MiniMax-M2.7-GGUF)
  - UD-Q4_K_S 약 131.0GB
- [MiniMax M2.7 LICENSE](https://github.com/MiniMax-AI/MiniMax-M2.7/blob/main/LICENSE)
  - 개인 자체 호스팅·비상업 연구 허용
  - 상업적 사용은 사전 서면 허가 필요

## DeepSeek

- [deepseek-ai/DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- [DeepSeek V4 Flash vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Flash)
- [deepseek-ai/DeepSeek-V4-Pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)
- [DeepSeek V4 Pro vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Pro)
- [SGLang DeepSeek V4 cookbook](https://docs.sglang.io/cookbook/autoregressive/DeepSeek/DeepSeek-V4)
  - H100에서 V4 Flash TP=8, V4 Pro 2-node TP=16 검증 구성
  - 원본 FP4 checkpoint는 Hopper에서 W4A16 TP-only 경로
- [deepseek-ai/DeepSeek-V3.2](https://huggingface.co/deepseek-ai/DeepSeek-V3.2)

## GLM

- [zai-org/GLM-5.2-FP8](https://huggingface.co/zai-org/GLM-5.2-FP8)
- [PhalaCloud/GLM-5.2-W4AFP8](https://huggingface.co/PhalaCloud/GLM-5.2-W4AFP8)
  - Hopper와 SGLang 0.5.13.post1 이상
  - 8×H100에서 약 400K context, 8×H200에서 1M context
  - 현재 safetensors 약 399.7GB
  - sampling 기본값(temperature 1.0·top_p 0.95)은 2026-07-07 추가, 체크포인트 최종 갱신 2026-07-21 — 구버전 로컬 캐시 주의
- [nvidia/GLM-5.2-NVFP4](https://huggingface.co/nvidia/GLM-5.2-NVFP4)
  - NVFP4는 Blackwell 최적화 경로이므로 H100 1순위에서 제외
- [SGLang GLM-5.2 공식 cookbook](https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.2)
  - 0.5.14부터 GLM-5.2 공식 지원, BF16·FP8·NVFP4와 MTP preset·multi-node 구성 (W4A8 미포함)
  - speculative decoding 활성 시 `--max-running-requests` 기본값 48 경고

## Poolside · NVIDIA (2026-07 신규)

- [poolside/Laguna-XS-2.1](https://huggingface.co/poolside/Laguna-XS-2.1)
  - 33B-A3B MoE, agentic coding 특화, BF16 약 66.9GB, OpenMDW-1.1
- [nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4)
  - 배포 최적화 NVFP4 약 80.3GB (2026-07-06), Blackwell 우선
- [nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16)
  - 약 63.2GB

## OpenAI gpt-oss

- [openai/gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b)
- [unsloth/gpt-oss-20b-GGUF](https://huggingface.co/unsloth/gpt-oss-20b-GGUF)
- [openai/gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b)

## Gemma

- [google/gemma-3-27b-it-qat-q4_0-gguf](https://huggingface.co/google/gemma-3-27b-it-qat-q4_0-gguf)

## 추론 엔진

- [vLLM Parallelism and Scaling](https://docs.vllm.ai/en/latest/serving/parallelism_scaling/)
  - 단일 GPU, TP, PP, multi-node 전략
  - NVLink가 없을 때 PP 검토
- [vLLM Quantization](https://docs.vllm.ai/en/stable/features/quantization/)
  - GPU 세대별 AWQ/GPTQ/FP8/GGUF 지원
- [SGLang GitHub](https://github.com/sgl-project/sglang)
  - RadixAttention, TP/PP/EP/DP, 구조화 출력, quantization
- [SGLang Server Arguments](https://docs.sglang.ai/advanced_features/server_arguments.html)
- [Ollama FAQ](https://docs.ollama.com/faq)
  - 한 GPU에 들어가면 단일 GPU 적재, 아니면 사용 가능한 GPU에 분산
- [Ollama GPU Support](https://docs.ollama.com/gpu)
  - RTX 2080 Ti, RTX 4090, A100, H100 지원
- [llama.cpp Multi-GPU](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)
  - layer/tensor split과 multi-GPU 주의점
- [llama.cpp HTTP Server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
  - OpenAI 호환 endpoint, API key, context/parallel, auto-fit와 metrics

## 개인 PC용 MoE 추론 엔진

[확인한 릴리스와 고정 소스](#로컬-추론-엔진) · [모델별 용량](local-model-files.md) · [실행과 API 연결](serving/local-moe.md)

2026-12-24에 확인했습니다. 속도는 각 프로젝트나 사용자가 보고한 값이며 이 저장소에서 재현하지 않았습니다.

- [Strata GitHub](https://github.com/Niko1221/Strata)
  - [설치와 요구 사항](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md)
  - [모델별 메모리](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
  - [작동 방식](https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md)
  - [터미널 실행과 도구 연결](https://github.com/Niko1221/Strata/blob/main/docs/TERMINAL_LAUNCH.md)
  - [사용자 벤치마크](https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md)
  - [Qwen4-35B-A3B 팩](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)
- [Basalt GitHub](https://github.com/jesdga95/basalt)
  - [지원 플랫폼](https://github.com/jesdga95/basalt/blob/main/docs/platforms.md)
  - [설치](https://github.com/jesdga95/basalt/blob/main/docs/install.md)
  - [설정](https://github.com/jesdga95/basalt/blob/main/docs/configuration/index.md)
- [Magnitude GitHub](https://github.com/magnitudedev/magnitude)
  - [지원 하드웨어](https://docs.magnitude.dev/hardware)
  - [모델](https://docs.magnitude.dev/models)
  - [CLI](https://docs.magnitude.dev/reference)
  - [Claude Code 연결](https://docs.magnitude.dev/integrations/claude-code)
  - [네트워크 접근](https://docs.magnitude.dev/api/network-access)

## 체크포인트 크기 측정

Hugging Face Hub API의 현재 `siblings[].size` 중 `.safetensors`와 `.gguf` 파일을 합산했습니다.

이 방식의 장점:

- 저장소 과거 commit의 LFS 용량을 제외
- 현재 사용자가 다운로드할 파일 크기에 가까움
- 이론적 bits-per-weight보다 scale과 고정밀도 tensor 오버헤드를 반영

예외:

- GGUF 저장소는 여러 quant 파일을 함께 제공하므로 특정 파일 하나의 크기를 사용
- gpt-oss 저장소는 여러 포맷이 있어 공식 runtime 적재 조건을 우선
- Kimi K3는 아직 실제 체크포인트 크기 대신 파라미터 × bits 이론 하한 사용

파일 크기는 실제 GPU resident memory와 정확히 같지 않습니다. engine loader가 임시 buffer나 변환된 tensor를 추가로 만들 수 있습니다.

## MiniMax M3 (2026-08-03 추가)

- [MiniMaxAI/MiniMax-M3 — Hugging Face](https://huggingface.co/MiniMaxAI/MiniMax-M3)
- [Artificial Analysis — MiniMax-M3 분석](https://artificialanalysis.ai/articles/minimax-m3)
- [morphllm — M3 스펙 정리 (428B MoE·1M context·멀티모달)](https://www.morphllm.com/minimax-m3)
- 자사 보고 벤치마크(SWE-bench Pro 59.0)는 교차 검증 전 참고치로 취급
