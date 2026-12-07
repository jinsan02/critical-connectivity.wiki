# Critical Connectivity · 설계와 검증

작은 모델 8개를 잇는 연결 밀도 ρ 가 Grokking 시점을 설명하는지, 구조와 상관없는 임계 밀도가 있는지를 사전등록한 확증 가설 8개로 검정했습니다. 결과: **지지 0** (지지 안 됨 7 · 판정 불가 1), run 525회.

## 모델 구조

<img src="https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/diagrams/01_architecture.png" width="900">

Cross-Model 은 폭 288 · 8층 체인 8개(블록 풀 64M)로 이뤄지고, 한 입력은 Router 가 고른 Top-1 경로 하나만 지납니다(활성 8M). 체인을 건너는 교차 간선은 Adapter(rank 16) 후보 392개 중 ρ 만큼만 켭니다. 같은 블록 · 같은 그래프에서 모든 경로를 동시에 쓰는 B-5 Parallel-Mixing, Router 를 고정한 대조(해시 · 고정 무작위), Dense 단일 모델을 같은 탐색 예산으로 비교했습니다.

## 실험 흐름

<img src="https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/diagrams/02_phases.png" width="900">

판정 기준과 분석 코드는 결과를 보기 전에 태그로 동결했습니다 (`prereg-v1` · `v2` · `v2.1` · `v2.2`). 동결 파일을 고치면 커밋 훅이 `Deviation:` 트레일러와 [변경 기록](https://github.com/jinsan02/critical-connectivity/blob/main/docs/deviation_log.md)을 요구합니다. 마지막 외부 검증(p = 113)은 lockbox 로 남겨 두었다가 P7 에서 한 번 열었습니다.

## 데이터 흐름

<img src="https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/diagrams/03_run_dataflow.png" width="900">

설정 YAML 하나가 run 하나를 정하고(해시 = `config_sha256`), 학습 스크립트가 원장에 1행을 씁니다. 실패한 run 도 남깁니다. 결과 기록(`record`)은 코드와 다른 커밋으로 나누고, 확증 판정은 동결된 `analyze_*.py` 출력만 씁니다.

## 검증 결과

![확증 가설 8개](https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/02_hypotheses.png)

![P(Grokking) 과 ρ](https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/03_density_pgrok.png)

조건당 3회(P2)에서 보인 6 ~ 10% 사이 '문턱' 은 20회씩 다시 잰 P4 에서 사라졌습니다 (H3 ΔAIC −3.50).

![Router 종류별 시점](https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/04_router_slopes.png)

ρ 가 시점을 크게 바꾸는 것은 학습 Router 였습니다 (기울기 −2.00, 고정 무작위 −0.85, 해시 −0.04, B-5 +0.02 · 탐색).

![개입 실험](https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/05_interventions.png)

관찰에서 강했던 Router 분배와 '중요 간선' 은 직접 바꾸자 효과가 없었습니다 (H8 · H5).

![P7 외부 검증](https://raw.githubusercontent.com/jinsan02/critical-connectivity/7898ae986d4f75f9bb56babec0bca6c6b073f002/reports/figures/06_p7_external.png)

p = 113 에서도 방향은 같았지만 크기가 같다고 말할 만큼 정밀하지 않았습니다 (H7).

## 범위와 한계

- 과제는 모듈러 덧셈 하나 (p 97, 외부 검증 113), 파라미터 예산은 64M 하나입니다.
- 학습 설정은 P1 에서 아키텍처마다 Seed 1개로 골랐습니다.
- B-5 는 실행마다 결과가 달라지며 원인 연산은 찾지 않았습니다 (T-015).

## 어디서 확인할 수 있나

| 무엇 | 어디 |
|---|---|
| 최종 종합 (판정 8개 · 탐색 · 한계) | [reports/final/README.md](https://github.com/jinsan02/critical-connectivity/blob/main/reports/final/README.md) |
| 단계별 보고서 | [reports/](https://github.com/jinsan02/critical-connectivity/blob/main/reports/README.md) |
| 사전등록 4판 · 변경 기록 | [docs/](https://github.com/jinsan02/critical-connectivity/blob/main/docs/README.md) |
| 실행 원장 | [experiments/LEDGER.tsv](https://github.com/jinsan02/critical-connectivity/blob/main/experiments/LEDGER.tsv) |
| 그림 다시 그리기 · 구조도 원본 | [reports/figures/](https://github.com/jinsan02/critical-connectivity/blob/main/reports/figures/README.md) |
| 진행 상태 · 결정 기록 | [STATE.md](https://github.com/jinsan02/critical-connectivity/blob/main/STATE.md) |
