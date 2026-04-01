# ML Fundamentals — 대학 복습 + 시험 포인트

> 대학에서 배운 ML/DL 개념을 시험에 나오는 수준으로 복습한다.
> GCP 서비스는 여기서 다루지 않는다. 순수 ML 이론만.

---

## 1. ML 모델 학습이란?

```
ML 학습 = 데이터에서 패턴을 찾아 파라미터(weight)에 저장하는 과정

구체적으로:
  1. 모델이 예측을 한다
  2. 정답과 비교해서 오차(Loss)를 계산한다
  3. 오차를 줄이는 방향으로 파라미터를 조금 조정한다 (Gradient Descent)
  4. 1~3을 수천~수백만 번 반복한다
```

**핵심 용어:**
- **Epoch:** 전체 학습 데이터를 한 번 다 도는 것
- **Batch:** 한 번에 처리하는 데이터 묶음 (메모리 한계 때문)
- **Batch size:** 한 배치에 들어가는 데이터 수 (32, 64, 128 등)
- **Loss:** 모델 예측과 정답 사이의 오차. 낮을수록 좋음
- **Gradient:** "파라미터를 어느 방향으로 바꿔야 loss가 줄어드나" → 기울기

```
파라미터 업데이트 공식:
  새 파라미터 = 현재 파라미터 - (학습률 × 그래디언트)
```

---

## 2. Underfitting vs Overfitting

### Underfitting (과소적합)

모델이 너무 단순해서 학습 데이터의 패턴조차 못 잡는 상태.

```
증상:
  Training Loss:    높음
  Validation Loss:  높음

그래프:
  Loss
  │    ─ ─ ─ ─ ─ ─ Training loss (내려가지 않음)
  │    ─ ─ ─ ─ ─ ─ Validation loss
  └──────────────────── Epochs
```

**해결:** 모델 복잡도 증가, epoch 증가, learning rate 조정

### Overfitting (과적합)

모델이 학습 데이터를 "암기"해서, 새 데이터에는 일반화 못하는 상태.

```
증상:
  Training Loss:    낮음 (학습 데이터를 외움)
  Validation Loss:  높음 (새 데이터는 못 맞춤)

그래프:
  Loss
  │     ╲                Validation loss (올라감)
  │      ╲──────────────
  │       ╲              Training loss (계속 내려감)
  │        ╲────────────
  └──────────────────── Epochs
                ↑
           여기서 Early Stopping 해야 함
```

**해결:** Regularization, Dropout, Data Augmentation, 학습 데이터 증가

---

## 3. Regularization — Overfitting 방지 도구들

### L2 Regularization (Ridge)

**직관:** "파라미터를 너무 크게 키우지 마라"

```
일반 Loss:  예측 오차만 최소화
L2 Loss:    예측 오차 + λ × Σ(파라미터²)
                              ↑ 파라미터가 크면 패널티
```

효과: 모든 파라미터가 작은 값으로 수렴. 특정 피처에 지나치게 의존 방지.

### L1 Regularization (Lasso)

**직관:** "불필요한 파라미터를 아예 0으로 만들어라"

효과: 중요하지 않은 파라미터가 0이 됨 → **자동 Feature Selection** 효과.

### Dropout

학습 중 무작위로 일부 뉴런을 "끄는" 방법.

```
일반 학습:
  [입력] → [뉴런1][뉴런2][뉴런3][뉴런4] → [출력]

Dropout(rate=0.3):
  [입력] → [뉴런1][ 꺼짐 ][뉴런3][ 꺼짐 ] → [출력]
  매 스텝 다른 뉴런이 꺼짐 → 특정 뉴런에 의존 불가 → 일반화 강제
```

### Early Stopping

Validation Loss가 더 이상 개선되지 않으면 학습을 자동 중단.

---

## 4. Learning Rate (학습률)

```
Loss 공간을 산으로 비유 — 현재 위치에서 산 아래(최솟값)로 내려가는 중

너무 높음:          너무 낮음:          적절:
큰 걸음 → 발산       작은 걸음 → 너무 느림   수렴
  Loss                Loss                  Loss
  │ /\/\/\/\          │\                     │\
  │                   │ \────                │ ──────
  └── Epochs          └── Epochs             └── Epochs
```

**TensorBoard에서 Loss가 진동(oscillation)한다** → 학습률이 너무 높다는 신호.

---

## 5. 모델 타입 선택 — "어떤 데이터에 어떤 모델?"

```
이미지 데이터 → CNN (Convolutional Neural Network)
  공간적 패턴(선, 텍스처, 형태) 학습에 특화

순서가 있는 데이터 (시계열, 텍스트) → RNN / LSTM / GRU
  이전 정보가 다음 예측에 영향을 미치는 경우

표 형식 정형 데이터 → DNN, XGBoost, AutoML Tables
  행×열 구조의 구조화된 데이터

사용자-아이템 관계 → Collaborative Filtering
  "비슷한 사용자가 좋아한 것을 추천"
```

### RNN vs LSTM — 왜 LSTM이 필요한가?

```
RNN의 문제 — Vanishing Gradient:
  시퀀스가 길어질수록 초반 정보가 사라짐

  "옛날 옛적에 ... (100단어) ... 그래서 [?]를 먹었다"
  RNN: [?] 예측 시 "옛날 옛적에"가 뭐였는지 잊어버림

LSTM 해결:
  Cell State라는 별도 메모리 통로 추가
  → 중요한 정보는 오래 기억, 불필요한 정보는 선택적 폐기
```

| 모델 | 특징 | 사용 시점 |
|------|------|---------|
| RNN | 기본 순환 구조 | 짧은 시퀀스 |
| LSTM | 장기 기억 가능 | 긴 시퀀스, 텍스트 요약 |
| GRU | LSTM보다 간단, 비슷한 성능 | LSTM 대안 |

**시험 포인트:**
- "sequential data", "time series", "daily inventory" → RNN/LSTM
- CNN은 이미지/공간 데이터 → 시계열 묻는 문제에서 CNN은 오답

### Collaborative Filtering (추천 시스템)

```
사용자-영화 행렬:

        영화A  영화B  영화C
사용자1:  ★★★   ★★★    ?
사용자2:  ★★★   ★★★   ★★★

사용자1과 사용자2는 영화 A, B 취향이 비슷
→ 사용자1은 사용자2가 좋아한 영화C도 좋아할 것이다 (? = ★★★)
```

**시험 포인트:** "similar users" + "purchase behavior" → Collaborative Filtering

---

## 6. Loss Function 선택

```
클래스 수 = 2 → Binary Cross-Entropy
  예: 스팸/정상

클래스 수 ≥ 3:
  레이블이 One-hot? → Categorical Cross-Entropy
    예: [1,0,0] = 강아지
  레이블이 Integer? → Sparse Categorical Cross-Entropy
    예: 0 = 강아지, 1 = 고양이
```

**시험 포인트:** driver's license / passport / credit card (3 classes, one-hot) → Categorical Cross-Entropy

---

## 7. 평가 지표 — Precision, Recall, AUC

### Precision vs Recall

```
검색 엔진 비유:

검색어: "Python 튜토리얼"
결과: 10개 문서 반환

Precision = 반환된 10개 중 실제 관련 있는 것 비율
            "내가 보여준 것 중 맞는 비율"

Recall = 전체 관련 문서 100개 중 내가 찾은 비율
         "찾아야 할 것 중 실제로 찾은 비율"

공식:
  Precision = TP / (TP + FP)  ← 틀린 양성 예측 최소화
  Recall    = TP / (TP + FN)  ← 놓친 양성 최소화
```

### Softmax Threshold와의 관계

```
threshold 높임 (예: 0.5 → 0.8):
  "더 확실할 때만 양성이라고 하겠다"
  → FP 감소 → Precision ↑
  → FN 증가 → Recall ↓

threshold 낮춤 (예: 0.5 → 0.2):
  → Precision ↓, Recall ↑
```

**시험 포인트:** "increase precision" → threshold 올림 → recall 감소

### 언제 Precision이 중요하고 언제 Recall이 중요한가?

| 상황 | 중요 지표 | 이유 |
|------|----------|------|
| 암 진단 | Recall | 놓치면 사망 위험 |
| 사기 탐지 | Recall | 놓치면 금전 손실 |
| 스팸 필터 | Precision | 정상 메일 차단 = 사용자 불만 |
| 콘텐츠 추천 | Precision | 나쁜 추천 = 신뢰 하락 |

### AUC ROC vs AUC PR — 불균형 데이터에서의 핵심 구분

```
사기 탐지: 사기 1%, 정상 99%

"항상 정상"으로 예측하면:
  Accuracy = 99% (쓸모없지만 높음)
  AUC ROC = TN(99,000)이 너무 많아 곡선이 좌상단으로 올라감 → 과대평가
  AUC PR = TN을 사용하지 않음 → 소수 클래스 성능을 정직하게 평가

결론:
  클래스 균형 → AUC ROC로 충분
  클래스 불균형 + 소수 클래스가 중요 → AUC PR
```

**시험 포인트:** fraud detection + imbalanced → AUC PR (AUC ROC 아님)

---

## 8. Class Imbalance (클래스 불균형)

```
상황: 불량품 탐지 — 정상 99%, 불량 1%
증상: 모델이 수렴하지 않거나, 항상 "정상"으로만 예측
```

### Downsampling + Upweighting

```
원본: [정상 99,000개] [불량 1,000개]
         ↓ Downsampling (다수 클래스 줄이기)
      [정상 9,000개] [불량 1,000개]
         ↓ Upweighting (줄인 만큼 손실 가중치 보상)
      정상 샘플의 loss에 가중치 적용
      → 원래 분포의 통계적 특성 유지하면서 학습 안정화
```

### Oversampling

```
소수 클래스(불량) 데이터를 복제해서 늘림
예: 불량 1,000개 → 10배 복제 → 10,000개

Random Forest + fraud detection → Oversample 10x가 정답인 경우도 있음
(Downsampling + Upweighting과 상황에 따라 다름)
```

**시험 포인트:**
- 클래스 1% 미만 + 수렴 안 됨 → Downsampling + Upweighting
- Random forest + 1% fraud → Oversample 10x

---

## 9. Feature Engineering

### Feature Normalization (정규화)

```
피처 범위가 다르면 Gradient Descent가 비효율적:

  나이: 0~100
  연봉: 0~100,000,000
  → 연봉 방향의 gradient가 나이보다 백만 배 큼
  → 최적화 경로가 한쪽으로 쏠림 → 수렴 느리거나 불안정

해결:
  Min-Max: (x - min) / (max - min) → [0, 1]
  Z-score: (x - mean) / std       → 평균 0, 표준편차 1
```

**시험 포인트:** gradient convergence issues + different ranges → normalization

### Feature Crosses (피처 교차)

두 개 이상의 피처를 결합해서 상호작용(interaction) 패턴을 학습.

```
단일 피처:  위도=37.5, 차종=SUV
  → 모델이 "서울에서 SUV가 잘 팔린다"를 학습 못함 (각각 독립)

Feature Cross:  binned_lat × binned_lon × one-hot_car_type
  → "서울(위도37×경도127)이면서 SUV일 때" 패턴을 직접 인코딩
```

**시험 포인트:** 도시별 제품 유형별 패턴 → binned lat × binned lon × one-hot category

---

## 10. 데이터 분할 & Data Leakage

### 기본 분할

```
전체 데이터
├── Training set (70~80%):   모델 학습
├── Validation set (10~15%): HPT, Early Stopping 기준
└── Test set (10~15%):       최종 성능 (학습 과정에서 절대 안 씀)
```

### Data Leakage — "시험지를 미리 본 것"

학습 데이터에 서빙 시점에는 알 수 없는 미래 정보가 포함된 것.

**유형 1 — Time-series Leakage:**
```
시계열 데이터를 랜덤으로 분할하면:
  Train에 12월 데이터, Test에 3월 데이터 포함 가능
  → 모델이 "미래를 보고" 과거를 예측 → 인위적 고성능

올바른 분할:
  [──── Training ────][gap][─ Validation ─][gap][─ Test ─]
  과거 ────────────────────────────────────────→ 미래

  gap 이유: 예측 기간(horizon)만큼의 간격이 없으면
  Training 마지막 날이 Validation 첫 날을 직접 예측 → Leakage
```

**유형 2 — Author/Entity-level Leakage:**
```
NLP: 같은 저자의 기사가 train에도 test에도 있으면
→ 모델이 글 내용 대신 저자의 문체를 외움 → 일반화 실패

해결: 저자 단위로 분할 (한 저자의 모든 기사가 하나의 subset에만)
```

**Leakage 경보 신호:** 최소 노력으로 99% AUC 달성 → data leakage 의심
**해결:** Nested Cross-Validation

```
일반 K-fold (leakage 가능):
  같은 데이터로 HPT + 최종 평가 → 낙관적 추정

Nested K-fold:
  외부 loop: 최종 성능 평가
  내부 loop: 외부의 Train 내에서만 HPT
  → 완전한 분리 보장
```

---

## 11. Transfer Learning (전이학습)

```
비유:
  처음부터 배우기 vs 이미 영어 잘하는 사람이 스페인어 배우기
  → 언어 구조를 이미 알기 때문에 훨씬 빠름

동작:
  Pre-trained 모델 (예: ResNet, BERT)
    ├── 초기 레이어: 일반 패턴 학습 (선, 색상, 텍스처) → Freeze
    └── 마지막 레이어: 새 태스크용으로 교체 → Fine-tuning
```

**언제 쓰나:** 데이터가 적을 때, 비슷한 도메인의 pre-trained 모델이 있을 때

---

## 12. DNN Capacity 검증 — Useful Overfitting

```
"이 모델이 태스크를 학습할 만큼 충분한 파라미터를 가지고 있는가?"

방법:
  1. 정규화(Dropout, L2 등) 모두 제거
  2. 소량 데이터 (예: 100개)로 학습
  3. Training Loss ≈ 0 인가?
     YES → 파라미터 충분 (소량은 암기 가능)
     NO  → 모델 너무 단순 → 레이어/노드 수 늘려야 함
```

**NaN Loss는 용량 문제가 아님:**
- 너무 큰 입력값, 폭발적 Gradient → 수치 불안정
- 모델 파라미터 수와 무관

---

## 13. ML을 쓰지 말아야 할 때

```
예: 셔틀 경로 최적화
  사용자가 미리 어느 정류장에서 탈지 확정함
  → 예측 불필요 → 고전 라우팅 알고리즘이 정답

원칙: 입력이 이미 확정 + 고전 알고리즘으로 풀 수 있으면 ML은 과잉
비유: sort() 있는데 ML로 정렬 학습시키는 꼴
```
