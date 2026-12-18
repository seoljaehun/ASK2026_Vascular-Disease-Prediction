# HbA1c Prediction and Influencing Factor Analysis Model Based on Health Survey Data

**건강 설문 데이터 기반의 당화혈색소 예측 및 영향 요인 분석 모델**

ASK 2026 학술발표대회 · 논문집 33권 1호, pp. 489–492  
김예석, 설재훈, 이상준, 권용현, 오준석, 김영균  
**[우수논문상](https://www.manuscriptlink.com/society/kips/conference/ask2026/programBook)**

[Paper](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0042F) · [DOI](https://doi.org/10.3745/PKIPS.y2026m05a.489)

## Overview

국민건강영양조사(KNHANES)의 건강 설문 및 신체 계측 정보를 활용하여 당화혈색소(HbA1c)를 예측하고, 예측에 영향을 미치는 요인을 분석하는 연구이다.

범주형 변수와 연속형 변수가 혼재된 설문 데이터에 **CatBoost Regression**을 적용하고, 당뇨 의사 진단 여부의 포함 여부에 따른 모델 성능을 비교하였다. 또한 설명 가능한 AI(XAI) 기법인 **SHAP**을 활용하여 개별 변수의 예측 기여도와 입력 변수 변화에 따른 예측값의 차이를 분석하였다.

## Problem Statement

당화혈색소는 장기적인 혈당 조절 상태를 나타내는 지표이지만, 실제 수치를 측정하려면 혈액검사가 필요하다. 또한 생활 습관이나 가족력 등 여러 요인이 복합적으로 작용하므로 개별 요인이 예측값에 어떻게 반영되는지 파악하기 어렵다.

본 연구에서는 혈액검사 수치를 입력 변수로 사용하지 않고 설문 및 신체 계측 정보로 HbA1c를 추정하여 초기 혈당 이상군 선별의 가능성을 검토하였다. 설문 데이터의 결측, 범주형 변수 및 HbA1c 분포 불균형을 함께 고려하였다.

## Method

### Data Preprocessing & Feature Engineering

1. 국민건강영양조사 제4–9기(2007–2024년) 데이터를 통합하고 만 19세 이상 성인을 연구 대상으로 선정하였다.
2. 비해당 및 무응답 코드를 문항별 특성에 따라 재부호화하거나 결측 처리하였다.
3. 결측률 60% 이상인 변수를 제외하되, 분석 중요도를 고려해 일부 식습관 변수를 유지하였다.
4. 가족력 유무 및 가족력 점수(0–3점)를 산출하고, AHA Life's Essential 8을 참고하여 식습관, 신체활동, 흡연, 수면 및 신체 계측 관련 파생 변수를 구성하였다.
5. 극단 구간의 표본 부족과 분포 불균형을 고려하여 HbA1c 4.7–7.9% 범위의 데이터를 최종 분석 대상으로 설정하였다.

<p align="center">
  <a href="Image_Data/hba1c-distribution.png"><img src="Image_Data/hba1c-distribution.png" width="720" alt="HbA1c histogram and cumulative distribution before restricting the analysis range"></a><br>
  <sub>HbA1c distribution and cumulative distribution function before range filtering</sub>
</p>

### CatBoost Regression

범주형 변수와 설문 문항 간 상관관계가 높은 데이터의 특성을 고려하여 트리 기반 Gradient Boosting 알고리즘인 CatBoost를 선정하였다. 범주형 변수 처리 기능을 활용하고, 국민건강영양조사의 통합 표본설계 가중치(`wt_tot`)를 학습 시 `sample_weight`로 적용하였다.

<div align="center">

| Model | Diabetes Diagnosis (DE1_dg) | Purpose |
|:---|:---:|:---|
| 1st | Excluded | 진단 여부를 제외한 설문 기반 예측 |
| 2nd | Included | 진단 여부를 반영한 예측 성능 비교 |

</div>

### Explainable AI

SHAP(Shapley Additive exPlanations)을 적용하여 개별 변수의 양·음의 예측 기여도를 분석하였다. 기존 입력값에 대한 Factual Analysis와 일부 입력 변수를 변경한 Counterfactual Simulation을 비교하여 예측값이 어떻게 달라지는지 확인하였다.

## Experiments

### Dataset

질병관리청의 [국민건강영양조사(KNHANES)](https://knhanes.kdca.go.kr/) 데이터를 사용하였다.

<div align="center">

| Item | Description |
|:---|:---:|
| Data Source | KNHANES (2007–2024) |
| Study Population | Adults aged 19+ |
| HbA1c Range | 4.7–7.9% |
| Selected Features | 99 |
| Training / Validation (2007–2022) | 58,262 |
| Test (2023–2024) | 10,989 |
| Total Samples | 69,251 |

</div>

연도별로 학습·검증 데이터와 테스트 데이터를 분리하여 이후 수집된 데이터에 대한 일반화 성능을 평가하였다. 위 데이터 규모는 논문의 최종 분석 기준이다.

### Evaluation Metrics

- **Regression:** 상대오차 ±8% 이내 예측 비율, MARD, MAE, RMSE, R².
- **Screening:** HbA1c 5.7% 이상을 기준으로 Cumulative Gain 및 Lift 분석.
- **Error Analysis:** K-means 기반 허용오차 초과 표본의 오차 패턴 분석.
- **Stability:** 2차 모델의 Bootstrap OOB(Out-of-Bag) 95% 신뢰구간 추정(50회).

## Results

### Prediction Performance

<div align="center">

| Metric | 1st Model | 2nd Model | OOB (95% CI, 2nd) |
|:---|---:|---:|:---:|
| Within ±8% | 75.9% | **77.2%** | — |
| MARD (%) | 5.62 | **5.35** | [5.0154, 5.1011] |
| MAE | 0.32 | **0.30** | [0.2916, 0.2964] |
| RMSE | 0.44 | **0.39** | [0.3963, 0.4066] |
| R² | 0.35 | **0.48** | [0.4682, 0.4907] |

</div>

당뇨 의사 진단 여부를 포함한 2차 모델은 상대오차 ±8% 이내 예측 비율 **77.2%**, MARD **5.35%**를 기록하였다. R²는 0.35에서 0.48로 증가하였다.

1차·2차 모델의 테스트 성능과 2차 모델의 Bootstrap OOB 신뢰구간은 각각 논문 표 1의 보고값이다. ±8% 이내 예측 비율은 회귀 오차 기준이며 질환 진단 정확도를 의미하지 않는다.

### Gain & Lift Analysis

<p align="center">
  <a href="Image_Data/gain-lift-curves.png"><img src="Image_Data/gain-lift-curves.png" width="820" alt="Cumulative gain and lift curves for both CatBoost models"></a><br>
  <sub>Cumulative gain and lift curves of the first and second models</sub>
</p>

예측값이 높은 순서대로 테스트 표본을 정렬하여 혈당 이상군(HbA1c ≥ 5.7%) 선별 성능을 평가하였다. 2차 모델에서 상위 **40%**의 표본을 선택했을 때 실제 혈당 이상군의 **72.7%**가 포함되었다.

### Error Pattern Clustering

2차 모델에서 허용오차를 초과한 표본에 K-means Clustering을 적용하여 실제값, 예측값 및 당뇨 진단 여부에 따른 오차 특성을 비교하였다.

<div align="center">

| Cluster | N | Actual HbA1c (%) | Predicted HbA1c (%) | With Diagnosis |
|:---:|---:|---:|---:|---:|
| 1 | 1,502 | 5.07 | 5.62 | 0 (0%) |
| 2 | 579 | 6.79 | 5.93 | 155 (26.8%) |
| 3 | 411 | 5.82 | 6.65 | 383 (93.2%) |

</div>

실제값에 비해 과대·과소 추정되는 표본군을 구분하고, 진단 여부 및 데이터 분포와 관련된 모델의 오차 특성을 분석하였다.

### SHAP Interpretation

<p align="center">
  <a href="Image_Data/shap-analysis.png"><img src="Image_Data/shap-analysis.png" width="720" alt="SHAP waterfall plots for factual prediction and counterfactual feature changes"></a><br>
  <sub>SHAP waterfall plots: factual prediction (top) and counterfactual simulation (bottom)</sub>
</p>

논문에 제시된 예시에서 나이, 가족력, 허리둘레, BMI 등의 변수는 현재 예측값에 대한 기여도를 나타냈다. 일부 입력 변수의 값을 변경한 시뮬레이션에서는 HbA1c 예측값이 5.89%에서 5.58%로 변하였다.

이 변화는 모델 내부의 입력값 변화에 대한 예측 결과이며, 실제 HbA1c 감소나 인과적 치료 효과를 입증한 결과는 아니다. 본 연구의 모델은 임상 검사를 대체하는 진단 도구가 아닌 연구 목적의 예측 모델이다.

## Repository Structure

```text
ASK2026_Vascular-Disease-Prediction/
├── Catboost Model/
│   ├── 1st(W.O Dx)
│   ├── 1st retrain_
│   └── 2nd
├── Gain/
│   ├── dataset/
│   ├── loss/
│   ├── model/
│   ├── train/
│   ├── utils/
│   ├── Inference.py
│   └── Main.py
├── SHAP/
│   └── Factual & Counterfactual Simulation
├── evaluation/
│   ├── Error Pattern Clustering
│   ├── Roc Curve
│   ├── cofusion matirix
│   └── lift&gain
├── plot/
│   └── CDF
├── Docs
│   └── Feature Engineering & Preprocessing
├── Image_Data/
├── Reference/
│   └── reference.md
└── README.md
```

- `Catboost Model/`: 진단 여부에 따른 두 회귀 모델 및 특성 중요도 기반 1차 모델 재학습 코드.
- `Gain/`: PyTorch 기반 GAIN(Generative Adversarial Imputation Nets) 결측치 복원 모듈. 논문에서 보고된 최종 CatBoost 평가 결과와 별도로 구분한다.
- `SHAP/`: Factual & Counterfactual Simulation 및 SHAP Waterfall Plot 구현.
- `evaluation/`, `plot/`: 오차 군집 분석, ROC, Confusion Matrix, Gain/Lift 및 데이터 분포 시각화 코드.
- `Feature Engineering & Preprocessing`: 데이터 정제 및 파생 변수 생성.

## Publication & Citation

Yeseok Kim, **Jaehun Seol**, Sangjun Lee, Yonghyun Kwon, Junseok Oh, Younggyun Kim. *HbA1c Prediction and Influencing Factor Analysis Model Based on Health Survey Data.* ASK 2026 학술발표대회 논문집, 33(1), 489–492, 2026. [Paper](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0042F)

```bibtex
@inproceedings{kim2026hba1c,
  title     = {HbA1c Prediction and Influencing Factor Analysis Model Based on Health Survey Data},
  author    = {Kim, Yeseok and Seol, Jaehun and Lee, Sangjun and Kwon, Yonghyun and Oh, Junseok and Kim, Younggyun},
  booktitle = {ASK 2026 학술발표대회 논문집},
  volume    = {33},
  number    = {1},
  pages     = {489--492},
  year      = {2026},
  doi       = {10.3745/PKIPS.y2026m05a.489},
  url       = {https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0042F}
}
```

## References

- [Full reference list](Reference/reference.md)
