# 임베딩·리랭커·OCR·음성 모델

문서 검색과 음성 서비스를 만들 때 LLM과 함께 띄우는 모델을 정리합니다. 대부분 파일이 10GB 이하라 LLM과 별도의 GPU 한 장에 여러 개를 배치할 수 있습니다.

> 기준일: 2026-12-25
>
> 크기는 Hugging Face의 현재 가중치 파일 합계(decimal GB)입니다. 성능은 별도 표기가 없으면 제작사 모델 카드의 값이며 이 저장소에서 재현하지 않았습니다.
>
> 관련 문서: [국내 개발 모델](korean-models.md) · [서빙 스크립트](serving/README.md) · [출처](sources.md#임베딩ocr음성-모델)

## 용도별 시작점

| 용도 | 먼저 시험할 모델 | 크기 | 이유 |
|---|---|---:|---|
| 한국어 문서 검색 | [Kanana-2 3B Embedding](https://huggingface.co/kakaocorp/kanana-2-3b-embedding) | 6.4GB | 아래 한국어 검색 표에서 가장 높음 |
| 검색, Apache-2.0 | [Qwen3-Embedding-4B](https://huggingface.co/Qwen/Qwen3-Embedding-4B) | 8.0GB | 100개 이상 언어, vLLM 지원 |
| 이미지·영상·음성까지 검색 | [EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2) | 1.5GB | 네 종류의 입력을 같은 벡터로 변환 |
| 검색 결과 재정렬 | [Qwen3-Reranker-4B](https://huggingface.co/Qwen/Qwen3-Reranker-4B) | 8.0GB | Apache-2.0 |
| 한국어 문서 OCR | [GLM-OCR](https://huggingface.co/zai-org/GLM-OCR) | 2.7GB | 지원 언어에 한국어 포함 |
| 한국어 음성 인식 | [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | 4.3GB | 한국어 포함 14개 언어 |
| 한국어 음성 합성 | [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) | 4.6GB | 한국어 포함 30개 언어, VRAM 약 8GB |

## 임베딩

| 모델 | 크기 | 최대 입력 | 입력 | 라이선스 |
|---|---:|---:|---|---|
| [Kanana-2 1.3B Embedding](https://huggingface.co/kakaocorp/kanana-2-1.3b-embedding) | 2.6GB | 4K | 텍스트 | Kanana Open |
| [Kanana-2 3B Embedding](https://huggingface.co/kakaocorp/kanana-2-3b-embedding) | 6.4GB | 4K | 텍스트 | Kanana Open |
| [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | 1.2GB | 32K | 텍스트 | Apache-2.0 |
| [Qwen3-Embedding-4B](https://huggingface.co/Qwen/Qwen3-Embedding-4B) | 8.0GB | 40K | 텍스트 | Apache-2.0 |
| [Qwen3-Embedding-8B](https://huggingface.co/Qwen/Qwen3-Embedding-8B) | 15.1GB | 40K | 텍스트 | Apache-2.0 |
| [Qwen3-VL-Embedding-2B](https://huggingface.co/Qwen/Qwen3-VL-Embedding-2B) | 4.3GB | 262K | 텍스트·이미지·영상 | Apache-2.0 |
| [EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2) | 1.5GB | 8K | 텍스트·이미지·영상·음성 | Apache-2.0 |
| [Mistral Multimodal Embed 1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | 2.5GB | 고정 제한 없음 | 텍스트·이미지·영상 | Apache-2.0 |
| [BGE-M3](https://huggingface.co/BAAI/bge-m3) | 2.3GB | 8K | 텍스트 | MIT |

`jina-embeddings-v5.1-omni-small`과 `jina-reranker-v3.5`는 CC BY-NC 4.0이라 상업 서비스 후보에서 제외했습니다.

### 한국어 검색 성능

Kakao 모델 카드의 비교입니다. Ko-Retrieval은 MIRACL, Ko-StrategyQA, AutoRAG, LawIRKo 등 한국어 검색 평가 6개의 평균입니다.

| 모델 | Ko-Retrieval, 전체 차원 | 256차원 |
|---|---:|---:|
| Kanana-2 3B | 0.8211 | 0.7873 |
| Llama Nemotron Embed 1B v2 | 0.7985 | 0.7506 |
| Kanana-2 1.3B | 0.7958 | 0.7706 |
| Qwen3-Embedding-4B | 0.7837 | 0.7266 |
| EmbeddingGemma 300M | 0.7295 | 0.6992 |
| Qwen3-Embedding-0.6B | 0.7279 | 0.6825 |

EmbeddingGemma 2, BGE-M3, Qwen3-Embedding-8B는 이 표에 없습니다. 차원을 줄이면 저장 공간이 줄지만 검색 성능도 떨어집니다.

### 벡터 저장 공간

float32 벡터는 `문서 조각 수 × 차원 × 4 bytes`입니다. 색인 구조와 원문은 제외한 값입니다.

| 문서 조각 | 1024차원 | 256차원 |
|---:|---:|---:|
| 100만 개 | 4.1GB | 1.0GB |
| 1천만 개 | 41.0GB | 10.2GB |

임베딩 모델이나 차원을 바꾸면 모든 문서의 벡터를 다시 만들어야 합니다.

## 리랭커

임베딩으로 후보를 찾은 뒤 질문과 문서를 한 쌍씩 다시 평가합니다. 후보 수만큼 계산하므로 상위 20~100개에만 적용하는 방식으로 시작합니다.

| 모델 | 크기 | 입력 | 라이선스 |
|---|---:|---|---|
| [Qwen3-Reranker-0.6B](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) | 1.2GB | 텍스트 | Apache-2.0 |
| [Qwen3-Reranker-4B](https://huggingface.co/Qwen/Qwen3-Reranker-4B) | 8.0GB | 텍스트 | Apache-2.0 |
| [Qwen3-VL-Reranker-2B](https://huggingface.co/Qwen/Qwen3-VL-Reranker-2B) | 4.3GB | 텍스트·이미지 | Apache-2.0 |
| [Nemotron 3.5 Rerank 1B](https://huggingface.co/nvidia/Nemotron-3.5-Rerank-1B-BF16) | 3.1GB | 텍스트·이미지, 한국어 포함 | OpenMDW 1.1 |
| [BGE Reranker v2 M3](https://huggingface.co/BAAI/bge-reranker-v2-m3) | 2.3GB | 텍스트 | Apache-2.0 |

## 문서 OCR

| 모델 | 크기 | 특징 | 라이선스 |
|---|---:|---|---|
| [GLM-OCR](https://huggingface.co/zai-org/GLM-OCR) | 2.7GB | 한국어 포함. OmniDocBench v1.5 94.62 | MIT |
| [PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) | 1.9GB | 표·수식·차트. OmniDocBench v1.6 96.33 | Apache-2.0 |
| [Unlimited-OCR-2](https://huggingface.co/baidu/Unlimited-OCR-2) | 6.7GB | 여러 쪽 문서를 한 번에 처리 | MIT |
| [DeepSeek-OCR-2](https://huggingface.co/deepseek-ai/DeepSeek-OCR-2) | 6.8GB | 문서를 Markdown으로 변환 | Apache-2.0 |
| [MiniCPM-OCR 1.0](https://huggingface.co/openbmb/MiniCPM-OCR-1.0) | 2.6GB | 쪽 이미지와 잘라 낸 영역 처리 | Apache-2.0 |

OmniDocBench의 버전이 다르므로 두 점수를 비교하지 않습니다. 이 평가는 한국어 문서 성능을 따로 보여 주지 않으므로 실제 문서의 표, 세로쓰기, 도장 영역을 직접 확인합니다.

## 음성 인식

| 모델 | 크기 | 한국어 | 라이선스 |
|---|---:|---|---|
| [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | 4.3GB | 지원 | Apache-2.0 |
| [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | 0.9GB | 지원 | Apache-2.0 |
| [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | 1.6GB | 지원 | MIT |
| [MOSS-Transcribe-Diarize](https://huggingface.co/OpenMOSS-Team/MOSS-Transcribe-Diarize) | 1.8GB | 지원, 화자 구분 포함 | Apache-2.0 |
| [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | 2.5GB | 미지원, 유럽 언어용 | CC BY 4.0 |

Cohere 모델 카드의 14개 언어 FLEURS 평균 오류율은 Transcribe 2가 2.99%, Nano가 4.51%입니다. 한국어만의 값은 따로 확인하지 못했습니다. 화자 구분이 필요하면 MOSS-Transcribe-Diarize나 [pyannote](https://huggingface.co/pyannote/speaker-diarization-community-1)를 함께 시험합니다.

## 음성 합성

| 모델 | 크기 | 한국어 | 라이선스 |
|---|---:|---|---|
| [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) | 4.6GB | 지원 | Apache-2.0 |
| [Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M) | 0.3GB | 공식 음성 목록에 없음 | Apache-2.0 |

다른 사람의 목소리를 복제하는 기능은 당사자의 동의를 받은 음성에만 사용합니다.

## 실행 명령

여러 모델을 한 GPU에 올릴 때는 서버마다 포트를 나누고 `--gpu-memory-utilization`의 합을 1보다 작게 잡습니다. 아래의 비율은 24GB GPU를 가정한 시작값입니다.

### 임베딩과 리랭커

```bash
vllm serve Qwen/Qwen3-Embedding-4B \
  --runner pooling \
  --gpu-memory-utilization 0.45 \
  --port 8001
```

```bash
curl http://localhost:8001/v1/embeddings \
  -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen3-Embedding-4B","input":["환불 기간은 며칠인가요?"]}'
```

BGE 리랭커는 vLLM의 `/v1/rerank`로 호출합니다.

```bash
vllm serve BAAI/bge-reranker-v2-m3 \
  --runner pooling \
  --gpu-memory-utilization 0.2 \
  --port 8002
```

```bash
curl http://localhost:8002/v1/rerank \
  -H 'Content-Type: application/json' \
  -d '{"model":"BAAI/bge-reranker-v2-m3","query":"환불 기간","documents":["구매 후 7일 안에 환불할 수 있습니다.","배송은 3일 걸립니다."]}'
```

Qwen3-Reranker와 Nemotron Rerank는 전용 입력 형식이 필요하므로 모델 카드의 예시를 따릅니다. Kanana-2 Embedding의 vLLM 설정도 모델 카드에 있습니다.

### OCR

```bash
vllm serve zai-org/GLM-OCR \
  --tensor-parallel-size 1 \
  --speculative-config.method mtp \
  --speculative-config.num_speculative_tokens 1
```

[GLM-OCR recipe](https://recipes.vllm.ai/zai-org/GLM-OCR) · [PaddleOCR-VL-1.6 recipe](https://recipes.vllm.ai/PaddlePaddle/PaddleOCR-VL-1.6)

### 음성 인식 서버

Cohere Transcribe 2는 [vLLM용 저장소](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-vllm)의 이미지와 설정을 사용합니다. 서버를 띄운 뒤 다음과 같이 호출합니다.

```bash
curl http://localhost:8000/v1/audio/transcriptions \
  -F model=cohere \
  -F language=ko \
  -F file=@meeting.wav
```

## 품질 확인

1. 실제 질문 50개 이상과 정답 문서를 준비합니다.
2. 임베딩만 사용했을 때 정답 문서가 상위 5개와 20개에 들어온 비율을 잽니다.
3. 상위 20개에 리랭커를 적용해 정답률과 추가 지연을 비교합니다.
4. OCR은 표와 숫자의 오류를, 음성 인식은 고유명사와 숫자의 오류를 따로 셉니다.
