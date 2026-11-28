# Critical Connectivity · 설계와 검증

## 데이터 구조

실험 조건과 시드 → 학습 실행 → 실행 원장 → Gate 판정. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["실험 조건과 시드"] --> N1["학습 실행"] --> N2["실행 원장"] --> N3["Gate 판정"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["모듈러 덧셈"] --> N1["조건별 학습"] --> N2["실행 원장"] --> N3["대조군 판정"]
```

데이터 분할과 모델 조건을 고정한 뒤 실행별 결과를 원장에 남깁니다. 양성·음성 대조와 파일럿 결과를 STATE에서 분리해 다음 실험 여부를 판단합니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 데이터 생성 | [scripts/generate_dataset.py](https://github.com/jinsan02/critical-connectivity/blob/1cd5b5814afd2287880e491cfd220bdc63301cf8/scripts/generate_dataset.py) |
| 실험 원장 | [experiments/LEDGER.tsv](https://github.com/jinsan02/critical-connectivity/blob/1cd5b5814afd2287880e491cfd220bdc63301cf8/experiments/LEDGER.tsv) |
| 단계 판정 | [STATE.md](https://github.com/jinsan02/critical-connectivity/blob/1cd5b5814afd2287880e491cfd220bdc63301cf8/STATE.md) |

## 검증 결과와 범위

11월 28일 원장 기준 Gate 2를 통과했습니다. R1 시드 10개 모두에서 Grokking을 관찰했고, P1 파일럿 7종×12회도 마쳤습니다. 임계 연결 밀도 가설은 아직 판정 전입니다.

[기존 상세 문서](https://github.com/jinsan02/critical-connectivity/blob/1cd5b5814afd2287880e491cfd220bdc63301cf8/README.md)

## 결과를 다시 확인하는 방법

실행 원장의 시드별 결과와 STATE의 Gate 판정을 대조합니다. Gate 2 대조군 재현, P1 탐색, 이후 사전등록 검정은 별도 결과로 취급합니다.
