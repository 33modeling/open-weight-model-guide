<!-- repo-navigation:begin -->
# open-weight-model-guide 작업 지침

멀티 GPU 오픈웨이트 LLM 배포 가이드. 개인 PC의 단일 GPU 구성도 다룬다. 빌드와 자동 테스트가 없는 공개 문서 저장소이며, 실행 스크립트는 `docs/uncensored-large-models/scripts/`에만 있다.

먼저 `README.md`를 읽는다. 더 필요하면 `docs/CODE.md`(파일별 역할과 핵심 로직), `docs/ARCHITECTURE.md`(설계와 모듈 연결), `docs/USAGE.md`(실행, 검사, 배포 방법), `docs/code-atlas.md`(데이터 흐름과 바꿀 때 영향받는 곳)를 본다. 고칠 파일이 있는 폴더에 `AGENTS.md`가 따로 있으면 그 규칙을 먼저 따른다.

## 고치는 곳

- `README.md`: 첫 화면
- `docs/local-inference.md`: 개인 PC 모델 선택
- `docs/local-model-files.md`: 개인 PC 파일 크기
- `docs/korean-models.md`: 국내 개발 모델
- `docs/upcoming/qwen3.8.md`: 과거 기록
- `docs/sources.md`: 자료와 설정
- `docs/coding-matrix.md`: 자료와 설정
- `docs/memory-sizing.md`: 자료와 설정
- `docs/model-options.md`: 자료와 설정
- `docs/hardware-matrix.md`: 자료와 설정

## 일하는 규칙

- 질문에는 답만 한다. 고치라는 말이 있을 때 고치고, 시킨 범위만 바꾼다.
- 시작할 때 `git status --short`를 본다. 내가 바꾸지 않은 변경은 그대로 두고, 내 파일만 골라 커밋한다.
- 파일 이름, 명령, 숫자는 기억이 아니라 파일을 열어 확인하고 쓴다. 확인하지 못한 것은 확인하지 못했다고 적는다.
- 비밀번호, 토큰, 개인 자료는 커밋과 출력에 넣지 않는다. 커밋 문구와 파일에 AI 도구 이름이나 서명을 넣지 않는다.

## 끝내는 기준

1. 바꾼 파일을 다시 열어 내용을 확인했고, 실행할 수 있는 파일은 직접 실행해 결과를 봤다.
2. 커밋하고 push한 뒤 `git ls-remote origin HEAD`가 내 커밋과 같은지 확인했다.
3. 보고에 바뀐 점, 실행한 명령과 결과, 하지 못한 확인을 적었다.
<!-- repo-navigation:end -->

<!-- guide-maintenance:begin -->
## 작업 지침을 갱신할 때

- 모델 정보를 고칠 때는 원문 자료의 판본과 적용 범위를 확인하고 해당 항목의 링크를 따라 근거를 찾을 수 있게 한다. (`README.md`, `LICENSE`)
- 원본이나 생성 경로가 바뀌면 이 문서의 해당 경로와 검증 방법을 갱신한다. 실행 명령은 작업 위치와 통과 기준을 함께 적고 배포 단계가 있으면 반영 대상까지 확인한다.
- 새 저장소를 만들면 그 코드와 설정을 조사해 첫 커밋에 루트 `AGENTS.md`를 포함한다. 목적, 편집 원본과 생성물, 검증한 명령과 통과 기준, 해당하는 배포 절차를 적고 첫 푸시 후 원격 파일을 확인한다.
<!-- guide-maintenance:end -->

<!-- local-model:begin -->
## 로컬 모델에 맡겨 볼 일

새 PC에서 Muse Glimmer 30B나 Qwen4-35B-A3B 같은 로컬 모델로 작업할 때 이 목록에서 고른다. 두 모델은 글과 이미지를 읽고 글만 쓴다. 이 저장소에서 돌려 본 기록은 아직 없으니(2026-12-29) 한 번에 한 가지만 맡기고, 위 규칙과 검사로 결과를 확인한다.

- `docs/memory-sizing.md`의 계산식과 예시 숫자를 다시 계산하고 단위 오류 찾기
- `docs/hardware-matrix.md`와 `docs/best-pick/README.md`의 추천 모델이 서로 다른 곳 찾기
- `docs/local-inference.md`의 파일 크기와 `docs/local-model-files.md`의 값 대조
- `docs/uncensored-large-models/scripts/common.sh`의 입력 검사와 따옴표 처리 점검
- `docs/serving/llama-cpp.md`와 `docs/serving/vllm.md`의 실행 명령에서 빠진 선택 항목 찾기
- `docs/korean-models.md`의 긴 설명을 모델별 용도·크기·라이선스 표로 요약

로컬 모델만으로 안 되는 일:

- 모델 카드와 엔진 공식 문서에서 최신 값 확인
- 대상 GPU에서 메모리와 속도 측정
<!-- local-model:end -->
