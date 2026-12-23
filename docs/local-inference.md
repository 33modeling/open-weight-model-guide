# Strata · Basalt · Magnitude로 어떤 모델을 돌릴 수 있나

2026-12-24 기준 · [모델별 지원표](#모델별-지원표) · [파일별 용량과 다운로드 출처](local-model-files.md) · [설치 후 실행과 측정](serving/local-moe.md) · [버전과 근거](sources.md#로컬-추론-엔진)

## 장비별로 먼저 고를 모델

추론 전용 PC에서 한 번에 대화 하나를 처리한다고 가정했다. 아래의 ‘먼저’는 메모리 여유와 실행 경로를 기준으로 정했다. 답변 품질 순위나 직접 측정한 성능 순위는 없다.

| 장비 | 먼저 실행할 모델과 엔진 | 더 큰 모델 또는 더 높은 정밀도 | 먼저 확인할 한계 |
|---|---|---|---|
| RTX 3050 6GB + RAM 64GB | Magnitude **LFM3 1.7B Q4**, **Qwen3.5 4B Q4** | Strata **Inkling 2 Mini SQ-10**, **Qwen4 Compact**를 RAM과 함께 실험 | 화면 출력이 차지하는 VRAM, CPU 메모리 대역폭 |
| RTX 4090 24GB 한 장 + RAM 64GB | Strata **Qwen4-35B-A3B Compact-v3**, Magnitude **Qwen3.8-27B Q4** | **Muse Glimmer 1.5**, **Inkling 2 Mini SQ-20**, **Qwen3.8-Flash-Next IQ2_XS** | 앞의 두 모델은 메모리 배치 방식이 다르다. Flash-Next는 RAM과 SSD를 함께 쓴다 |
| RTX 4090 한 장 + RAM 128GB | 위 구성에 Strata **Flash-Next UD-Q4_K_XL** 추가 | **Ling 3.2 Air**, **Hy4-Flash**, **DeepSeek V4.1 Flash 1214** 실험 | 대형 팩의 디스크 잔량, SSD 읽기와 첫 응답 시간 |
| 같은 PC에 RTX 4090 두 장 + RAM 64GB | Magnitude **Qwen3.8-27B Q6**, **Qwen3.6-35B-A3B Q6**, **Mistral 5 Nano 95B IQ2_XXS** | **Qwen4 IQ3_XXS**, Strata **Flash-Next IQ3_S** | 각 카드에 KV와 작업 공간이 남는지 확인 |
| 같은 PC에 RTX 4090 두 장 + RAM 128GB 이상 | Strata **Flash-Next Q4**, **Mistral 5 Nano Compact** | Magnitude **Nemotron Super VL 120B**, **GLM-5.3 Flash**, **Mistral 5 Flash** 실험 | 전문가 가중치의 RAM 상주율과 PCIe 전송량 |
| RTX 4090 한 장씩 PC 두 대 | 각 PC에서 **Qwen4 Compact** 또는 **Qwen3.8-27B Q4** 한 개씩 | 한 대는 대화, 다른 한 대는 코드 검토 또는 일괄 처리 | 이 문서의 GPU 분할은 한 호스트 안에서만 적용 |
| RTX 5090 32GB 한 장 | Basalt **Qwen3.8-27B NVFP4**, **Gemma 4 26B-A4B**, **Muse Glimmer 1.5** | **Qwen4 NVFP4**는 RAM 배치와 컨텍스트 확인. 대형 MoE는 시스템 RAM 추가 | Basalt의 모델별 입력 형식과 장치 계획 |

**4090만으로 쓸 수 있는 두 엔진은 Strata와 Magnitude다.** Basalt는 주 GPU로 SM 12.0 또는 지원하는 Spark 통합 GPU를 요구한다. 4090을 두 장 꽂아도 각 칩의 SM은 8.9다. Blackwell 주 카드가 따로 있는 혼합 구성은 [Basalt 조건](serving/local-moe.md#basalt)을 참고한다.

## 모델별 지원표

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
| Muse Glimmer 1.5 30B | ● | ● | ● | GPU | GPU | S IQ2_XS 또는 M INT4-Q4_K. 보조 파일 조합 확인 |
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

1. **빠른 대화**는 Magnitude에서 LFM3와 Qwen3.5를 비교한다. 6GB에서 2~3GB를 화면·작업 공간·KV에 남기면 가중치 예산은 약 3~4GB다. 4B 모델도 비전과 초안을 같이 쓰면 예산을 넘을 수 있다. Magnitude가 줄여도 유지하는 최소 컨텍스트는 32K다.
2. **더 큰 모델**은 Strata의 소형 팩으로 시도한다. 개발자는 Inkling 2 Mini가 4GiB, Qwen4가 6GiB 카드에서도 시작할 수 있다고 안내한다. GPU에 못 들어간 가중치에 접근할 때마다 CPU 계산이나 전송 비용이 생긴다.
3. **Flash-Next**는 S Q2_0의 전문가 전체를 RAM에 두는 데 약 34GB, IQ2_XS는 35.5GB가 필요하다. 64GB RAM의 용량으로 검토할 수 있지만 작은 GPU의 적재 계획부터 확인한다. 6GB에서 처리 속도는 미측정이다. S가 최소 8GiB를 안내하는 Mistral 5 Nano와 12GiB를 안내하는 DeepSeek 1214는 여기서 제외한다.

## RTX 4090 한 장

한 장에서 가장 다른 두 선택지는 **Strata의 Qwen4 Compact**와 **Magnitude의 Qwen3.8-27B Q4**다.

- **Qwen4**는 토큰마다 일부 전문가를 쓰는 MoE다. Compact-v3 본체 15.26GB에 n-gram을 찾는 PLE 조회 표, Loop, 초안 모델과 이미지 변환기를 합치면 28.20GB다. 별도 GPU 환경에서 PLE를 주로 RAM에 두므로 24GB 카드에서 실행한 [공개 사례](#공개-속도와-해석)가 있다. Balanced-v3 본체는 24.87GB라서 같은 여유를 기대하기 어렵다.
- **Qwen3.8-27B**는 밀집 모델이다. Q4 본체 17.56GB와 보조 파일까지 20.55GB인 구성에서 시작한다. 긴 입력이나 이미지가 있으면 실제 컨텍스트와 피크 점유를 확인한다. 여유가 부족하면 IQ3_S로 내려가고 같은 한국어·코딩 과제로 품질 변화를 확인한다.
- **더 큰 모델**은 RAM 64GB라면 Flash-Next IQ2_XS부터, 128GB라면 Q4까지 비교한다. 용량을 올려서 정확도가 얼마나 개선되는지, 첫 답이 늦어져도 그만한 이득이 있는지 같이 잰다.

## RTX 4090 두 장

| 목표 | 배치 | 비교할 기준 |
|---|---|---|
| 한 요청의 응답 시간 단축 | 한 장에 들어가는 Q4 한 개부터 측정 | 같은 Q4를 두 장에 분할한 결과와 첫 토큰 지연·생성 속도 비교 |
| 두 작업을 동시에 수행 | GPU별 독립 서버와 포트 사용 | 같은 시각에 시작한 요청 두 개의 완료 시간, 요청별 속도, 총처리량 |
| 양자화 손실 줄이기 | 27B Q6 또는 35B Q6 한 개를 두 장에 배치 | 같은 모델 Q4 대비 정답률·코드 테스트 통과율 |
| 단일 카드보다 큰 모델 | Mistral 5 Nano IQ2, Flash-Next IQ3 또는 Q4 | 카드별 피크, 호스트 RAM, 캐시가 비어 있을 때와 채워졌을 때의 차이 |

두 장의 명목 합계는 48GB다. 한 장당 3~5GB를 남기면 가중치 예산은 약 38~42GB다. 예를 들어 Magnitude의 Nano IQ2는 33.06GB라 분할 후보이고 IQ3는 44.33GB라 추가 배치가 필요할 수 있다. RTX 4090에는 NVLink가 없어 PCIe 연결 폭, 카드 간 전송과 CPU의 메모리 채널 수가 중요하다. 추론 전용이면 다른 프로세스의 점유량과 지연 변동이 줄어든다. GPU 자체의 대역폭이나 용량은 그대로다.

## 대형 모델의 RAM과 SSD 계산

[Strata 메모리 표](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/MODELS.md#pick-by-memory) 기준이다. ‘RAM + VRAM’은 모델 데이터가 차지하는 추정치다. ‘전문가 전량 RAM’은 전문가를 전부 시스템 RAM에 둘 때의 조건으로, 앞 열과 **더하지 않는다**.

| Flash-Next 팩 | 디스크 본체 GB | 모델 RAM + VRAM 추정 GB | 전문가 전량 RAM 또는 권장 호스트 RAM | 판단 |
|---|---:|---:|---|---|
| Q2_0 | 66.42 | 37.6 | 전문가 34GB | 64GB RAM에서 첫 시험 |
| IQ2_XS | 68.03 | 39.2 | 전문가 35.5GB | 64GB에서 Q2와 품질 비교 |
| IQ3_XXS | 75.84 | 47.0 | 전문가 43GB | 긴 입력에 쓸 메모리 확인 |
| IQ3_S | 83.62 | 54.8 | 전문가 50GB | 64GB에서는 다른 작업과 동시 실행 주의 |
| UD-IQ4_XS | 93.67 | 공급자별 배치 확인 | 호스트 약 72GB | RAM 96GB급부터 계획 |
| UD-Q4_K_XL | 111.33 | 공급자별 배치 확인 | 호스트 약 88GB | RAM 128GB급 권장 |

첫 네 행은 디스크에 두는 조회 표 약 28.80GB가 포함된 배포 파일이다. Q2_0의 66.42GB에서 이를 빼면 약 37.62GB가 남는다. 최초 실행에 초안 생성층 약 6GB와 이미지용 약 1GB를 추가로 받을 수 있다. [원본 모델 카드](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/tree/812d96e10a0dd82b69d749e68693698cf6c36daa)의 125B 본체에 51B 조회 표와 4B 초안 부분을 합하면 약 180B가 된다. 활성 6B는 한 토큰의 계산량을 이해하는 지표다. 저장 공간을 산정할 때는 비활성 전문가와 조회 표도 포함한다.

**상한을 더 올리는 경우**에는 디스크부터 거른다. 예를 들어 남은 공간이 100GB면 130.55GB짜리 Hy4 SQ-64를 모두 받을 수 없다. DeepSeek 1214 IQ1_S 조합은 223.46GB이므로 SSD에 250GB 이상을 비우고 128GB 이상의 RAM에서 배치 계획을 먼저 살펴보는 편이 좋다. 이는 다운로드와 실행을 시험할 출발점이다. 594B Inkling을 포함해 대형 모델은 사용 가능한 메모리와 저장장치 속도를 확인하기 전에는 대화용으로 추천하기 어렵다.

## 공개 속도와 해석

다음은 개발자와 사용자 공개 측정이다. 이 저장소에서 GPU를 구동해 얻은 수치는 없다. 배속은 모델·팩·입력·설정을 모두 맞춘 실험에서만 계산한다.

| 장비와 출처 | 조건 | 관측값 |
|---|---|---|
| [4090 한 장, Strata 릴리스](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) | Linux, Qwen4 Compact-v3, 기본 생성과 DFlash2 비교 | 기본 197.3, DFlash2 205.5 tok/s |
| [4090 한 장, Strata 동시 대화](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/QWEN4_35B.md#L142-L149) | Linux, Qwen4 Compact-v3, thinking 끔, 200토큰 출력, 예열 뒤 3회 중앙값 | 입력 1K, 동시 2개일 때 대화당 생성 117, 4개일 때 80 tok/s. 입력 처리 포함 합산은 각각 182, 239 tok/s |
| [같은 동시 대화 실험](https://github.com/Niko1221/Strata/blob/112694e6c55b9e6c5e336adc613824d309e39396/docs/QWEN4_35B.md#L142-L149) | 입력만 약 8K로 늘림 | 입력 처리 포함 합산은 동시 2개 89, 4개 95 tok/s |
| [4090 한 장, 장비 사양](https://github.com/Niko1221/Strata/issues/2668#issuecomment-6209047942) · [후속 측정](https://github.com/Niko1221/Strata/issues/2668#issuecomment-6221452061) | Windows, 24GiB GPU, i7-13700K, RAM 127.8GiB, Strata 0.1.44.1, Flash-Next Q4, 재보정 후 | 짧은 대화 62.8, 에이전트 80.7 tok/s |
| [4090 두 장, 사용자 기록](https://github.com/Niko1221/Strata/issues/4573) | Threadripper 3970X, RAM 128GiB, PCIe 4.0 x16 두 개, Strata 0.1.52, Flash-Next Q4, 캐시 예열 후 | 110~120K에서 생성 122~127 tok/s. 새 입력 185,013토큰 처리는 약 57초 |

동시 대화가 2개에서 4개로 늘면 총처리량이 증가해도 한 사람의 생성 속도는 떨어질 수 있다. 장문 작업은 입력 처리 시간이 길어져서 생성 속도가 빨라도 기다리게 된다. [Magnitude 벤치마크](https://magnitude.dev/benchmarks)의 3090 수치는 4090 예상값에서 제외했다. Basalt는 4090 단독 경로가 없어 속도를 기입하지 않았다.

다음 단계는 [실행 전 판정과 비교 실험](serving/local-moe.md)이다. 기존 vLLM·SGLang·llama.cpp 구성은 [하드웨어 매트릭스](hardware-matrix.md)에서 찾을 수 있다.
