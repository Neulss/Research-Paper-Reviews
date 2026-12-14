
# Estimating Model Performance Under Covariate Shift Without Labels

## 논문 정보

- 저자: Białek, Kivimäki, Kuberski, and Perrakis
- 학회: NeurIPS 2025
- 발제일: 2026.12.03
- [논문 원문](https://arxiv.org/abs/2401.08348)
- [발제 자료 PDF](./presentation.pdf)

## 연구 배경

모델 배포 이후 입력 데이터의 분포가 변화하고 실제 라벨을 즉시 확보하기 어려운 상황에서 기존 분류기의 예측 성능을 추정하는 문제를 다룬다.

## 주요 방법론

Probabilistic Adaptive Performance Estimation (PAPE)

1. 소스와 타깃 데이터를 구분하는 분류기를 학습하여 밀도비를 추정한다.
2. 추정한 밀도비를 가중치로 활용하여 확률 보정 함수를 학습한다.
3. 보정된 예측 확률을 이용하여 타깃 데이터의 Accuracy, F1, AUROC를 추정한다.

## 핵심 결과

- Importance Weighting과 확률 보정을 결합한 성능 추정 방법론을 제안한다.
- 타깃 라벨 없이 고정된 분류기의 성능을 추정할 수 있다.
- 논문의 비교 실험에서 CBPE와 IW를 비롯한 비교 방법들보다 낮은 성능 추정 오차를 보였다.

## 한계

- Covariate Shift 및 지지집합 조건이 필요하다.
- 고차원 특성과 부족한 소스 라벨은 밀도비 및 보정 함수 추정을 어렵게 할 수 있다.
- 다중 클래스 환경과 추정 품질에 대한 표본 복잡도 분석은 추가 연구가 필요하다.

## 발제에서 중점적으로 다룬 내용

- 실제 라벨 없이 모델 성능을 추정해야 하는 필요성
- Importance Weighting과 CBPE의 차이
- 타깃 분포에 적응하는 확률 보정 방법
- 성능 추정 오차에 대한 이론적 및 실험적 결과
