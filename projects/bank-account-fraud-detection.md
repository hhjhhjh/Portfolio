# 은행계좌 개설 사기 탐지

> 사기 비율 약 1.1%의 은행계좌 개설 데이터에서 손실함수와 신경망 구조를 비교하고, 시간 순서에 따른 평가와 오류·예측 근거 분석을 수행한 개인 연구입니다.

- 형태: 개인 심층학습 연구이며, 데이터 처리부터 모델 구현·실험·평가·예측 근거 분석까지 직접 수행했습니다.
- 기술: Python, PyTorch, pandas, scikit-learn, FT-Transformer, Captum Integrated Gradients를 사용했습니다.
- 원본 저장소: [bank-account-fraud-detection](https://github.com/hhjhhjh/bank-account-fraud-detection)에서 코드와 실험 결과를 확인할 수 있습니다.

## 문제와 목표

은행계좌 개설 사기를 탐지할 때는 사기 누락과 정상 신청의 오탐을 함께 고려해야 합니다. 사기가 드문 데이터에서는 정상으로만 판정해도 정확도가 높아지므로, 정확도만으로 모델을 선택하지 않았습니다.

BAF Base는 실제 은행계좌 개설 자료를 바탕으로 생성한 합성 데이터입니다. 100만 건 중 사기 11,029건인 데이터에서 손실함수·신경망 구조·오버샘플링의 효과를 비교하고, 정상 신청의 오탐을 제한했을 때 얼마나 많은 사기를 탐지하는지 평가했습니다.

## 직접 기여

### 시간 분할과 전처리

월 0~5의 794,989건을 Train, 월 6의 108,168건을 Validation, 월 7의 96,843건을 Test로 분리했습니다. 정답과 월 정보는 입력에서 제외하고, 결측치 대치와 표준화 기준은 Train에서만 학습했습니다. 결측 표시·이진형·원핫 열은 0/1을 유지해 전처리 후 입력 특성 57개를 구성했습니다.

### 모델 구현과 비교 실험

PyTorch로 기본 MLP, Residual MLP와 FT-Transformer를 구현했습니다. 기본 이진 교차 엔트로피(BCE), 클래스 가중치를 적용한 Weighted BCE, Focal Loss와 Random Oversampling을 조합해 여섯 방법을 비교했습니다. 오버샘플링은 Train에만 적용했습니다.

공통 학습률 0.001의 비교와 모델별 학습률 선정 후 비교를 구분했습니다. 각 방법의 학습률 후보 세 개를 시드 42의 Validation Average Precision으로 비교하고, 선정값을 고정한 뒤 시드 42·43·44로 반복했습니다. Test에 접근하기 전에 체크포인트와 판정 임계값을 고정해 최종 평가 코드가 Test에서 설정을 다시 선택하지 않도록 했습니다.

### 오류와 예측 근거 분석

Captum Integrated Gradients로 최종 FT-Transformer의 예측을 설명했습니다. Integrated Gradients는 기준 입력과 비교해 각 입력 특성이 모델 점수에 얼마나 기여했는지 계산하는 방법입니다.

전체 Test의 원본 특성 분포를 판정 유형별로 비교하고, 사기 탐지·사기 누락·정상 오탐·정상 판정의 예측 근거를 중복 제외 658건에서 분석했습니다. 원핫 열과 결측 표시 열의 기여도를 원래 특성별로 합산했으며, 표본 구성과 기준 입력을 바꿨을 때 중요도가 얼마나 달라지는지도 확인했습니다.

## 결과와 검증

다음은 선정 학습률을 고정한 뒤 Test 96,843건에서 평가한 결과입니다. 수치는 시드 42·43·44의 평균이며, ±는 표본 표준편차입니다. Average Precision은 정밀도와 재현율의 관계를 요약하는 순위 지표입니다.

| 모델·학습 방법 | Test Average Precision | Test ROC-AUC 평균 |
|---|---:|---:|
| MLP · BCE | 0.191077 ± 0.003840 | 0.885968 |
| MLP · Weighted BCE | 0.196091 ± 0.002881 | 0.883693 |
| MLP · Focal Loss | 0.190024 ± 0.001303 | 0.882855 |
| Residual MLP · Weighted BCE | 0.194352 ± 0.001555 | 0.883818 |
| MLP · BCE · Random Oversampling | 0.196102 ± 0.003252 | 0.886855 |
| FT-Transformer · Weighted BCE | **0.218933 ± 0.001821** | **0.898054** |

Validation에서 선정한 FT-Transformer가 Test에서도 비교한 여섯 방법 중 가장 높은 평균 Average Precision과 ROC-AUC를 기록했습니다. ROC-AUC는 판정 임계값을 바꾸며 사기 탐지율과 정상 오탐률의 관계를 요약한 순위 지표입니다.

운영 임계값은 정상 신청의 오탐률(FPR)을 기준으로 Validation에서 정하고 Test에 그대로 적용했습니다. 아래 수치는 FT-Transformer의 세 시드 평균이며, Validation의 상한과 실제 Test 오탐률을 구분했습니다.

| Validation 오탐률 상한 | 실제 Test 오탐률 | Test 사기 탐지율 | Test 정밀도 |
|---|---:|---:|---:|
| 1% | 0.825% | 24.463% | 30.735% |
| 5% | 4.069% | 52.918% | 16.301% |

낮은 오탐률에서는 사기를 많이 놓치는 한계가 남았습니다. 다른 모델은 실제 Test 오탐률도 달랐으므로 사기 탐지율만으로 모델의 우열을 판단하지 않았습니다.

추가로 저장된 Validation 예측값에서 오탐률 상한 1~5%를 비교해 추가 사기 한 건을 탐지할 때 늘어나는 정상 오탐을 분석했습니다. 오류 비용의 비율에 따라 적절한 임계값이 달라짐을 확인했으며, 이 분석으로 기존 Test 임계값이나 최종 성능을 변경하지 않았습니다.

## 제약과 해석 범위

합성 데이터의 한 Test 월과 세 시드, 제한된 학습률·학습 횟수에 따른 결과입니다. 학습률 선정에 사용한 시드가 반복 결과에도 포함됐으며, 모델별 전체 튜닝 비용이 완전히 같지는 않습니다. 신경망 비교가 연구 범위이므로 트리 계열 모델보다 우수하다고 주장하지 않습니다.

FT-Transformer는 공통 전처리 입력을 유지하기 위해 원핫 열도 각각 수치 토큰으로 처리했습니다. 원 논문의 모든 설계와 최적화 조건을 그대로 재현한 구현으로 해석하지 않습니다.

예측 근거는 모델이 사용한 관측 패턴을 설명합니다. 실제 사기의 인과적 원인을 규명하거나 실제 금융 서비스의 손실 절감을 검증한 결과로 해석하지 않습니다.

## 관련 자료

- [최종 연구 보고서](https://github.com/hhjhhjh/bank-account-fraud-detection/blob/main/docs/final-report.md)에서 연구 설계와 결과 해석을 확인할 수 있습니다.
- [Test 집계 CSV](https://github.com/hhjhhjh/bank-account-fraud-detection/blob/main/results/reference/final-test/test_summary.csv)에서 모델별 평균·편차와 오탐률·탐지율을 확인할 수 있습니다.
- [오류·예측 근거 보고서](https://github.com/hhjhhjh/bank-account-fraud-detection/blob/main/results/reference/final-analysis/report.md)에서 판정 유형별 특성과 설명의 민감도 분석을 확인할 수 있습니다.
- [Validation 임계값 분석](https://github.com/hhjhhjh/bank-account-fraud-detection/blob/main/results/reference/threshold-sensitivity/report.md)에서 추가 탐지와 정상 오탐의 관계를 확인할 수 있습니다.
- [모델 구현](https://github.com/hhjhhjh/bank-account-fraud-detection/blob/main/src/baf/models.py)과 [FT-Transformer 구현](https://github.com/hhjhhjh/bank-account-fraud-detection/blob/main/src/baf/ft_transformer.py)에서 직접 작성한 신경망 코드를 확인할 수 있습니다.

[포트폴리오로 돌아가기](../README.md)
