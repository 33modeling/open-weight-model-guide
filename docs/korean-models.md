# 국내 개발 오픈웨이트 모델

국내 기업이 공개한 모델의 크기, 한국어 성능, 실행 가능한 GPU, 상업 이용 조건을 정리합니다.

> 기준일: 2026-12-25
>
> 크기는 Hugging Face의 현재 `.safetensors` 파일 합계(decimal GB)입니다. 성능은 각 제작사 모델 카드의 값이며 이 저장소에서 재현하지 않았습니다.
>
> 관련 문서: [서버용 신규 모델](models-2026-h2.md) · [임베딩·OCR·음성 모델](companion-models.md) · [출처](sources.md#국내-개발-모델)

## GPU별 선택

| GPU 구성 | 시험할 모델 | 포맷·크기 | 확인할 점 |
|---|---|---|---|
| 1×RTX 4090 | [Kanana-2 3B](https://huggingface.co/kakaocorp/kanana-2-3b-instruct) | BF16 7.0GB | context 32K |
| 2×RTX 4090 | [EXAONE 4.5 33B AWQ](https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B-AWQ) | 22.8GB, TP=2 | 비상업 전용 |
| 1×H100 | [Kanana-2 30B-A3B](https://huggingface.co/kakaocorp/kanana-2-30b-a3b-instruct-2601) | BF16 61.3GB | context 32K, API 재판매는 별도 계약 |
| 1×H100 | [EXAONE 4.5 33B FP8](https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B-FP8) | 41.3GB | 비상업 전용 |
| 4×H200 이상 | [Solar Open 2](https://huggingface.co/upstage/Solar-Open2-250B) | BF16 500.6GB | 모델 카드 권장은 8×H200 |
| 2×B200 | [Motif 3 NVFP4](https://huggingface.co/Motif-Technologies/Motif-3-NVFP4) | 186.9GB | 제작사가 검증한 구성 |
| 4×B200 | [A.X K2 NVFP4](https://huggingface.co/skt/A.X-K2-NVFP4) | 398.3GB | SKT vLLM fork |
| 8×H200 | [K-EXAONE 2.0 FP8](https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B-FP8) | 752.1GB | vLLM 또는 SGLang fork |

8×H100 640GB에는 Solar Open 2의 가중치 500.6GB가 들어가지만 제작사의 실행 예시는 GPU당 141GB 이상을 가정합니다. H100에서는 context와 동시 요청 수를 줄여 시험해야 합니다. NVFP4 모델은 Blackwell용이므로 H100 구성의 추천에서 제외했습니다.

메모리에 들어간다는 것과 한국어 품질이 좋다는 것은 별개입니다. RTX 4090에서는 [Muse Glimmer 1.5와 Qwen3.8-27B 비교](local-inference.md#추천-근거)도 함께 확인합니다.

## 모델 목록

| 모델 | 공개일 | 전체 / 활성 | 파일 크기 | context | 라이선스 |
|---|---|---:|---:|---:|---|
| [K-EXAONE 2.0](https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B) (LG AI연구원) | 2026-07 | 750B / 37B | BF16 1498.7GB · FP8 752.1GB · NVFP4 526.3GB | 262K | Apache-2.0 |
| [A.X K2](https://huggingface.co/skt/A.X-K2) (SK텔레콤) | 2026-07 | 688B / 33B | FP8 694.4GB · NVFP4 398.3GB · GGUF IQ4_XS 370.4GB | 262K | Apache-2.0 |
| [Motif 3](https://huggingface.co/Motif-Technologies/Motif-3) (모티프테크놀로지스) | 2026-08 | 314B / 13B | BF16 629.7GB · NVFP4 186.9GB | 262K | MIT |
| [Solar Open 2](https://huggingface.co/upstage/Solar-Open2-250B) (업스테이지) | 2026-07 | 250B / 15B | BF16 500.6GB | 1M | Upstage Solar |
| [VAETKI](https://huggingface.co/NC-AI-consortium-VAETKI/VAETKI) (NC AI 컨소시엄) | 2025-12 | 112B / 10B | BF16 224.4GB | 131K | MIT |
| [EXAONE 4.5 33B](https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B) (LG AI연구원) | 2026-04 | 33B, 이미지 입력 | BF16 68.7GB · FP8 41.3GB · AWQ 22.8GB | 262K | EXAONE 1.2-NC |
| [HyperCLOVA X SEED Think 32B](https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Think-32B) (네이버) | 2025-12 | 33B, 이미지 입력 | 66.6GB | 128K | HyperCLOVA X SEED |
| [Kanana-2 30B-A3B](https://huggingface.co/kakaocorp/kanana-2-30b-a3b-instruct-2601) (카카오) | 2026-01 | 30B / 3B | BF16 61.3GB | 32K | Kanana |
| [Kanana-2 3B](https://huggingface.co/kakaocorp/kanana-2-3b-instruct) (카카오) | 2026-07 | 3.5B | BF16 7.0GB | 32K | Kanana Open |
| [Midm 2.0 Base](https://huggingface.co/K-intelligence/Midm-2.0-Base-Instruct) (KT) | 2025-07 | 11.5B | BF16 23.1GB | 32K | MIT |
| [Midm 2.0 Mini](https://huggingface.co/K-intelligence/Midm-2.0-Mini-Instruct) (KT) | 2025-07 | 2.3B | BF16 4.6GB | 32K | MIT |

## 한국어 성능

제작사마다 평가 설정이 다릅니다. 표 하나 안에서만 비교합니다.

### A.X K2 모델 카드

| 평가 | A.X K2 | Qwen3.5 397B | DeepSeek V4 Flash | GLM-5.1 | Kimi K2.6 |
|---|---:|---:|---:|---:|---:|
| KMMLU-Pro | 80.5 | 78.4 | 78.8 | 76.5 | 73.4 |
| KoBALT | 73.0 | 69.9 | 75.3 | 72.0 | 66.0 |
| CLIcK | 91.6 | 88.4 | 89.6 | 88.8 | 80.9 |

### Solar Open 2 모델 카드

| 평가 | Solar Open 2 | DeepSeek V4 Flash | MiMo-V2.5 |
|---|---:|---:|---:|
| KMMLU-Pro | 78.4 | 78.9 | 69.1 |
| CLIcK | 90.7 | 89.2 | 78.4 |
| HAE-RAE v1.1 | 73.8 | 73.1 | 61.7 |
| KBL (법률) | 75.5 | 72.8 | 69.8 |
| KorMedMCQA (의료) | 93.0 | 94.1 | 87.7 |

### EXAONE 모델 카드

| 평가 | K-EXAONE 2.0 | Qwen3.5 397B | GLM-5.1 | DeepSeek V4 Pro |
|---|---:|---:|---:|---:|
| KMMLU-Pro | 69.1 | 77.4 | 75.8 | 80.5 |
| Ko-LongBench | 89.6 | 91.3 | 83.6 | 91.4 |

| 평가 | EXAONE 4.5 33B | Qwen3.5 27B |
|---|---:|---:|
| KMMLU-Pro | 67.6 | 73.0 |
| KoBALT | 52.1 | 54.9 |

국내 모델이 모든 한국어 평가에서 앞서지는 않습니다. A.X K2와 Solar Open 2는 한국 지식 평가인 CLIcK에서 표의 비교 모델보다 높고, KoBALT와 의료 평가에서는 DeepSeek V4 Flash가 더 높습니다. 비교 대상도 2026년 8월 이전 모델이므로 최신 모델과는 실제 업무 문서로 다시 비교해야 합니다.

## 실행 명령

K-EXAONE 2.0, A.X K2, Motif 3, Solar Open 2는 제작사가 배포하는 vLLM fork나 전용 이미지를 사용합니다. 일반 vLLM에서 실행되는지는 확인하지 못했습니다.

### Kanana-2 30B-A3B: 1×H100

```bash
vllm serve kakaocorp/kanana-2-30b-a3b-instruct-2601 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

### EXAONE 4.5 33B: 2×GPU

모델 카드의 예시입니다. 256K context는 H200 한 장 또는 A100 40GB 네 장을 기준으로 하므로 메모리가 부족하면 `--max-model-len`을 줄입니다.

```bash
vllm serve LGAI-EXAONE/EXAONE-4.5-33B-FP8 \
  --tensor-parallel-size 2 \
  --max-model-len 262144 \
  --reasoning-parser qwen3 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes \
  --limit-mm-per-prompt '{"image": 64}'
```

### Solar Open 2: 8×H200

[전용 이미지](https://huggingface.co/upstage/Solar-Open2-250B#serving-with-vllm-recommended) `upstage/vllm-solar-open2`를 사용합니다.

```bash
vllm serve upstage/Solar-Open2-250B \
  --served-model-name solar-open2-250b \
  --tensor-parallel-size 8 \
  --enable-expert-parallel \
  --moe-backend triton \
  --default-chat-template-kwargs '{"think_render_option":"preserved"}' \
  --reasoning-parser solar_open2 \
  --tool-call-parser solar_open2 \
  --enable-auto-tool-choice \
  --logits-processors vllm.v1.sample.logits_processor.solar_open2:SolarOpen2TemplateLogitsProcessor
```

### Motif 3 NVFP4: 2×B200

이미지는 `ghcr.io/motiftechnologies/vllm:v0.26.0-motif3`입니다.

```bash
vllm serve Motif-Technologies/Motif-3-NVFP4 \
  --trust-remote-code \
  --quantization modelopt_nvfp4 \
  --speculative-config '{"model":"Motif-Technologies/Motif-3-NVFP4","num_speculative_tokens":1}' \
  --tensor-parallel-size 1 \
  --data-parallel-size 2 \
  --data-parallel-size-local 2 \
  --enable-expert-parallel \
  --enable-auto-tool-choice \
  --tool-call-parser motif \
  --reasoning-parser motif \
  --dtype bfloat16 \
  --gpu-memory-utilization 0.85 \
  --max-model-len 262144 \
  --block-size 128
```

[K-EXAONE 2.0](https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B-FP8)과 [A.X K2](https://huggingface.co/skt/A.X-K2-NVFP4)는 모델 카드의 fork 설치 절차를 따릅니다.

## 상업 이용 조건

| 모델 | 조건 |
|---|---|
| K-EXAONE 2.0, A.X K2 | Apache-2.0. 상업 이용 가능 |
| Motif 3, VAETKI, Midm 2.0 | MIT. 상업 이용 가능 |
| Solar Open 2 | 상업 이용 가능. 파생 모델은 이름을 `Solar`로 시작하고 `Built with Solar` 표시 |
| Kanana-2 30B-A3B | 자체 서비스에 이용 가능. API 재판매, 또는 모델 공개일 기준 월 사용자 1천만 명 초과 시 별도 계약. 배포할 때 `Powered by Kanana` 표시 |
| Kanana-2 3B | 자체 서비스에 이용 가능. API 재판매는 별도 계약. 배포할 때 `Powered by Kanana` 표시 |
| HyperCLOVA X SEED 32B | 월 사용자 1천만 명 초과 또는 네이버와 경쟁하는 서비스는 추가 조건 확인. 배포할 때 `Powered by HyperCLOVA X` 표시 |
| EXAONE 4.5 33B | 상업 이용 금지. 출력물의 상업 이용도 별도 계약 필요 |

요약이므로 실제 사용 전에는 각 저장소의 라이선스 원문을 확인합니다.
