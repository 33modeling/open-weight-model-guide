# Strata · Basalt · Magnitude: 개인 PC용 MoE 추론 엔진

GPU 메모리보다 큰 오픈웨이트 모델을 GPU·RAM·SSD에 나눠 올려 개인 PC에서 실행하는 엔진 세 가지를 비교합니다.

> 기준일: 2026-12-24. 버전은 Strata 0.2.40, Basalt 0.11.0, Magnitude CLI 0.3.51입니다.
>
> 각 프로젝트의 공식 문서를 정리한 내용이며, 이 저장소에서 직접 실행하거나 속도를 재지 않았습니다. 셋 다 2026년에 공개되어 변경이 잦으므로 설치 전에 공식 문서를 다시 확인합니다.
>
> 관련 문서: [서빙 인덱스](README.md) · [엔진 선택](../engine-selection.md) · [llama.cpp](llama-cpp.md) · [출처](../sources.md#개인-pc용-moe-추론-엔진)

[장비별 모델 24종 비교](../local-inference.md) · [양자화별 디스크 용량](../local-model-files.md) · [속도 비교 절차](#같은-조건으로-비교하기)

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

Basalt는 2026년 10월 Strata 코드에서 출발해 대부분을 다시 작성한 프로젝트입니다. Basalt는 compute capability 12.0·12.1만 주 GPU로 지원하므로 RTX 4090(8.9)과 H100(9.0)만 있는 PC에서는 실행할 수 없습니다. Blackwell과 4090을 함께 쓴다면 [보조 카드 조건](#basalt)을 확인합니다.

## 장비 확인

Linux에서 아래 명령을 모델을 저장할 디렉터리에서 실행합니다. NVIDIA GPU가 없으면 처음 두 줄을 건너뜁니다.

```bash
nvidia-smi --query-gpu=index,name,driver_version,memory.total,memory.free --format=csv
nvidia-smi topo -m
free -h
df -h .
```

디스크 여유를 확인합니다. 모델이 들어갈 장치 번호와 유휴 VRAM, 시스템의 `available` RAM을 기록합니다. Linux에서 한 장만 쓰면 토폴로지 검사는 생략할 수 있습니다.

| 장비 | Strata | Magnitude | Basalt |
|---|---|---|---|
| RTX 2080 Ti | RTX 20 계열 지원, 모델별 제약 확인 | Vulkan 1.3 요구 기능 확인 | 주 카드 불가 |
| RTX 3050, 3090, 4090 | NVIDIA 경로 | CUDA SM 8.0 이상 | 주 카드 불가 |
| RTX 50 계열 SM 12.0 | NVIDIA 경로 | CUDA | 지원 |
| A100, H100 | 모델별 빌드 확인 | CUDA 하한 충족 | 주 카드 불가 |
| 그 밖의 데이터센터 GPU | 모델·빌드 확인 | 드라이버·백엔드 확인 | Blackwell 제품명만으로 SM 12.0 지원을 가정하지 않습니다 |
| 지원되는 AMD, Intel Arc | HIP, SYCL 등 모델별 확인 | Vulkan 1.3과 필수 기능 확인 | 미지원 |
| Apple Silicon | Mac 앱, 통합 메모리 | macOS 15 이상 Metal | 미지원 |
| DGX Spark, RTX Spark | 해당 플랫폼 릴리스 확인 | ARM64 OS와 CUDA 조건 확인 | SM 12.1 전용 지침 적용 |

## 하드웨어별 시작점

Strata의 Qwen4-35B-A3B 팩은 개발자 안내상 6GiB GPU 또는 16GiB Mac부터 시작할 수 있습니다. 필요한 시스템 RAM은 팩과 컨텍스트에 따라 달라집니다. [현재 배포 파일](../local-model-files.md#strata)에서 본체와 PLE Q4·Loop·MTP·비전을 포함한 예시를 함께 확인했습니다.

| 팩 | 본체 | 보조 파일 포함 | 검토할 장비 |
|---|---:|---:|---|
| Compact-v3 | 15.26GB | 28.20GB | 12~24GiB, 부족분은 RAM에 배치 |
| Balanced-v3 | 24.87GB | 37.81GB | 24GiB에서 RAM 사용량 확인 |
| Ultra | 28.08GB | 41.01GB | 32GiB에서 PLE와 KV 공간 확인 |

[품질 비교와 선정 이유](../local-inference.md#추천-근거)를 기준으로 코딩과 에이전트 작업은 다음과 같이 시작합니다. 위 Qwen4 표는 각 팩의 적재 조건입니다.

| PC | 품질 우선 구성 |
|---|---|
| RTX 3050 6GB, RTX 3060 12GB | 공식 Muse INT4 본체도 전부 담기 어려움. 지연과 작업 성공률을 검증하기 전에는 추천 보류 |
| RTX 4090 24GB | Muse Glimmer 1.5 공식 INT4-Q4_K. Strata와 Magnitude의 자동 선택 결과를 확인 |
| RTX 4090 두 장 | 두 작업이면 카드별 Muse INT4 한 개. 같은 작업의 품질 비교에는 Strata Q6·Q8 분할 시험 |
| RTX 5090 32GB | Basalt의 Muse Glimmer 1.5 NVFP4 |
| 모델 전체가 GPU 메모리에 들어감 | [llama.cpp](llama-cpp.md)·[vLLM](vllm.md)도 동일한 과제로 비교 |

Qwen3.8-Flash-Next는 RAM에 expert 크기와 약 10GB의 여유가 필요합니다. Q2_0의 expert는 34GB, IQ3_S는 50GB입니다.

### 공개된 속도 측정

[RTX 4090 한 장·두 장의 측정 조건과 결과](../local-inference.md#공개-속도와-해석)는 별도 표에 정리했습니다. 아래는 Strata 사용자가 보고한 Qwen4-35B-A3B 측정값입니다. 하드웨어와 설정이 모두 달라 GPU끼리 직접 비교할 수 없습니다.

| GPU·RAM | 구성 | 생성 속도 | 16K 프롬프트 처리 |
|---|---|---:|---:|
| [RTX 3090 24GB, 96GB](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-standard-rtx-3090-qwen4-ultra) | Ultra, Loop 끔 | 86~92 tok/s | 2,065 tok/s |
| 위와 같은 PC | Ultra, Loop 켬 | 40~43 tok/s | 1,070 tok/s |
| [RTX 5070 12GB, 126GB](https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-12-06-community-rtx-5070-12gb-qwen4-ultra-loop) | 서드파티 Ultra, Loop 켬 | 21 tok/s | 728 tok/s |

RTX 5070 구성은 Compact보다 큰 Ultra를 사용했습니다. 6GB GPU의 측정값은 확인하지 못했습니다. Magnitude의 속도는 [공식 벤치마크](https://magnitude.dev/benchmarks)에 있으나 다른 엔진과 같은 조건으로 재검증하지 않았습니다.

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
strata launch --family glimmer --model INT4-Q4_K --plan

# 실행 후 터미널로 복귀
strata launch --family glimmer --model INT4-Q4_K --yes --no-tui

strata launch --status
strata launch --stop
```

`--plan` 결과를 확인한 뒤 실행합니다. 모델 이름이 맞지 않으면 `strata launch` 화면에서 선택합니다.

### 장치별 기동 계획

[설치](https://github.com/Niko1221/Strata/releases/tag/v0.2.40) · [실행 옵션](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/TERMINAL_LAUNCH.md) · [여러 GPU](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/MULTI_GPU.md) · [팩별 RAM](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/MODELS.md)

[Muse의 모델 정의](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/terminal/strata_control/glimmer_family.py)에서 공식 4비트 팩 이름은 `INT4-Q4_K`입니다. `--plan`으로 팩, 카드, 컨텍스트, 추가 파일을 확인합니다. 4090 한 장이면 첫 줄만 실행합니다.

```bash
strata launch --plan --family glimmer --model INT4-Q4_K --gpu 0 --context 8192 --parallel 1
strata launch --plan --family glimmer --model UD-Q6_K_XL --gpu 0,1 --context 8192 --parallel 1
strata launch --plan --family glimmer --model Q8_0 --gpu 0,1 --context 8192 --parallel 1
```

두 장에 한 모델을 분할하는 예시입니다. 두 작업을 독립 처리하려면 각 서버가 보는 GPU를 한 장씩 제한하고 포트와 실행 설정을 분리합니다. 서버가 같은 설정을 공유한다면 [서버별 독립 인스턴스](llama-cpp.md#2x-rtx-4090-two-replicas) 방식의 GPU·포트 분리 원칙을 참고합니다.

- 다른 모델을 대조할 때 `qwen`은 이 CLI에서 Qwen3.8-Flash-Next를 선택합니다. 27B와 구별합니다. Qwen4의 `Compact`가 실제로 가리키는 파일명과 PLE 정밀도도 확인합니다.
- 계획이 적합하면 해당 한 줄에서 `--plan`을 빼고 대화식으로 확인합니다. 자동 다운로드 전에 경로·용량·모델 라이선스를 확인합니다. 기동 후 로그에서 배정된 주소와 카드별 층, RAM 및 SSD 사용을 읽습니다.
- 두 장이면 `strata launch --gpu 0,1`에서 Main과 Helper를 선택할 수 있습니다. `--gpu-roles 1=main,0=helper`로 역할을 지정할 수 있습니다. 소스 트리의 `setup.sh --gpus`와 CLI의 `launch --gpu`는 철자가 다릅니다. 모델별로 분할 허용 범위가 다르므로 계획이 거절되면 한 장과 RAM 조합을 다시 계산합니다.
- 큰 팩이 SSD에서 전문가를 계속 읽으면 작은 팩으로 바꿔 봅니다. 이미지 입력이 필요 없으면 `--vision off`로 비교합니다. 동시 요청을 늘리기 전에 한 요청이 차지하는 최대 KV 공간을 잽니다.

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

**4090만 있는 PC에서는 Basalt 설치를 건너뜁니다.** Linux x64에서는 CPU의 AVX2 지원도 확인합니다.

- compute capability 12.0인 RTX 50 시리즈 등 Blackwell GPU, 또는 12.1인 DGX Spark·RTX Spark
- NVIDIA driver R580 이상과 CUDA 13의 cuBLAS
- Linux 배포 파일은 glibc 2.38 이상. Ubuntu 22.04에서는 소스 빌드나 컨테이너 사용
- GPU에 들어가지 않는 expert를 담을 RAM

### 설치와 실행

RTX 5090의 [Muse 1.5 사용법](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/models/museglimmer.md)과 [팩 목록](../local-model-files.md#basalt)에서 `Muse-Glimmer-1.5-30B-NVFP4.basalt`를 확인합니다. 아래 Qwen4 구성은 공식 빠른 시작 예시입니다. Muse에는 모델별 KV·컨텍스트 설정을 적용합니다.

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

### 여러 카드의 역할과 상한

[설치](https://github.com/jesdga95/basalt/releases/tag/v0.11.0) · [시스템 요구 조건](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/README.md#requirements) · [모델별 모드](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/models/index.md) · [GPU 설정](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/configuration/gpus.md)

Spark SM 12.1은 [Arm64 지침](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/arm64.md)을 따릅니다.

| 모델 | peer 상한 | split 상한 | 주의점 |
|---|---:|---:|---|
| Qwen3.8-Flash-Next | 4 | 8 | peer는 전문가와 입력 처리 분담 |
| Qwen3.8-27B | 2 | 8 | peer로 입력 처리 분담, 생성은 주 GPU |
| Qwen4-35B-A3B | 4 | 8 | EXL3/STQ는 단일 카드 전용 |
| DeepSeek V4.1 Flash | 5 | 2 | 전문가 블록 배치 |
| Hy4-Flash | 4 | 2 | 전문가 블록 배치 |
| ERNIE 5.5 Flash | 6 | 2 | 텍스트 전용 |
| Inkling 2 Mini | 2 | 2 | 주 GPU에 못 올린 전문가 분담 |
| GLM-5.3 Flash | 2 | 불가 | GGUF 변환 필요 |
| Mistral 5 Nano | 6 | 불가 | 전문가 블록 배치 |
| Muse Glimmer 1.5 | 불가 | 8 | 층 분할 |
| Gemma 4, Qwen3.6-35B-A3B | 불가 | 불가 | 단일 GPU |

여러 카드를 지정하면 첫 카드가 주 GPU이며 `gpu-mode`를 명시합니다. `peer`는 보조 카드에 작업 일부를 맡기고 `split`은 층과 해당 KV를 나눕니다. 서버의 `pool`은 카드별 독립 엔진으로 요청을 나눕니다.

- [텐서 분할](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/configuration/gpus.md#tensor-mode)은 **SM 12.0 두 장**에서 Qwen4-35B-A3B와 Mistral 5 Nano에 한해 검토합니다. Qwen4는 공식 NVFP4 팩과 `basalt serve` 또는 `basalt-bench` 조합을 씁니다. Nano는 슬롯 하나만 쓰고 비전과 KV 풀을 끕니다.
- [혼합 세대](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/configuration/gpus.md#an-older-peer-card)는 SM 12.0 주 카드가 있는 `peer`에서만 검토합니다. RTX 4090을 보조로 쓰려면 `-DPEER_ADA=ON` 빌드가 필요합니다. Flash-Next, GLM-5.3 Flash, DeepSeek, Hy4-Flash에 해당하며 Qwen3.8-27B와 Inkling은 거절합니다. Ampere 보조 카드는 `-DPEER_AMPERE=ON` 빌드와 해당 모델의 SM 8.6 또는 8.0 지원을 모두 확인합니다.
- [개발자용 아키텍처 문서](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/architecture/multi-gpu.md)에는 `tensor`가 예약 상태로 남아 있고 모델 색인에도 일부 `split` 지원이 누락돼 있습니다. 위 표는 같은 커밋의 GPU 설정 문서와 [DeepSeek](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/models/deepseek41.md), [Hy4](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/models/hy4-flash.md), [ERNIE](https://github.com/jesdga95/basalt/blob/f3718cabeb3e9687ef8a1c4759c1b8da9dcf0261/docs/models/ernie55.md) 등 개별 모델 가이드를 우선했습니다. 실제 바이너리가 거절한 조합은 사용 가능으로 집계하지 않습니다.

## Magnitude

### 설치

데스크톱 앱은 [공식 다운로드](https://magnitude.dev/download)에서 받습니다. Linux 패키지 설치 조건과 별도로 [CPU 백엔드의 glibc 2.35 요건](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/inference/docs/compatibility.md)도 확인합니다.

서버용 CLI:

```bash
curl -fsSL https://magnitude.dev/install.sh -o magnitude-install.sh
less magnitude-install.sh
sh magnitude-install.sh
```

### 실행

[설치와 릴리스](https://github.com/magnitudedev/magnitude/releases) · [CLI](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/docs/reference.mdx) · [장치와 배치](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/docs/hardware.mdx) · [호환 하한](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/inference/docs/compatibility.md)

일반 Linux x64의 NVIDIA 경로는 Ampere 이상, R525 이상 드라이버가 기준입니다. CUDA 툴킷을 따로 설치할 필요는 없습니다. 데스크톱 앱이 이미 실행 중이면 같은 서비스를 다시 띄우지 않습니다. CLI만 설치했으면 첫 터미널에서 `magnitude serve`를 실행하고 두 번째 터미널에서 확인합니다.

```bash
magnitude status
magnitude hardware
magnitude devices list
magnitude memory show
magnitude models recommend --limit 25
magnitude models search "Muse Glimmer 1.5"
magnitude models show muse-glimmer-1.5-30b
magnitude models show meta-models/Muse-Glimmer-1.5-30B-GGUF:INT4-Q4_K
```

1. `models show`가 보고한 배치와 사용 가능 컨텍스트를 읽습니다. 한 장에서 검사할 때는 `magnitude devices set 0`, 두 장을 허용할 때는 `magnitude devices set 0 1`로 선택한 뒤 같은 `show`를 비교합니다. 번호는 `devices list`를 따릅니다. 두 장을 허용해도 엔진이 유리하다고 판단하면 한 장만 쓸 수 있습니다.
2. 4090 한 장에서 위 Q4가 적합할 때만 아래 파일을 받습니다. 선택한 파일이 `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`인지 확인합니다. `--force`로 부적합 경고를 넘기지 않습니다.

   ```bash
   magnitude models pull meta-models/Muse-Glimmer-1.5-30B-GGUF:INT4-Q4_K
   magnitude models list --all
   ```

3. 백그라운드 다운로드가 끝나면 `magnitude models load <model-id>`의 자리표시자를 목록에 나온 실제 ID로 바꿉니다. `magnitude status`로 로드 상태를 확인합니다. 비교 후 `magnitude models stop <model-id>`를 사용합니다. 원래 자동 선택이었다면 `magnitude devices set auto`로 복원합니다.
4. 권장 목록에서 빠졌을 때는 `models list --all`, `models show`와 [지원 모델](https://github.com/magnitudedev/magnitude/blob/d7b833ee47d3323d20ac434b88d494a4696bc62e/docs/models.mdx)을 확인합니다. 전체 컨텍스트가 안 들어가면 가능한 2의 거듭제곱으로 줄이며 하한은 32K입니다. 8K 입력을 시험하더라도 실제 확보한 컨텍스트 길이를 같이 기록합니다.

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

## 그 밖의 로컬 도구

2026-12-24에 각 저장소를 확인했습니다. 속도는 제작자나 사용자가 보고한 값이며 직접 측정하지 않았습니다.

| 도구 | 용도 | 확인할 점 |
|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | GGUF 범용 실행. `--fit`으로 자동 배치하고 `--n-cpu-moe N`으로 앞쪽 N개 층의 expert를 RAM에 둠 | 전용 엔진과 같은 조건으로 속도 비교 |
| [HyperQwen](https://github.com/syv-ai/HyperQwen) | 24GB NVIDIA GPU에서 Qwen4-35B-A3B를 vLLM으로 제공. RTX 4090 사용자 보고는 요청 1개에서 173~303 tok/s, 48개에서 합계 2,651~2,983 tok/s | Linux 또는 WSL2, Docker, 디스크 60GB, RAM 16GB. 최고 속도에는 RAM 42GB |
| [KTransformers](https://github.com/kvcache-ai/ktransformers) | CPU와 GPU를 함께 쓰는 대형 MoE 추론과 미세조정 | 모델별 설치 안내 |
| [Project Maya](https://github.com/mw00/project-maya) | GLM-5.3, DeepSeek V4.1 Flash, MiniMax M3.1 Flash를 GPU 1~16장에서 실행 | Qwen4와 Mistral 5 Nano 엔진에는 별도 출처 표시 라이선스 적용 |
| [ExLlamaV3](https://github.com/turboderp-org/exllamav3) | EXL3 양자화와 여러 GPU 분산 | API 서버는 [TabbyAPI](https://github.com/theroyallab/tabbyAPI) 사용 |
| [PolyStrata](https://github.com/simplexai-labs/PolyStrata) | Strata에 없는 모델까지 지원 | 다수 모델이 실험 단계 |
| [Splash](https://github.com/incoai/splash) | Apple Silicon용 추론 서버 | M3 이상, macOS 26.4 이상 |
| [whichllm](https://github.com/Andyyyy64/whichllm) | PC 사양에 맞는 모델 추천 | 추천 결과를 실제 메모리 사용량으로 확인 |

```bash
uvx whichllm@latest
uvx whichllm@latest --gpu "RTX 4090"
```

## 선택 전 확인

1. `nvidia-smi`로 GPU 이름, 메모리, driver를 확인합니다.
2. 모델 파일과 보조 파일을 저장할 SSD 공간을 확보합니다.
3. 같은 모델, 양자화, context, 프롬프트로 첫 토큰 시간과 생성 속도를 비교합니다.
4. 실제 업무 예시로 정답률, 한국어, tool calling을 확인합니다.
5. 모델 라이선스는 엔진 라이선스와 별도로 확인합니다.

## 같은 조건으로 비교하기

1. 모델 버전, 양자화, 엔진 버전, CPU·RAM·GPU·PCIe 연결, 이미지·초안·thinking 설정을 고정합니다. 같은 입력과 최대 출력 200토큰을 씁니다. 다른 모델이면 토크나이저별 실제 입력 토큰 수도 적습니다.
2. 1K, 8K, 32K 입력에서 각각 동시 요청 1개로 시작합니다. 모델 로드 시간과 최초 요청 시간을 분리합니다. 예열 뒤 서로 다른 접두어로 3회 측정해 중앙값을 씁니다. 캐시 재사용 효과는 동일 접두어로 별도 측정합니다.
3. 같은 장비에서 요청 2개와 4개를 시험합니다. 한 장, 두 장 분할, 두 독립 서버를 비교할 때는 동일한 총 요청 수와 출력 제한을 유지합니다.
4. 한국어 지시 준수와 요약 누락, 정답이 정해진 수학 문제의 정답률, 코드의 단위 테스트 통과 수를 함께 기록합니다. 빠르지만 오답이 늘어난 양자화를 구분할 수 있습니다.

| 기록 항목 | 계산·관찰 방법 |
|---|---|
| 첫 토큰 지연 | 클라이언트가 보낸 시점부터 첫 실제 출력 토큰까지 측정. 메타데이터 이벤트 제외 |
| 생성 tok/s | 출력이 2토큰 이상일 때 (출력 토큰 수 − 1) ÷ 첫 토큰부터 마지막 토큰까지의 초 |
| 합산 tok/s | 모든 요청의 출력 토큰 합 ÷ 첫 요청 발송부터 마지막 요청 종료까지의 초 |
| 메모리 | GPU별 최대 사용량, RAM 가용량 최저치, swap 및 SSD 읽기. 두 카드의 평균으로 대체하지 않습니다 |
| 오류 | 로드 거절, 컨텍스트 축소, 메모리 부족, 시간 초과를 각각 기록합니다. 실패한 실행의 속도는 미측정으로 남깁니다 |

서버가 뜨지 않으면 먼저 실패 단계를 찾습니다. 장치가 없으면 드라이버와 엔진의 지원 세대를 확인합니다. 파일을 못 읽으면 분할 조각과 버전을 맞춥니다. 생성 중 메모리 부족은 동시 요청, 컨텍스트, 부속 모델 순으로 점유량을 확인합니다. SSD 읽기가 계속 늘면서 응답이 늦으면 더 작은 팩과 비교합니다.
