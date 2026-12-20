> **작업 순서** · 이 문서와 [프로젝트 안내](./README.md)를 먼저 읽는다. 수정할 파일까지 경로를 따라 하위 지침을 확인하고, 기존 변경 사항과 이번 작업의 검증 범위를 구분한다.

<!-- repo-navigation:begin -->
# 에이전트 작업 가이드 · open-weight-model-guide

멀티 GPU 오픈웨이트 LLM 배포 가이드.

- 작업 전 읽을 문서 · `README.md`, `docs/ARCHITECTURE.md`, `docs/CODE.md`, `docs/USAGE.md`.

## 변경 지점 찾기

- `LICENSE`
- 자료·설정 — `docs/sources.md` · `하드웨어`, `Qwen3.6`, `Qwen3.5`, `Qwen3`
- 자료·설정 — `docs/coding-matrix.md` · `구성별 코딩 1순위`, `MiniMax M2 계열`, `코딩 모델 선택 규칙`
- 자료·설정 — `docs/memory-sizing.md` · `1. 순수 가중치 하한`, `2. 실용 가중치 예산`, `3. GPU 세대와 정밀도`, `4. 여러 GPU의 메모리는 자동 합산되지 않음`
- 자료·설정 — `docs/model-options.md` · `크기 순 정리`, `Qwen3.6`, `Qwen3.5`, `Qwen3`
- 자료·설정 — `docs/hardware-matrix.md` · `소비자 GPU`, `A100`, `H100 80GB`

## 작업 순서와 회귀 기준

- 먼저 작은 예시 입력과 기대 결과를 정한다. 정상 입력과 누락된 설정을 각각 검증하고 실패한 단계에서 이미 바뀐 파일이나 상태를 확인한다. 같은 입력을 다시 처리했을 때 중복되는 변경을 찾는다.
- 기존 실행 환경에 설치·동기화하지 말고 격리된 경로에서 차이를 검토한다. 저장소에서 정한 형식 검사와 변경 모듈의 회귀 검사를 구분한다.

## 검증과 인계

- 변경 전후의 같은 입력으로 결과를 비교한다. 자동 검사가 확인되지 않은 동작은 재현 순서·기대값·실제값을 기록한다.
- 작업 전후 `git status --short`로 기존 변경을 구분한다. `git diff --cached --check`와 `git diff --cached --stat`으로 커밋 범위를 확인한다. 실행한 검사와 미실행 사유를 구분하고 인증값과 개인 자료는 제외한다.
<!-- repo-navigation:end -->
