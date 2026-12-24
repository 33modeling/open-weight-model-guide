# Strata · Basalt · Magnitude로 어떤 모델을 돌릴 수 있나

2026-12-24 기준 · [모델별 지원표](#모델별-지원표) · [파일별 용량과 다운로드 출처](local-model-files.md) · [설치 후 실행과 측정](serving/local-moe.md) · [버전과 근거](sources.md#로컬-추론-엔진)

## 장비별로 먼저 고를 모델

**코딩과 도구 호출 정확도를 우선하면 RTX 4090 한 장으로 Muse Glimmer 1.5 30B의 공식 INT4부터 평가한다.** 두 장이 있어도 한 요청의 품질은 같은 모델·같은 설정에서 자동으로 높아지지 않는다. 병렬 작업이 많을 때는 독립 복제본, 양자화 손실이 의심될 때는 상위 정밀도로 나눠 시험한다.

| 추론 전용 장비 | 품질 우선 선택 | 이유와 제한 |
|---|---|---|
| RTX 3050 6GB + RAM 64GB | **추천 보류** | Muse INT4 본체만 15.69GB. RAM을 써서 시작하더라도 업무에 충분한 지연시간과 품질을 함께 확인하지 못했다 |
| RTX 4090 24GB 한 장 | **Muse Glimmer 1.5 30B INT4-Q4_K** | [Strata](serving/local-moe.md#장치별-기동-계획) 또는 [Magnitude](serving/local-moe.md#magnitude). 긴 입력에서 KV 캐시가 충분한지 확인 |
| 같은 PC에 RTX 4090 두 장 | **Muse 1.5 INT4 두 복제본** 또는 **Strata Q6·Q8 분할 시험** | 동시에 두 작업을 처리한다면 GPU당 한 개. 한 작업의 정답률을 높이려면 Q6·Q8의 실제 개선부터 검증 |
| RTX 4090 한 장씩 PC 두 대 | **각각 Muse 1.5 INT4** | 독립 요청을 분배한다. 두 PC의 VRAM은 합산하지 않는다 |
| RTX 5090 32GB 한 장 | **Muse 1.5 NVFP4** | [Basalt 팩](local-model-files.md#basalt) 19.31GB. 4090 단독·두 장에서는 Basalt의 주 GPU 조건을 만족하지 못한다 |

### 추천 근거

[Meta의 공개 평가](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4/blob/main/README.md)와 [평가 방법](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology)에서 세 모델의 추론 강도는 `xhigh`다. 아래 수치는 모델 선택에 쓰는 공개 결과다. 로컬 INT4·Q6·Q8 팩에서 같은 점수가 재현될지는 별도로 확인해야 한다.

| 과제 | Muse Glimmer 1.5 30B | Qwen4-35B-A3B | Qwen3.8-27B |
|---|---:|---:|---:|
| 코드 수정 · DeepSWE v1.1 | **74.1** | 63.0 | 49.1 |
| 터미널 작업 · Terminal-Bench 4.1 | **34.9** | 21.2 | 5.6 |
| 비영어권 에이전트 · Omnilingual GAIA non-en | **73.0** | 63.9 | 61.3 |
| 고난도 추론 · HLE Diamond | **24.7** | 11.1 | 15.3 |
| 지식·오답 감점 · AA-Omniscience v1.1 | −5.9 | **2.0** | −6.0 |

**한국어 문서 검색·답변은 별도로 판단한다.** [Allganize 299문항 독립 평가](https://bric.pe.kr/blog/muse-glimmer-1-5-30b-korean-document-rag-eval)에서 최대 사고 설정의 Muse 1.5와 사고를 켠 Qwen3.8-27B는 각각 78.3%와 77.9%였다. 보조 채점에서는 79.9%와 80.6%로 순서가 바뀌었다. 주 채점에서 한쪽만 맞힌 문항은 6개와 5개였다. 유의한 우열은 확인되지 않았다. 같은 RTX 3090에서 문항당 24.1초와 9.5초였고 Ollama 버전이 달랐다. 텍스트로 추출한 문서 평가이므로 이미지 이해나 4090 속도로 일반화하지 않는다.

**교체 기준**은 실제 업무에서 해결한 문제 수다. 동일한 버그, 테스트, 한국어 질문과 도구 권한을 주고 시간 제한 내에 테스트를 모두 통과한 작업과 근거가 맞는 답변을 각각 센다. 실패·시간 초과와 근거 없는 답변도 기록한다. 성공률이 비슷하면 요청부터 작업 완료까지의 시간과 첫 토큰 지연을 함께 비교한다. 대형 MoE와 저비트 팩의 용량표는 실험 대상을 찾을 때만 쓴다.

[Strata · Magnitude · Basalt 실행 방법](serving/local-moe.md) · [엔진별 파일 합산](local-model-files.md) · [공개 속도](#공개-속도와-해석)

## 모델별 지원표

아래 24종은 **지원 여부와 용량 검토용**이다. 표의 GPU·경계·혼합은 메모리 판정이며 품질 추천은 [위의 비교 근거](#추천-근거)를 따른다.

모델 이름의 B는 10억 파라미터 단위다. A 뒤의 수는 토큰마다 활성화되는 규모다. 예를 들어 35B-A3B는 전체 약 350억 개 중 약 30억 개가 활성화된다.

엔진별로 **S**는 [Strata의 대표 배포 경로](local-model-files.md#strata), **M**은 [Magnitude 추천 카탈로그](local-model-files.md#magnitude), **B**는 [Basalt 어댑터](local-model-files.md#basalt)를 가리킨다. **●**는 해당 항목을 확인했다는 뜻이고 **—**는 이 범위에서 확인하지 못했다는 뜻이다. Magnitude에서 계열이 일치하는 다른 GGUF는 `models show`로 별도 판정한다. 지원표는 전 세계 GGUF를 열거하지 않는다.

4090 열은 **같은 PC에 1장 또는 2장**을 장착했을 때의 계획이다. **GPU**는 대표 양자화 본체가 보수적인 가중치 예산에 들어가는 후보, **경계**는 부속 파일·KV·분할에 따라 초과할 수 있는 후보, **혼합**은 RAM이나 디스크에 일부를 두는 경로다. **대용량**은 64GB RAM 구성에서 바로 권하기 어려운 실험용이다. 실행 성공을 뜻하는 표시는 없다. 두 장 열의 GPU 판정은 엔진이 해당 모델을 분할하거나 한 장에 올릴 수 있어야 유효하다.

| 모델 | S | M | B | 4090 한 장 | 4090 두 장 | 판단에 쓴 팩과 주의점 |
|---|:---:|:---:|:---:|---|---|---|
| Liquid LFM3 1.7B | — | ● | — | GPU | GPU | M QAD-Q4_0 1.05GB. 작은 장비의 첫 응답 비교용 |
| Qwen3.5 4B | — | ● | — | GPU | GPU | M Q4 본체 2.99GB, 이미지·초안 포함 4.35GB |
| Nemotron 3.5 Bolt E4B | — | ● | — | GPU | GPU | M Q4_K_M 본체 6.18GB. 6GB 카드에서는 여유 부족 |
| Gemma 4 12B | — | ● | ● | GPU | GPU | M IT QAT Q4 7.15GB. B F8은 텍스트 전용 |
| Gemma 4 26B-A4B | — | — | ● | 별도 확인 | 별도 확인 | B 전용 팩 18.43GB. M에서 같은 계열 GGUF 호환성 확인 |
| Inkling 2 Mini 26.4B-A5.4B | ● | ● | ● | GPU | GPU | S SQ-15 또는 SQ-20. M IQ3_S는 보조 파일 포함 13.06GB |
| Qwen3.8-27B | — | ● | ● | GPU Q4 | GPU Q6 | M Q4 17.56GB, Q6 25.30GB. 밀집 모델 |
| Muse Glimmer 30B | — | ● | — | GPU Q4 | GPU Q8 | M Q4 19.56GB, Q8 35.98GB. 1.5와 다른 체크포인트 |
| Muse Glimmer 1.5 30B | ● | ● | ● | GPU | GPU | S·M 공식 INT4 본체 15.69GB. 두 장에서 S Q6·Q8 분할 검토 |
| Gemma 4 31B | — | — | ● | 별도 확인 | 별도 확인 | B 팩 26.13GB. B의 Gemma는 단일 카드만 지원 |
| Qwen3.6-35B-A3B | ● | ● | ● | GPU Q3, 경계 Q4 | GPU Q6 | M Q3 18.55GB, Q6 33.94GB. S Q4는 RAM 배치 가능 |
| Ornith 1.5 35B-A3B | ● | — | — | 경계 Q4 | GPU Q6 | S Q4_K_M 본체 21.71GB. Qwen3.6 경로 이용 |
| Qwen4-35B-A3B | ● | ● | ● | 혼합 Compact | GPU 후보 M IQ3 또는 혼합 S | S의 PLE와 M의 n-gram 조각까지 계산 |
| Nemotron 3.5 Bolt 74B-A9B | — | ● | — | 경계 | GPU | M IQ2_XXS 본체 22.02GB, 보조 파일 포함 24.75GB |
| Mistral 5 Nano 95B-A6.7B | ● | ● | ● | 혼합 | GPU IQ2, 경계 Compact | M 33.06GB 또는 S 40.97GB. M IQ3는 44.33GB |
| Ling 3.2 Air 104B-A7.4B | ● | — | — | 대용량 | 대용량 | S SQ-96, 제작사 기준 RAM 96GiB 이상 권장 |
| Nemotron 3.5 Super VL 120B-A12B | — | ● | — | 혼합 | 혼합 | M Q2 60.88GB, Q4 89.99GB. 이미지 입력 포함 시험 |
| Qwen3.8-Flash-Next | ● | ● | ● | 혼합 | 혼합 | S IQ2_XS 또는 IQ3_S. 125B 본체 중 6B 활성, 별도 조회 표 |
| Hy4-Flash 220B-A12B | ● | — | ● | 혼합 | 혼합 | S SQ-64는 64GiB RAM 목표. Engram 포함 디스크 130.55GB |
| GLM-5.3 Flash 321.3B-A18B | — | ● | 변환 | 대용량 | 대용량 | M IQ2 103.01GB. B는 GGUF 변환과 텍스트 입력만 확인 |
| Mistral 5 Flash 422B-A24.1B | — | ● | — | 대용량 | 대용량 | M IQ2_XXS 128.12GB. Nano와 구별 |
| DeepSeek V4.1 Flash 552B-A16B | ● | ● | ● | 대용량 | 대용량 | S 1214 IQ1_S 223.46GB. B의 기성 팩은 1017 |
| Inkling 2 Small 594B-A17B | — | ● | — | 대용량 | 대용량 | M IQ2 194.68GB. Mini와 메모리 요구량 차이가 큼 |
| ERNIE 5.5 Flash Preview | — | — | ● | 대상 외 | 대상 외 | B MXFP4 166.72GB. Blackwell 주 카드와 RAM 필요 |

## RTX 3050 6GB와 RAM 64GB

품질을 우선하면 이 장비에서는 추천을 보류한다. 6GB에서 화면·런타임·KV에 2~3GB를 쓰면 가중치 예산은 약 3~4GB다. Muse 1.5는 공식 INT4 본체의 상당 부분을 GPU 밖에 둬야 한다. Strata가 자동 선택하는 IQ2_XS는 저비트와 CPU 병용 조건까지 바뀌므로 공식 모델의 점수나 고성능 GPU 속도를 그대로 적용할 수 없다.

## RTX 4090 한 장

1. **공식 1.5 팩을 명시한다.** [Meta의 GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa)에서 `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`를 확인한다. `muse-glimmer-30b`는 이전 세대다. 비전과 초안까지 포함한 파일 크기는 Strata 19.39GB, Magnitude 19.23GB다. 모델 실행 중 KV와 작업 공간은 따로 필요하다.
2. **긴 작업은 완료까지 측정한다.** Meta는 복잡한 코딩에 `high` 또는 `xhigh`를 제시한다. 엔진이 지원하는 설정과 실제 적용값을 기록하고 동일 시간 제한 안에서 성공한 과제를 센다. 추론 강도와 양자화를 동시에 바꾸면 개선 원인을 구분하기 어렵다.
3. **응답이 늦을 때**는 같은 INT4에서 DFlash-2 사용 여부와 출력 길이를 먼저 비교한다. 한국어 문서 답변에 한해 Qwen3.8-27B를 비교할 근거가 있다. Qwen4의 [높은 생성 속도](#공개-속도와-해석)는 코딩 성공률을 보장하지 않는다.

## RTX 4090 두 장

| 목표 | 배치 | 검증 기준 |
|---|---|---|
| 복수의 독립 작업 | 카드별 Muse 1.5 INT4 한 개, 서로 다른 포트 | 같은 작업 묶음에서 제한 시간 내에 해결한 건수와 요청별 대기시간 |
| 한 작업의 정확도 향상 | Strata에서 같은 1.5의 UD-Q6_K_XL 또는 Q8_0 분할 | 본체 26.25GB 또는 29.61GB. INT4 대비 개선된 정답 수와 지연을 측정한 뒤 채택 |
| 더 큰 모델 시험 | RAM 128GB에서 Flash-Next Q4 등 별도 평가 | 동일한 과제에서 Muse보다 잘하는지 미확인. 파라미터 수만으로 교체하지 않는다 |

[Strata의 배치 함수](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/terminal/strata_control/glimmer_fit.py)에 장당 24, RAM 64, SM 주 버전 8, 컨텍스트 8,192, 동시 요청 1을 넣으면 자동 선택은 한 장 `GSQ-RCO-IQ3_S`, 두 장 `UD-Q6_K_XL`이다. 아래 파일 크기는 [지정된 보조 파일](local-model-files.md#strata)을 포함한다. 이 표는 플래너의 정적 결과다.

| 카드 수 | 명시할 팩 | 디스크 합계 | 플래너의 전역 KV / DFlash-2 |
|---|---|---:|---|
| 1 | INT4-Q4_K | 19.39GB | FP16 / 켬 |
| 2 | UD-Q6_K_XL | 29.95GB | FP16 / 켬 |
| 2 | Q8_0 | 33.31GB | FP16 / 켬 |

Q6·Q8은 같은 체크포인트의 다른 배포본이다. 양자화에 맞춰 학습한 공식 INT4보다 실전 정확도가 높다고 단정할 수 없다. [실행 명령](serving/local-moe.md#장치별-기동-계획)으로 실제 카드 배치를 먼저 확인한다.

두 장의 명목 합계는 48GB다. 한 장당 3~5GB를 남기면 가중치 예산은 약 38~42GB다. 예를 들어 Magnitude의 Nano IQ2는 33.06GB라 분할 후보이고 IQ3는 44.33GB라 추가 배치가 필요할 수 있다. RTX 4090에는 NVLink가 없어 PCIe 연결 폭, 카드 간 전송과 CPU의 메모리 채널 수가 중요하다. 추론 전용이면 다른 프로세스의 점유량과 지연 변동이 줄어든다. GPU 자체의 대역폭이나 용량은 그대로다.

## 대형 모델의 RAM과 SSD 계산

[Strata 메모리 표](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/MODELS.md#pick-by-memory) 기준이다. ‘RAM + VRAM’은 모델 데이터가 차지하는 추정치다. ‘전문가 전량 RAM’은 전문가를 전부 시스템 RAM에 둘 때의 조건으로, 앞 열과 **더하지 않는다**.

| Flash-Next 팩 | 디스크 본체 GB | 모델 RAM + VRAM 추정 GB | 전문가 전량 RAM 또는 권장 호스트 RAM | 판단 |
|---|---:|---:|---|---|
| Q2_0 | 66.42 | 37.6 | 전문가 34GB | 64GB 장비 용량 검토 |
| IQ2_XS | 68.03 | 39.2 | 전문가 35.5GB | 64GB에서 Q2와 품질 비교 |
| IQ3_XXS | 75.84 | 47.0 | 전문가 43GB | 긴 입력에 쓸 메모리 확인 |
| IQ3_S | 83.62 | 54.8 | 전문가 50GB | 64GB에서는 다른 작업과 동시 실행 주의 |
| UD-IQ4_XS | 93.67 | 공급자별 배치 확인 | 호스트 약 72GB | RAM 96GB급부터 계획 |
| UD-Q4_K_XL | 111.33 | 공급자별 배치 확인 | 호스트 약 88GB | RAM 128GB급으로 용량 계획 |

첫 네 행은 디스크에 두는 조회 표 약 28.80GB가 포함된 배포 파일이다. Q2_0의 66.42GB에서 이를 빼면 약 37.62GB가 남는다. 최초 실행에 초안 생성층 약 6GB와 이미지용 약 1GB를 추가로 받을 수 있다. [원본 모델 카드](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/tree/812d96e10a0dd82b69d749e68693698cf6c36daa)의 125B 본체에 51B 조회 표와 4B 초안 부분을 합하면 약 180B가 된다. 활성 6B는 한 토큰의 계산량을 이해하는 지표다. 저장 공간을 산정할 때는 비활성 전문가와 조회 표도 포함한다.

**상한을 더 올리는 경우**에는 디스크부터 거른다. 예를 들어 남은 공간이 100GB면 130.55GB짜리 Hy4 SQ-64를 모두 받을 수 없다. DeepSeek 1214 IQ1_S 조합은 223.46GB이므로 SSD에 250GB 이상을 비우고 128GB 이상의 RAM에서 배치 계획을 먼저 살펴보는 편이 좋다. 이는 다운로드와 실행을 시험할 출발점이다. 594B Inkling을 포함해 대형 모델은 사용 가능한 메모리와 저장장치 속도를 확인하기 전에는 대화용으로 추천하기 어렵다.

## 공개 속도와 해석

다음은 개발자와 사용자 공개 측정이다. 이 저장소에서 GPU를 구동해 얻은 수치는 없다. 배속은 모델·팩·입력·설정을 모두 맞춘 실험에서만 계산한다.

| 장비와 출처 | 조건 | 관측값 |
|---|---|---|
| [4090 한 장, Muse 1.5 외부 측정](https://blog.velstech.net/muse-glimmer-1-5-cloud-gpu-benchmark) | llama.cpp b13537, Unsloth UD-Q4_K_XL, llama-bench 3회 | pp512 3,535.3 tok/s, tg128 55.83 tok/s. Strata·Magnitude의 공식 INT4 속도는 미측정 |
| [4090 한 장, Strata 릴리스](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) | Linux, Qwen4 Compact-v3, 기본 생성과 DFlash2 비교 | 기본 197.3, DFlash2 205.5 tok/s |
| [4090 한 장, Strata 동시 대화](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/QWEN4_35B.md#L142-L149) | Linux, Qwen4 Compact-v3, thinking 끔, 200토큰 출력, 예열 뒤 3회 중앙값 | 입력 1K, 동시 2개일 때 대화당 생성 117, 4개일 때 80 tok/s. 입력 처리 포함 합산은 각각 182, 239 tok/s |
| [같은 동시 대화 실험](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/QWEN4_35B.md#L142-L149) | 입력만 약 8K로 늘림 | 입력 처리 포함 합산은 동시 2개 89, 4개 95 tok/s |
| [4090 한 장, 장비 사양](https://github.com/Niko1221/Strata/issues/2668#issuecomment-6209047942) · [후속 측정](https://github.com/Niko1221/Strata/issues/2668#issuecomment-6221452061) | Windows, 24GiB GPU, i7-13700K, RAM 127.8GiB, Strata 0.1.44.1, Flash-Next Q4, 재보정 후 | 짧은 대화 62.8, 에이전트 80.7 tok/s |
| [4090 두 장, 사용자 기록](https://github.com/Niko1221/Strata/issues/4573) | Threadripper 3970X, RAM 128GiB, PCIe 4.0 x16 두 개, Strata 0.1.52, Flash-Next Q4, 캐시 예열 후 | 110~120K에서 생성 122~127 tok/s. 새 입력 185,013토큰 처리는 약 57초 |

동시 대화가 2개에서 4개로 늘면 총처리량이 증가해도 한 사람의 생성 속도는 떨어질 수 있다. 장문 작업은 입력 처리 시간이 길어져서 생성 속도가 빨라도 기다리게 된다. [Magnitude 벤치마크](https://magnitude.dev/benchmarks)의 3090 수치는 4090 예상값에서 제외했다. Basalt는 4090 단독 경로가 없어 속도를 기입하지 않았다.

다음 단계는 [실행 전 판정과 비교 실험](serving/local-moe.md)이다. 기존 vLLM·SGLang·llama.cpp 구성은 [하드웨어 매트릭스](hardware-matrix.md)에서 찾을 수 있다.
