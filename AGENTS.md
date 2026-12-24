> **작업 순서** · 이 문서와 [프로젝트 안내](./README.md)를 먼저 읽는다. 수정할 파일까지 경로를 따라 하위 지침을 확인하고, 기존 변경 사항과 이번 작업의 검증 범위를 구분한다.

<!-- repo-navigation:begin -->
# 에이전트 작업 가이드 · open-weight-model-guide

멀티 GPU 오픈웨이트 LLM 배포 가이드. 개인 PC의 단일 GPU 구성도 다룬다. 빌드와 자동 테스트가 없는 공개 문서 저장소이며, 실행 스크립트는 `docs/uncensored-large-models/scripts/`에만 있다.

- 작업 전 읽을 문서 · `README.md`, `docs/ARCHITECTURE.md`, `docs/CODE.md`, `docs/USAGE.md`.

## 변경 지점 찾기

- 첫 화면 — `README.md` · `포함된 하드웨어`, `구성별 대표 시작점`, `엔진 선택 요약`, `판정 기호`
- 개인 PC 모델 선택 — `docs/local-inference.md` · `장비별로 먼저 고를 모델`, `추천 근거`, `모델별 지원표`
- 개인 PC 파일 크기 — `docs/local-model-files.md` · `Strata`, `Magnitude`, `Basalt`
- 개인 PC 엔진 설치·실행 — `docs/serving/local-moe.md`
- 2026년 8월 이후 서버용 모델 — `docs/models-2026-h2.md` · `구성별 시작점`, `모델 목록`, `실행 명령`, `라이선스 확인`
- 국내 개발 모델 — `docs/korean-models.md`. 임베딩·리랭커·OCR·음성 — `docs/companion-models.md`. RTX PRO 6000·DGX Spark·Mac·Ryzen AI Max — `docs/single-box.md`
- 엔진 비교와 서버 실행 명령 — `docs/engine-selection.md`, `docs/serving/README.md`, `docs/serving/vllm.md`, `docs/serving/sglang.md`, `docs/serving/llama-cpp.md`
- 구성별 한 개 추천 — `docs/best-pick/`. 학습 자원 — `docs/training-sizing.md`
- 과거 기록 — `docs/upcoming/qwen3.8.md`. 공개 전 전망이므로 현재 크기나 추천의 근거로 쓰지 않는다.
- `LICENSE`
- 자료·설정 — `docs/sources.md` · `서버용 신규 모델`, `로컬 추론 엔진`, `파일 합산과 판정 재현`, `체크포인트 크기 측정`
- 자료·설정 — `docs/coding-matrix.md` · `로컬 코딩 비교 후보`, `구성별 코딩 1순위`, `MiniMax M2 계열`, `코딩 모델 선택 규칙`
- 자료·설정 — `docs/memory-sizing.md` · `1. 순수 가중치 하한`, `2. 실용 가중치 예산`, `3. GPU 세대와 정밀도`, `4. 여러 GPU의 메모리는 자동 합산되지 않음`
- 자료·설정 — `docs/model-options.md` · `크기 순 정리`, `로컬 추론 팩`, 모델 계열별 절
- 자료·설정 — `docs/hardware-matrix.md` · `전제`, `소비자 GPU`, `A100`, `H100 80GB`

## 수치와 추천을 고칠 때

- 새 모델과 하드웨어를 넣는 순서, 판정 기호 기준은 `docs/USAGE.md` 2–4절을 따른다. `docs/ARCHITECTURE.md`와 `docs/CODE.md`의 문서 수·표 수·검산은 2026-08 기준이다.
- 기준일이 둘이다. 기존 서버 표는 2026년 7월(문서마다 7월 19일 또는 20일), 개인 PC 자료와 2026년 하반기 모델은 2026-12-24다. 다시 확인한 문서의 기준일만 올린다.
- `docs/best-pick/` 순위에는 2026년 8월 이후 서버용 모델이 반영되지 않았다. 순위에 넣을 때는 각 문서의 안내 문구도 함께 고친다.
- 메모리에 들어가는지와 품질이 좋은지는 따로 판단한다. 큰 모델이 적재된다는 이유로 추천하지 않는다. 현재 4090의 코딩 시작점은 Muse Glimmer 1.5 30B이고 근거는 `docs/local-inference.md`의 `추천 근거`에 있다. 추천을 바꾸면 README, `docs/coding-matrix.md`, `docs/engine-selection.md`, `docs/hardware-matrix.md`, `docs/serving/local-moe.md`, `docs/models-2026-h2.md`를 함께 대조한다.
- Basalt의 주 GPU는 Blackwell이어야 한다. RTX 4090이나 H100만 있는 구성에 Basalt를 추천하지 않는다.
- 크기는 decimal GB이며 고정 리비전의 모든 분할 조각과 필수 공유 파일을 합산한다. 같은 수치가 여러 문서에 반복되므로 `grep -rn "595\.2" --include=*.md .`처럼 이전 값을 먼저 찾는다. n-gram 표를 RAM에 두는 모델은 GPU 몫과 RAM 몫을 구분한다.
- 이 저장소는 Strata·Basalt·Magnitude를 실행하거나 신규 모델의 속도를 재지 않았다. 공개 수치에는 제작사·업로더·독립 평가 여부를 밝히고 직접 실측한 것처럼 쓰지 않는다. 모델 라이선스와 엔진 코드 라이선스도 구분한다.

## 작업 순서와 회귀 기준

- 먼저 작은 예시 입력과 기대 결과를 정한다. 정상 입력과 누락된 설정을 각각 검증하고 실패한 단계에서 이미 바뀐 파일이나 상태를 확인한다. 같은 입력을 다시 처리했을 때 중복되는 변경을 찾는다.
- 기존 실행 환경에 설치·동기화하지 말고 격리된 경로에서 차이를 검토한다. 저장소에서 정한 형식 검사와 변경 모듈의 회귀 검사를 구분한다.

## 검증과 인계

- 문서 제목이나 파일을 바꾸면 상대 링크와 `#` 앵커를 확인한다. 자동 링크 검사는 없다. Markdown 형식 기준은 `.markdownlint-cli2.jsonc`다.
- 변경 전후의 같은 입력으로 결과를 비교한다. 자동 검사가 확인되지 않은 동작은 재현 순서·기대값·실제값을 기록한다.
- 작업 전후 `git status --short`로 기존 변경을 구분한다. `git diff --cached --check`와 `git diff --cached --stat`으로 커밋 범위를 확인한다. 실행한 검사와 미실행 사유를 구분하고 인증값과 개인 자료는 제외한다.
<!-- repo-navigation:end -->
