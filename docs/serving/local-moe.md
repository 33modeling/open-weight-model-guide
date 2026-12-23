# Strata · Basalt · Magnitude: 개인 PC용 MoE 추론 엔진

GPU 메모리보다 큰 오픈웨이트 모델을 GPU·RAM·SSD에 나눠 올려 개인 PC에서 실행하는 엔진 세 가지를 비교합니다.

> 기준일: 2026-12-24. 버전은 Strata 0.2.40, Basalt 0.11.0, Magnitude CLI 0.3.51입니다.
>
> 각 프로젝트의 공식 문서를 정리한 내용이며, 이 저장소에서 직접 실행하거나 속도를 재지 않았습니다. 셋 다 2026년에 공개되어 변경이 잦으므로 설치 전에 공식 문서를 다시 확인합니다.
>
> 관련 문서: [서빙 인덱스](README.md) · [엔진 선택](../engine-selection.md) · [llama.cpp](llama-cpp.md) · [출처](../sources.md#개인-pc용-moe-추론-엔진)

## 결론

| 상황 | 선택 | 이유 |
|---|---|---|
| 일반 PC에서 앱을 설치해 채팅·코딩 | Strata | 메모리 크기별 모델 팩, 데스크톱 앱과 터미널 제공 |
| PC에 맞는 모델을 추천받고 싶음 | Magnitude | 하드웨어를 측정해 모델과 양자화를 추천 |
| 이미 받아 둔 GGUF를 그대로 사용 | Magnitude | LM Studio·Ollama·llama.cpp·Hugging Face 캐시의 GGUF를 복사 없이 실행. 지원 계열만 가능 |
| 코딩 에이전트 여러 개를 동시에 연결 | Magnitude | KV 메모리 조절과 prefix cache 공유 |
| RTX 50 시리즈·DGX Spark를 API 서버로 사용 | Basalt | Blackwell 전용 kernel, JSON 설정 파일로 운영 |
| GPU 없는 PC, Intel Mac | Magnitude | CPU 실행 지원 |
| H100/A100에서 다중 사용자 API | [vLLM](vllm.md) · [SGLang](sglang.md) | 모델 전체를 GPU에 올리는 고동시성 서빙 |

## 로컬 실행이 맞는 경우

- 외부로 보낼 수 없는 문서나 개인 자료를 다룰 때
- 분류·요약·번역을 수천 건 처리해 API 비용이 부담될 때
- 인터넷이 없는 환경에서 사용할 때. 모델은 미리 내려받아야 합니다.
- 새로 공개된 오픈웨이트 모델을 직접 시험할 때

어려운 코딩이나 긴 추론에서는 상용 API 모델의 결과와 먼저 비교합니다.

## 작동 방식

MoE 모델은 토큰마다 전체 expert 중 일부만 사용합니다. 세 엔진은 이 성질을 이용해 가중치를 나눠 둡니다.

| 위치 | 두는 것 |
|---|---|
| GPU 메모리 | 모든 토큰에 필요한 층, KV cache, 자주 쓰는 expert |
| RAM | GPU에 들어가지 않는 expert |
| SSD | n-gram 표 같은 조회용 데이터. Strata와 Magnitude는 RAM이 부족하면 expert도 SSD에서 읽음 |

- GPU에 올라간 expert가 많을수록 빠르고, SSD에서 읽는 양이 많을수록 느립니다.
- 세 엔진 모두 speculative decoding을 사용합니다. 보조 모델이 다음 토큰을 추측하고 본 모델이 검증합니다.
- dense 모델은 토큰마다 모든 가중치를 쓰므로 이 방식의 이점이 작습니다. GPU 메모리에 들어가는 크기를 고릅니다.

## 비교

| 항목 | Strata | Basalt | Magnitude |
|---|---|---|---|
| 저장소 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | [jesdga95/basalt](https://github.com/jesdga95/basalt) | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) |
| 라이선스 | MIT | MIT | Apache-2.0 |
| NVIDIA | RTX 20~50, GTX 10·V100은 별도 안내 | RTX 50 시리즈, DGX Spark, RTX Spark | CUDA는 RTX 30·A100 이후 |
| AMD·Intel GPU | Radeon RX 6000~9000, Intel Arc | 미지원 | Vulkan 1.3 이상 |
| Mac | Apple Silicon | 미지원 | Apple Silicon은 Metal, Intel Mac은 CPU |
| CPU만 사용 | GPU 필요 | GPU 필요 | 지원 |
| OS | Windows, Linux, macOS | Windows, Linux | Windows, Linux, macOS |
| 모델 파일 | 지원 모델의 GGUF, `.strata` 팩 | 모델별 `.basalt` 팩 | 지원 계열의 GGUF |
| expert를 SSD에서 읽기 | 지원 | RAM에 보관 | 지원 |
| 사용 화면 | 데스크톱 앱, 터미널 | 웹 콘솔 | 데스크톱 앱, 브라우저, CLI |
| API | OpenAI·Anthropic 호환 | OpenAI·Anthropic 호환 | OpenAI·Anthropic 호환 |
| 기본 포트 | 8080 | 8080 | 10100 |

Basalt는 2026년 10월 Strata 코드에서 출발해 대부분을 다시 작성한 프로젝트입니다. Basalt는 compute capability 12.0·12.1만 주 GPU로 지원하므로 RTX 4090(8.9)과 H100(9.0)에서는 실행할 수 없습니다.

## 하드웨어별 시작점

Strata의 Qwen4-35B-A3B 팩은 다음 크기로 제공됩니다. 모든 팩은 6GiB GPU 또는 16GiB Mac부터 시작할 수 있고, GPU 메모리가 부족한 만큼 RAM을 사용합니다.

| 팩 | 크기 | 대상 GPU 메모리 |
|---|---:|---:|
| Compact | 11.49GB | 12GiB |
| Balanced | 22.64GB | 24GiB |
| Ultra | 28.08GB | 32GiB |

| PC | 먼저 시도할 구성 |
|---|---|
| RTX 3050 6GB, RAM 62GB | Strata + Qwen4-35B-A3B Compact. Basalt는 실행 불가 |
| RTX 3060 12GB, RAM 64GB | Strata + Qwen4-35B-A3B Compact 또는 Qwen3.8-Flash-Next Q2_0 |
| RTX 4090 24GB | Strata 또는 Magnitude + Qwen4-35B-A3B. Strata는 Balanced |
| RTX 50 시리즈 | Basalt와 Strata를 같은 프롬프트로 비교 |
| 모델 전체가 GPU 메모리에 들어감 | [llama.cpp](llama-cpp.md)·[vLLM](vllm.md)도 함께 비교 |

Qwen3.8-Flash-Next는 RAM에 expert 크기와 약 10GB의 여유가 필요합니다. Q2_0의 expert는 34GB, IQ3_S는 50GB입니다.

### 공개된 속도 측정

Strata 사용자가 보고한 Qwen4-35B-A3B 측정값입니다. 하드웨어와 설정이 모두 달라 GPU끼리 직접 비교할 수 없습니다.

| GPU·RAM | 구성 | 생성 속도 | 16K 프롬프트 처리 |
|---|---|---:|---:|
| [RTX 3090 24GB, 96GB](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-standard-rtx-3090-qwen4-ultra) | Ultra, Loop 끔 | 86~92 tok/s | 2,065 tok/s |
| 위와 같은 PC | Ultra, Loop 켬 | 40~43 tok/s | 1,070 tok/s |
| [RTX 5070 12GB, 126GB](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-community-rtx-5070-12gb-qwen4-ultra-loop) | 서드파티 Ultra, Loop 켬 | 21 tok/s | 728 tok/s |

RTX 5070 구성은 권장 팩인 Compact보다 큰 Ultra를 사용했습니다. 6GB GPU의 측정값은 확인하지 못했습니다. Magnitude의 속도는 [공식 벤치마크](https://magnitude.dev/benchmarks)에 있으나 다른 엔진과 같은 조건으로 재검증하지 않았습니다.

## Strata

### 설치

데스크톱 앱은 [최신 릴리스](https://github.com/Niko1221/Strata/releases/latest)에서 받습니다. Linux는 AppImage에 실행 권한을 준 뒤 엽니다. 첫 실행 때 GPU에 맞는 엔진을 내려받습니다.

터미널 버전:

```bash
curl -fsSL --connect-timeout 15 --max-time 120 \
  https://github.com/Niko1221/Strata/releases/latest/download/install.sh \
  -o install.sh
less install.sh
sh install.sh
```

CUDA 13 패키지에는 NVIDIA driver 580 이상이 필요합니다. CPU는 AVX2, FMA, F16C를 지원해야 합니다.

### 실행

```bash
# 화면 안내에 따라 모델과 context 선택
strata launch

# 내려받을 파일과 필요한 메모리만 확인
strata launch --family qwen4-35b-a3b --model Compact --plan

# 실행 후 터미널로 복귀
strata launch --family qwen4-35b-a3b --model Compact --yes --no-tui

strata launch --status
strata launch --stop
```

`--plan` 결과를 확인한 뒤 실행합니다. 모델 이름이 맞지 않으면 `strata launch` 화면에서 선택합니다.

### 코딩 도구 연결

`strata connect`는 지원 도구를 보여 줍니다. 도구 이름을 붙이면 설정을 출력하고, `--write`를 추가하면 기존 설정을 백업한 뒤 저장합니다.

```bash
strata connect
strata connect opencode
strata connect opencode --check
```

지원 목록에는 Claude Code, Codex CLI, OpenCode, oh-my-pi, pi, Hermes Agent, OpenClaw가 있습니다.

## Basalt

### 요구 사항

- compute capability 12.0인 RTX 50 시리즈 등 Blackwell GPU, 또는 12.1인 DGX Spark·RTX Spark
- NVIDIA driver R580 이상과 CUDA 13의 cuBLAS
- Linux 배포 파일은 glibc 2.38 이상. Ubuntu 22.04에서는 소스 빌드나 컨테이너 사용
- GPU에 들어가지 않는 expert를 담을 RAM

### 설치와 실행

[최신 릴리스](https://github.com/jesdga95/basalt/releases/latest)의 압축을 풀고 [uv](https://docs.astral.sh/uv/getting-started/installation/)를 설치합니다.

```bash
cd basalt-vX.Y.Z-linux-x64
uv sync
bin/basalt doctor

uv tool run --from huggingface-hub hf download \
  jesdga/Qwen4-35B-A3B-Basalt \
  Qwen4-35B-A3B-NVFP4.basalt \
  --local-dir models
```

`basalt_config.json`:

```json
{
  "version": 2,
  "models": [
    {
      "model": "models/Qwen4-35B-A3B-NVFP4.basalt",
      "alias": "qwen4",
      "gpu": 0,
      "kv": "int8",
      "max-context": 8192
    }
  ],
  "server": { "port": 8080 }
}
```

```bash
bin/basalt serve --config basalt_config.json
```

`http://127.0.0.1:8080/health`의 `loaded`가 `true`이면 요청을 보낼 수 있습니다. 코딩 에이전트에 연결할 때는 8K context가 부족할 수 있으므로 메모리를 확인하며 `max-context`를 늘립니다.

## Magnitude

### 설치

데스크톱 앱은 [공식 다운로드](https://magnitude.dev/download)에서 받습니다. Linux 패키지는 glibc 2.34 이상이 필요합니다.

서버용 CLI:

```bash
curl -fsSL https://magnitude.dev/install.sh -o magnitude-install.sh
less magnitude-install.sh
sh magnitude-install.sh
```

### 실행

첫 번째 터미널에서 서버를 실행합니다.

```bash
magnitude serve
```

두 번째 터미널에서 추천 모델을 확인하고 내려받습니다.

```bash
magnitude hardware
magnitude models recommend
magnitude models pull "MODEL_ID"
magnitude models load "MODEL_ID"
```

브라우저 화면은 `magnitude app open`으로 엽니다. 모델은 요청이 한 시간 없으면 메모리에서 내려가며, 다음 요청 때 다시 적재됩니다.

### Claude Code 연결

```bash
magnitude connections connect claude-code
claude --model anthropic-local/MODEL_ID
```

이 명령은 `~/.claude/settings.json`을 바꾸고 Claude Code 요청을 Magnitude로 보냅니다. 기존 설정을 먼저 백업합니다. 연결을 유지하는 동안에는 Magnitude가 실행 중이어야 합니다. 원래대로 돌리려면 다음 명령을 실행하고 Claude Code를 다시 시작합니다.

```bash
magnitude connections remove claude-code
```

## API 사용

| 엔진 | OpenAI 호환 주소 |
|---|---|
| Strata | `http://127.0.0.1:8080/v1` |
| Basalt | `http://127.0.0.1:8080/v1` |
| Magnitude | `http://127.0.0.1:10100/inference/v1` |

기존 OpenAI API 코드에서는 base URL과 모델 이름을 바꿉니다. 모델 이름은 `/models` 응답의 `id`를 사용합니다.

```bash
BASE_URL=http://127.0.0.1:8080/v1
curl -sS "${BASE_URL}/models"
curl -sS "${BASE_URL}/chat/completions" \
  -H 'Content-Type: application/json' \
  -d '{"model":"MODEL_ID","messages":[{"role":"user","content":"한 문장으로 인사해 줘."}],"max_tokens":128}'
```

Strata와 Basalt는 기본 포트가 같으므로 동시에 실행할 때 한쪽 포트를 바꿉니다.

## 보안

- 세 서버는 기본적으로 실행한 PC에서만 접속할 수 있습니다.
- 다른 기기에 공개할 때는 API key를 설정하고 신뢰하는 네트워크나 VPN을 사용합니다.
- Basalt의 key는 `--api-key-file`로 전달하면 프로세스 목록에 노출되지 않습니다.
- 로컬 모델을 쓰더라도 연결한 코딩 도구의 외부 통신은 별도로 확인합니다.
- 설치 스크립트는 내용을 확인한 뒤 실행합니다.

## 선택 전 확인

1. `nvidia-smi`로 GPU 이름, 메모리, driver를 확인합니다.
2. 모델 파일과 보조 파일을 저장할 SSD 공간을 확보합니다.
3. 같은 모델, 양자화, context, 프롬프트로 첫 토큰 시간과 생성 속도를 비교합니다.
4. 실제 업무 예시로 정답률, 한국어, tool calling을 확인합니다.
5. 모델 라이선스는 엔진 라이선스와 별도로 확인합니다.
