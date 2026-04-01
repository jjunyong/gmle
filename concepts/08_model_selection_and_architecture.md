# 모델 선택 & 아키텍처

## 문제 유형 → 모델 선택 기준

ML 모델을 선택하는 것은 DB를 선택하는 것과 비슷하다.
"어떤 종류의 데이터를, 어떤 목적으로 처리하나?"를 먼저 정의해야 한다.

```
데이터 유형별 모델 선택:

이미지 데이터
    → CNN (Convolutional Neural Network)

순서가 있는 데이터 (시계열, 텍스트)
    → RNN / LSTM / GRU

표 형식 데이터 (구조화)
    → 선형 회귀, DNN, XGBoost, AutoML Tables

사용자-아이템 관계 (추천)
    → Collaborative Filtering
```

---

## RNN / LSTM / GRU — 순서 있는 데이터

### 왜 순서가 중요한 데이터에 일반 DNN을 못 쓰나?

```
문장: "나는 배가 고파서 밥을 먹었다"

일반 DNN:
  단어들을 순서 상관없이 처리
  → "먹었다 고파서 배가 나는 밥을" 도 같은 결과
  → 문맥(앞뒤 관계)을 잃음

RNN:
  이전 단어의 정보를 다음 단계로 넘김
  → "나는" → "배가" → "고파서" → "밥을" → "먹었다"
  각 단계에서 이전 정보가 현재 처리에 영향
```

### RNN의 한계와 LSTM의 해결

```
RNN의 문제 — Vanishing Gradient:
  시퀀스가 길어질수록 초반 정보가 사라짐

  "옛날 옛적에 ... (100단어 후) ... 그래서 [?]를 먹었다"
  RNN: [?]를 예측할 때 "옛날 옛적에"가 뭐였는지 잊어버림

LSTM 해결:
  "Cell State"라는 별도 메모리 통로를 추가
  → 중요한 정보는 오래 기억, 불필요한 정보는 선택적으로 잊음
```

### RNN 계열 선택 기준

| 모델 | 특징 | 사용 시점 |
|------|------|---------|
| **RNN** | 기본 순환 구조 | 짧은 시퀀스 |
| **LSTM** | Long Short-Term Memory | 긴 시퀀스, 텍스트 요약 |
| **GRU** | LSTM보다 간단하고 빠름 | LSTM 대안, 중간 시퀀스 |

**시험 포인트:**
- "sequential data", "time series", "daily inventory" → RNN/LSTM
- "text summarization" → LSTM
- CNN은 이미지/공간 데이터용, RNN은 시계열/순서 데이터용

---

## Loss Functions — 분류 태스크별

### 이진 분류 vs 다중 분류

```
문제 유형에 따라 Loss Function이 달라진다:

이진 분류 (예: 스팸/정상):
  클래스가 2개 → Binary Cross-Entropy

다중 분류 (예: 강아지/고양이/차):
  클래스가 3개 이상
  레이블이 One-hot? → Categorical Cross-Entropy
  레이블이 정수?    → Sparse Categorical Cross-Entropy
```

### One-hot vs Integer Label

```
One-hot encoding:
  강아지 = [1, 0, 0]
  고양이 = [0, 1, 0]
  자동차 = [0, 0, 1]

Integer label:
  강아지 = 0
  고양이 = 1
  자동차 = 2
```

**Categorical vs Sparse:** 수학적으로 동일한 결과. 레이블 형식만 다름.

| Loss Function | 클래스 수 | 레이블 형식 | 예시 |
|--------------|----------|------------|------|
| **Binary Cross-Entropy** | 2 | 0 or 1 | 스팸/정상 |
| **Categorical Cross-Entropy** | 3+ | One-hot | [1,0,0] |
| **Sparse Categorical Cross-Entropy** | 3+ | Integer | 0, 1, 2 |

**시험 포인트:** driver's license / passport / credit card (3 classes, one-hot) → Categorical Cross-Entropy

---

## Collaborative Filtering — 추천 시스템

### 개념

"나와 비슷한 사람들이 좋아하는 것을 나도 좋아할 것이다"

```
사용자-영화 행렬:

        영화A  영화B  영화C  영화D
사용자1:   ★★★   ★★★   ?     ★★
사용자2:   ★★★   ★★★   ★★★   ?
사용자3:   ?     ★★    ★★★   ★★★

사용자1과 사용자2는 영화A, B에 대해 비슷한 평가
→ 사용자1은 사용자2가 좋아한 영화C도 좋아할 것이다 (? = ★★★ 예측)
```

### 추천 방법 비교

| 방법 | 기반 | "similar users" 사용? |
|------|------|---------------------|
| **Collaborative Filtering** | 사용자/아이템 유사도 | ✅ |
| Content-based Filtering | 아이템 특성 | ❌ |
| Knowledge-based Filtering | 명시적 규칙 | ❌ |

**시험 포인트:** "similar users" + "purchase behavior" → Collaborative Filtering

### Google Recommendations AI

GCP에서 제공하는 e-commerce 추천 서비스.

```
추천 타입별 비즈니스 목표:

"Frequently Bought Together":
  → 함께 구매되는 상품 추천
  → 장바구니 크기 증가 → 매출(Revenue) ↑
  → 시험 포인트: "increase revenue" → Frequently Bought Together

"Other Products You May Like":
  → 관심 있을 법한 상품 추천
  → 클릭률(CTR) 증가 → Engagement ↑

"Recently Viewed":
  → 재방문/재구매 유도
```

---

## Pre-built API vs AutoML vs Custom 선택 기준

### 결정 트리

```
도메인 특화 용어 없음 + 일반적 태스크?
    YES → Pre-built API
    (Cloud Natural Language API, Cloud Vision API 등)
    이유: 코드 최소, 즉시 사용 가능, 추가 학습 불필요

도메인 특화 데이터 있음 + 커스텀 카테고리 필요?
    YES → AutoML
    이유: 코드 없이 커스텀 학습 가능

복잡한 아키텍처 / 특수 학습 로직 / 완전한 제어 필요?
    YES → Custom Model (Vertex AI Training)
```

**구체적 예시:**

| 상황 | 선택 | 이유 |
|------|------|------|
| 일반 텍스트 감성 분석 | Cloud NL API | 도메인 무관, 코드 없음 |
| 우리 회사 제품 카테고리 분류 | AutoML NL | 커스텀 카테고리 |
| 고도화된 커스텀 NLP 모델 | Custom Training | 완전한 제어 |
| 동영상 부적절 콘텐츠 감지 | Video Intelligence API | 사전 학습 레이블로 충분 |
| 우리 브랜드가 동영상에 등장? | AutoML Video | 커스텀 카테고리 |

---

## Precision / Recall — 분류 성능 지표

### 직관적 이해

```
검색 엔진 비유:

검색어: "Python 튜토리얼"
결과: 10개 문서 반환

Precision = 10개 중 실제로 관련 있는 것 몇 개?
            (반환된 것 중 진짜 맞는 것 비율)
            → Precision 높을수록 "쓸모없는 결과"가 적음

Recall = 전체 관련 문서 100개 중 내가 찾은 게 몇 개?
         (찾아야 할 것 중 실제로 찾은 비율)
         → Recall 높을수록 "빠뜨린 결과"가 적음
```

### 공식

```
TP = 진짜 양성 (정확히 맞춤)
FP = 가짜 양성 (틀리게 양성이라 함)
FN = 가짜 음성 (놓친 양성)

Precision = TP / (TP + FP)  → 틀린 양성 예측 최소화
Recall    = TP / (TP + FN)  → 놓친 양성 최소화
```

### Softmax Threshold와의 관계

```
Softmax Threshold = 모델이 "이건 양성이다"라고 판단하는 최소 확률

threshold 높임 (예: 0.5 → 0.8):
  더 확실할 때만 양성 예측
  → FP 감소 → Precision ↑
  → FN 증가 → Recall ↓

threshold 낮춤 (예: 0.5 → 0.2):
  더 느슨하게 양성 예측
  → FP 증가 → Precision ↓
  → FN 감소 → Recall ↑
```

**시험 포인트:** "increase precision" → raise threshold → recall decreases

### 언제 Precision이 중요하고 언제 Recall이 중요한가?

```
Precision 중요 (틀린 경보가 비용이 클 때):
  스팸 필터: 정상 메일을 스팸으로 잘못 분류하면 안 됨
  콘텐츠 추천: 나쁜 추천이 사용자 경험을 해침

Recall 중요 (놓치는 것이 비용이 클 때):
  암 진단: 암인데 정상으로 판단하면 치명적
  사기 탐지: 사기를 놓치면 손해
  보안 이상 감지: 공격을 놓치면 안 됨
```

---

## Feature Crosses (피처 교차)

### 왜 필요한가?

```
상황: 도시별 차량 판매 예측

개별 피처 사용:
  위도 = 37.5 (서울)
  차종 = SUV
  → 모델이 "서울 + SUV"의 특별한 관계를 학습 못함

Feature Cross:
  서울 × SUV = 서울에서의 SUV 판매량
  부산 × SUV = 부산에서의 SUV 판매량
  → 도시별 차종 선호도 패턴을 직접 학습 가능
```

### 구현 방법

```python
# 1. 연속형 → 버킷화 (이산화)
latitude_bins  = pd.cut(latitude, bins=10)   # 10개 구간으로 나눔
longitude_bins = pd.cut(longitude, bins=10)

# 2. 범주형 → One-hot encoding
car_type_ohe = pd.get_dummies(car_type)
#   sedan → [1, 0, 0]
#   suv   → [0, 1, 0]
#   truck → [0, 0, 1]

# 3. Element-wise product로 교차
feature_cross = latitude_bins × longitude_bins × car_type_ohe
```

**왜 단순 연결이 아닌가?**
```
연결: [latitude, longitude, car_type]
     → 각각을 독립적으로 학습
     → "서울 + SUV"의 상호작용 학습 불가

Element-wise product (교차):
     → 두 피처가 동시에 어떤 값일 때의 패턴 학습
     → "서울(위도37)이면서 SUV일 때" 패턴 직접 인코딩
```

**시험 포인트:** 도시별 + 제품 유형별 패턴 → binned lat × binned lon × one-hot category의 element-wise product

---

## OOM (Out Of Memory) 해결

```
GPU VRAM 사용량:
  = batch_size × image_size × channels  ← 입력 데이터
  + 모델 파라미터                        ← 가중치
  + 그래디언트                           ← 역전파용

ResourceExhaustedError: OOM 발생 시 해결 순서:

1순위: Batch size 감소 (64 → 32 → 16)
       모델 품질 영향 최소, 가장 직접적인 해결

2순위: Mixed Precision (float32 → float16)
       메모리 반으로 줄어듦, 최신 GPU에서 잘 동작

3순위: Gradient Checkpointing
       중간 계산값 저장 안 하고 필요 시 재계산
       메모리 줄지만 속도 느려짐

4순위: 이미지 크기 축소
       모델 품질에 직접 영향 → 최후 수단
```

**Optimizer 변경은 왜 답이 아닌가?**
```
SGD 메모리:    파라미터 × 1 (현재 그래디언트만)
Adam 메모리:   파라미터 × 3 (현재 + 1차/2차 모멘트)

Adam이 약간 더 쓰지만 OOM을 해결할 만큼 차이 없음
→ OOM 시 Optimizer 변경은 효과 미미
```
