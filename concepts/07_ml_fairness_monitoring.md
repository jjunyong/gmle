# ML 공정성 & 모니터링

## 왜 배포 후 모니터링이 중요한가?

백엔드 서비스도 배포 후 모니터링(Grafana, Datadog 등)을 한다.
ML 모델은 **특별히 더** 모니터링이 중요하다.

```
일반 코드:          ML 모델:
배포 후 동작 변화   배포 후 성능이 시간이 지나면서 나빠짐
  거의 없음         (세상이 변하기 때문)

왜?
  모델은 과거 데이터로 학습됨
  → 세상(데이터 분포)이 변하면
  → 모델의 가정이 틀려짐
  → 정확도 하락
```

---

## Training-Serving Skew — 학습/서빙 데이터 불일치

### 개념

```
학습 시 입력 분포:          서빙 시 입력 분포:
  나이 평균: 35세              나이 평균: 42세 (6개월 후 사용자 변화)
  구매금액 평균: 5만원         구매금액 평균: 8만원 (물가 상승)

→ 모델이 학습할 때와 다른 종류의 데이터를 받고 있음
→ 모델의 예측이 점점 틀려짐
```

### 두 가지 원인을 구분해야 한다

**원인 1 — Data Drift (데이터 드리프트):**
```
세상 자체가 변함
  예: 코로나로 사용자 구매 패턴이 급변
  해결: 새 데이터로 모델 재학습
```

**원인 2 — 전처리 로직 불일치:**
```
학습 시 전처리:  연령 = (나이 - 평균) / 표준편차  (평균=35, 표준편차=10)
서빙 시 전처리:  연령 = (나이 - 평균) / 표준편차  (평균=38, 표준편차=12) ← 다른 값!

→ 같은 나이여도 모델에 들어가는 값이 다름
→ 재학습해도 해결 안 됨! 전처리 로직을 통일해야 함

시험 포인트:
  스큐 원인 = 전처리 로직 차이 → 자동 재학습으로 해결 안 됨
  스큐 원인 = 데이터 드리프트 → 재학습 필요
```

---

## Vertex AI Model Monitoring

### 동작 원리

```
1단계: 학습 데이터를 기준선(Baseline)으로 등록
       └── BigQuery 테이블 또는 GCS 파일

2단계: 서빙 요청 샘플링 (예: 요청의 10%)

3단계: 두 분포를 통계적으로 비교
       └── Jensen-Shannon Divergence 등 사용

4단계: 임계값 초과 시 알림
       └── 이메일, Cloud Logging, PagerDuty 등
```

**설정 예시:**
```python
monitoring_config = ModelDeploymentMonitoringJob(
    endpoint=endpoint_name,
    model_deployment_monitoring_objective_configs=[
        ModelDeploymentMonitoringObjectiveConfig(
            deployed_model_id=deployed_model_id,
            objective_config=ModelMonitoringObjectiveConfig(
                training_dataset=ModelMonitoringObjectiveConfig.TrainingDataset(
                    bigquery_source=BigQuerySource(input_uri="bq://project.dataset.table")
                ),
                training_prediction_skew_detection_config=...
            )
        )
    ],
    logging_sampling_strategy=SamplingStrategy(
        random_sample_config=SamplingStrategy.RandomSampleConfig(sample_rate=0.1)
    )
)
```

---

## Continuous Evaluation — 지속적 성능 평가

### 개념

배포된 모델의 예측 결과를 실제 정답과 지속적으로 비교하는 프로세스.

```
서빙 요청 → 모델 예측 → [예측값 저장]
                              │
                              │ 나중에 실제 정답을 알게 됨
                              │ (예: 추천 클릭 여부, 실제 판매 여부)
                              ▼
                        성능 지표 계산 (mAP, Accuracy 등)
                              │
                              ▼
                        대시보드 시각화 + 알림
```

**AI Platform Continuous Evaluation:** 여러 모델 버전의 mAP(mean Average Precision)를 시간 경과에 따라 추적.

**시험 포인트:** 다중 모델 버전의 성능을 시간 경과에 따라 비교 → Continuous Evaluation (mAP)

### Test Dataset 관리 규칙

모델이 새 카테고리를 지원하도록 업데이트될 때:

```
상황: 쇼핑몰 이미지 분류 모델이 기존 10개 카테고리 → 15개 카테고리로 확장

Test set 관리:
  ❌ 교체(Replace): 기존 10개 카테고리 평가 누락
  ❌ 유지(Keep Static): 새 5개 카테고리 평가 불가
  ✅ 확장(Extend): 기존 + 새 카테고리 모두 포함

이유:
  Test set은 모델이 담당하는 전체 범위를 반영해야 함
  모델 범위가 넓어지면 Test set도 넓어져야 함
```

---

## ML Fairness (공정성) & Bias (편향)

### Bias란?

모델이 특정 그룹에 대해 **체계적으로** 더 나쁜 예측을 하는 현상.

```
예시:
  대출 승인 모델의 전체 정확도: 85%

  그러나 그룹별로 보면:
    20~40세: 90%
    40~60세: 88%
    60세 이상: 65% ← 이 그룹에만 불리한 예측

  → 모델이 고령자에게 편향되어 있음
```

**왜 발생하나:**
```
1. 학습 데이터 불균형:
   60세 이상 사용자 데이터가 적어 패턴을 못 배움

2. 레이블 자체의 편향:
   과거 대출 승인 데이터가 이미 편향된 결정의 결과

3. 피처 분포 차이:
   특정 그룹에서 피처가 다른 패턴을 보임
```

### Slice Analysis (슬라이스 분석)

편향을 발견하는 방법. 데이터를 속성별로 나눠 그룹별 성능 측정.

```
전체 정확도 85%만 보면 모르는 것을
그룹별로 나눠(슬라이스) 보면 알 수 있음

슬라이스 기준: 나이, 성별, 지역, 인종 등
```

### 편향 해결 방법

```
올바른 접근:
  1. 데이터 수준: 부족한 그룹 데이터 더 수집
  2. 전처리: 그룹별 분포 균일화 (Bucketizing, Oversampling)
  3. 피처 검토: 나이 버킷별로 각 피처의 분포 확인

잘못된 접근:
  ❌ 편향된 피처 제거: 나이와 상관있는 피처 삭제
     → 유용한 정보까지 날림, 성능 하락
  ❌ Calibration Layer (후처리): 증상만 해결, 근본 원인 방치
```

---

## AUC ROC vs AUC PR — 이진 분류 평가 지표

### AUC ROC (Area Under ROC Curve)

```
ROC 곡선:
  y축 = True Positive Rate (진짜 양성을 맞춘 비율)
  x축 = False Positive Rate (진짜 음성을 틀린 비율)

  1.0 │ ←이상적인 모델
      │   ╱
      │  ╱
      │ ╱  ← AUC = 곡선 아래 면적
      │╱       (1에 가까울수록 좋음)
      └──────────── 1.0
```

**문제:** 클래스 불균형이 심하면 True Negative(TN)가 너무 많아서 AUC ROC가 실제보다 높게 보임.

```
사기 탐지 예시:
  정상 99%, 사기 1%
  "항상 정상" 예측하면:
    TN = 99,000 (많음), FP = 0, TP = 0, FN = 1,000
    AUC ROC ≈ 0.5 (그나마 나쁘게 보임)
    하지만 사기를 하나도 못 잡음!
```

### AUC PR (Area Under Precision-Recall Curve)

```
PR 곡선:
  y축 = Precision (양성이라 한 것 중 진짜 양성 비율)
  x축 = Recall (진짜 양성 중 맞게 잡은 비율)

  불균형 데이터에서 True Negative를 사용하지 않음
  → 소수 클래스(사기, 불량품 등) 성능을 정직하게 평가
```

### 언제 무엇을 쓰나

```
클래스가 균형 잡혀 있음 (50:50 등)
    → AUC ROC로 충분

클래스가 불균형 (1:99 등) + 소수 클래스가 중요
    → AUC PR (fraud detection, 의료 진단 등)

Accuracy:
    불균형 시 절대 쓰면 안 됨
    "항상 정상"으로만 예측해도 99% 나옴
```

**시험 포인트:** fraud detection + imbalanced dataset → AUC PR

---

## Vertex Explainable AI (설명 가능한 AI)

### 왜 필요한가?

```
의사: "이 환자의 암 위험도가 85%입니다"
의사: "...왜요?"
모델: (대답 못함)

→ 의료/금융/법률 규제 환경에서는 결정 이유를 설명해야 함
→ 사용자/감사자가 모델을 신뢰할 수 있어야 함
```

### Integrated Gradients — 이미지/표 데이터용

```
동작 원리:
  기준 입력 (빈 이미지) → 실제 입력 (강아지 이미지)
        │                          │
        └──── 사이의 모든 중간 단계에서 그래디언트 계산
                    │
                    ▼
              각 픽셀이 예측에 얼마나 기여했는가?
              (빨간 픽셀 = 강아지 예측에 기여)
              (파란 픽셀 = 예측에 부정적 기여)
```

**시험 포인트:** "gain trust" + 이미지 모델 설명 → Integrated Gradients

### TabNet — 표 형식 데이터 해석가능성

```
특징:
  - 각 예측 단계에서 어떤 피처를 사용했는지 추적
  - 내장 피처 중요도 제공 (별도 설명 도구 불필요)
  - 표 형식 데이터 전용

출력 예시:
  예측: "이 대출자는 연체 위험 고위험"
  설명:
    - 최근 3개월 연체 횟수: 기여도 45%
    - 신용 사용률: 기여도 30%
    - 계좌 개설 기간: 기여도 25%
```

**시험 포인트:** "interpretability" + 표 형식 데이터 → TabNet

---

## Author-Level Data Split (NLP의 특수 주의사항)

### 문제

```
NLP 모델: 정치적 성향을 예측하는 텍스트 분류기
데이터: 여러 저자가 쓴 기사들

잘못된 분할:
  기사 단위 랜덤 분할
  → 저자 A의 기사가 train에도 있고 test에도 있음
  → 모델이 "글 내용"이 아닌 "저자 문체"를 외움
  → test 정확도는 높지만 새 저자에게는 일반화 실패
```

```
올바른 분할: Author-level split

저자 목록: [A, B, C, D, E, F, G, H, I, J]

Train:      저자 A, B, C, D, E, F, G, H (80%)
Validation: 저자 I (10%)
Test:       저자 J (10%)

규칙: 한 저자의 모든 기사가 반드시 하나의 subset에만 포함
```

**일반 원칙:** 데이터에 공유 엔티티(저자, 환자, 사용자)가 있으면 **엔티티 단위로 분할**.

---

## TFDV (TensorFlow Data Validation)

데이터 스키마 검증 및 분포 비교 라이브러리.

```
기능:
  1. 데이터 통계 계산 및 시각화
  2. 학습/서빙 데이터 분포 비교 (Skew 감지)
  3. 스키마 기반 이상값 감지 (null 비율, 범위 벗어남 등)

Model Monitoring vs TFDV:
  Model Monitoring: 완전 관리형, 설정만 하면 됨
  TFDV:            직접 파이프라인 작성, 커스터마이징 가능
```
