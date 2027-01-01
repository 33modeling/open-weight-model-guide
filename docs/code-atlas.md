# open-weight-model-guide · 코드와 운영 흐름

[README](../README.md) · [SVG](./code-atlas.svg) · [Git `e8f53095f2`](https://github.com/33modeling/open-weight-model-guide/tree/e8f53095f217c4df810d7ab85ab931923a9bae16)

대상 파일 5개 중 5개를 선택했습니다. 실행 기록은 수집하지 않습니다. 경로와 줄 번호를 누르면 분석한 버전으로 이동합니다.

![open-weight-model-guide · 소스에서 확인한 구조](./code-atlas.svg)

## 01 · 데이터가 드나드는 지점

자동으로 식별한 입출력 지점이 없습니다. 아래 자료 경로에서 원본을 확인할 수 있습니다.

## 02 · 주요 호출 순서

[`docs/uncensored-large-models/scripts/common.sh:1`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L1) · 구문 후보

1. [`printf:9`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L9)
2. [`mkdir:25`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L25)
3. [`printf:33`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L33)
4. [`printf:34`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L34)
5. [`printf:35`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L35)
6. [`printf:58`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh#L58)

소스에 나타난 순서입니다. 분기, 중첩 호출, 비동기 처리에 따라 실행 순서는 달라집니다.

## 03 · 변경 영향

파일 사이의 역참조를 찾지 못했습니다. 문자열로 조합하는 경로와 외부 소비자는 별도로 확인해야 합니다.

## 04 · 구성 요소와 경계

[구조도](./code-structure.svg)에서 모듈과 선언 위치를 확인할 수 있습니다.

- [`./`](https://github.com/33modeling/open-weight-model-guide/tree/e8f53095f217c4df810d7ab85ab931923a9bae16) → 포함 [`docs/hardware-matrix.md`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/hardware-matrix.md) · 포함 [`docs/engine-selection.md`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/engine-selection.md) · 포함 [`docs/memory-sizing.md`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/memory-sizing.md)
- [`docs/`](https://github.com/33modeling/open-weight-model-guide/tree/e8f53095f217c4df810d7ab85ab931923a9bae16/docs) → 포함 [`docs/local-inference.md`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/local-inference.md) · 포함 [`docs/coding-matrix.md`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/coding-matrix.md) · 포함 [`docs/training-sizing.md`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/training-sizing.md)
- [`docs/uncensored-large-models/scripts/`](https://github.com/33modeling/open-weight-model-guide/tree/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts) → 포함 [`docs/uncensored-large-models/scripts/common.sh`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/common.sh) · 포함 [`docs/uncensored-large-models/scripts/serve_gguf.sh`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/serve_gguf.sh) · 포함 [`docs/uncensored-large-models/scripts/serve_minimax_m3.sh`](https://github.com/33modeling/open-weight-model-guide/blob/e8f53095f217c4df810d7ab85ab931923a9bae16/docs/uncensored-large-models/scripts/serve_minimax_m3.sh)

## 05 · 다른 저장소와의 연결

검사한 코드·설정과 README에서 표시할 직접 참조를 찾지 못했습니다.

## 06 · 저장 구조와 관계

분석 범위에서 CREATE TABLE 선언을 찾지 못했습니다. 외부 DB나 ORM이 있을 수 있습니다.

## 07 · 빌드와 배포

인식한 빌드·배포 설정이 없습니다. [README](../README.md)에서 수동 절차를 확인하세요.

## 08 · 문서 갱신

소유자 PC의 갱신기가 기본 브랜치의 새 커밋을 확인하고 입력이 달라졌을 때 이 문서와 그림을 다시 만듭니다. 관리 영역을 직접 고치거나 브랜치가 바뀌면 자동 반영을 중단합니다.

## 09 · 테스트 근거

테스트 파일 후보 0개 · 테스트에서 직접 참조한 파일 0개. 이 수치는 실행 통과율이나 코드 커버리지를 나타내지 않습니다.

루트 또는 coverage 폴더에 사용할 수 있는 coverage-summary.json이 없어 줄 커버리지는 미확인입니다.

## 10 · 유지보수 점검

순환 참조 그룹 0개 · 1 KiB 이상 동일 파일 그룹 0개. 정적 참조와 Git 파일 내용을 기준으로 확인했습니다.

지원하는 함수 표본이 없어 길이·분기 지표를 계산하지 않았습니다.
