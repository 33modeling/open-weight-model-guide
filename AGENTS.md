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
