# Privacy & Security in ML

## 왜 ML에서 프라이버시가 특별한가?

일반 백엔드에서도 개인정보 보호는 중요하다.
ML에서는 추가적인 위험이 있다:

```
일반 시스템 위험:
  DB 해킹 → 개인정보 유출

ML 추가 위험:
  학습된 모델 자체에서 학습 데이터가 역추출 가능

예시:
  의료 AI 모델을 학습시킨 후, 모델에 특정 질문을 반복하면
  → "환자 홍길동은 당뇨가 있다"는 정보가 간접 추론될 수 있음
  → 이걸 Membership Inference Attack이라 함
```

---

## Federated Learning (연합학습)

### 개념

**"데이터를 중앙으로 모으지 않고, 모델을 데이터에게 가져간다"**

```
전통적 ML:

  병원A 데이터 ──┐
  병원B 데이터 ──┼──→ [중앙 서버] → 모델 학습
  병원C 데이터 ──┘

  문제: 의료 데이터를 중앙으로 옮기는 것 자체가 법률 위반 (HIPAA 등)

Federated Learning:

  [중앙 서버] ──→ 초기 모델 배포
       │
       ├──→ 병원A: 로컬 데이터로 학습 → gradient만 전송
       ├──→ 병원B: 로컬 데이터로 학습 → gradient만 전송
       └──→ 병원C: 로컬 데이터로 학습 → gradient만 전송
       │
       ↓ gradient 집계 (Aggregation)
  [중앙 서버] → 글로벌 모델 업데이트 → 다시 배포
```

### 언제 쓰나?

- 데이터를 규제상 이동할 수 없는 경우 (의료, 금융, 법률)
- 데이터가 사용자 디바이스에 분산된 경우 (스마트폰 키보드 예측)
- 데이터 프라이버시가 최우선인 경우

### 한계

```
Gradient(기울기)를 공유하는 것도 완전히 안전하지 않다.
  → Gradient Inversion Attack: gradient에서 원본 데이터 복원 가능

→ 따라서 Differential Privacy와 함께 써야 완전한 보호
```

---

## Differential Privacy (차등 프라이버시)

### 직관적 이해

```
질문: "이 집단에서 당뇨 환자 비율이 얼마인가?"
답:   "약 30%입니다"

이 답을 알아도 특정 개인 홍길동이 당뇨인지는 알 수 없어야 함.
→ 이것이 Differential Privacy의 목표

구현 방법: 학습 중에 통계적 노이즈(랜덤 값)를 추가

일반 학습:         DP 학습:
실제 gradient     실제 gradient + 노이즈
   └── 모델에 반영       └── 모델에 반영
                          (개인 정보가 노이즈에 희석됨)
```

### ε (Epsilon) 파라미터

```
ε이 작을수록: 강한 프라이버시 보호 (노이즈 많음)
              → 모델 정확도 낮아짐
ε이 클수록:   약한 프라이버시 보호 (노이즈 적음)
              → 모델 정확도 높아짐

트레이드오프:
  Privacy ↑ ↔ Accuracy ↓
```

### TensorFlow Privacy 사용

```python
from tensorflow_privacy.optimizers.dp_optimizer_keras import DPKerasSGDOptimizer

# 일반 optimizer 대신 DP optimizer 사용
optimizer = DPKerasSGDOptimizer(
    l2_norm_clip=1.0,        # gradient 크기 제한
    noise_multiplier=1.1,    # 노이즈 양 (클수록 강한 보호)
    num_microbatches=256
)

model.compile(optimizer=optimizer, loss='sparse_categorical_crossentropy')
```

---

## Federated Learning + Differential Privacy 조합

```
각 기법이 막는 위협:

Federated Learning:
  ✅ 원본 데이터가 중앙 서버로 이동하는 것을 막음
  ❌ Gradient에서 데이터를 역추출하는 것은 막지 못함

Differential Privacy:
  ✅ Gradient/모델에서 개인 정보 역추출을 막음
  ❌ 데이터가 중앙으로 이동하는 것은 막지 못함

둘 다:
  ✅ 데이터 이동 없음 + 모델에서도 개인 정보 추론 불가
  → 완전한 프라이버시 보호
```

**규제된 회사에서의 ML 필수 요소:**
```
Regulated company + sensitive data + ML 개발
    →  1. Differential Privacy (학습 데이터 프라이버시)
        2. Federated Learning  (데이터 분산, 중앙화 없음)
        3. Explainability      (규제 기관에 결정 이유 설명)

시험 포인트: "regulated company" + "sensitive data" → Differential privacy + Federated learning + Explainability
```

---

## Data Leakage (데이터 누출)

### 개념

학습 데이터에 **서빙 시점에는 알 수 없는 정보**가 포함되어 모델이 인위적으로 높은 성능을 보이는 것.

```
마치 시험지를 미리 본 것과 같다:
  시험지를 본 학생: 시험 100점 → 실제 실력이 100점은 아님
  Leakage된 모델: 테스트 97% → 실제 성능은 66%
```

### 유형 1 — Time-series Leakage

```
시나리오: 기온 예측 모델
데이터:   매일의 기온 (1월~12월)

랜덤 분할:
  Train: [3월5일, 7월12일, 11월20일, ...]
  Test:  [3월6일, 7월13일, ...]

  문제: 11월 데이터로 3월을 예측하는 것을 "학습"함
        → 미래 정보가 학습에 사용됨
        → 테스트 97% 달성 (실제로는 66%)

올바른 분할:
  Train: 1월~8월
  Test:  10월~12월 (시간 순서 유지)
```

### 유형 2 — Entity-level Leakage

```
시나리오: 저자의 정치 성향 예측 NLP 모델
          저자 A가 100개의 기사를 썼음

랜덤 기사 분할:
  Train: [저자A의 기사 80개, 저자B의 기사 ...]
  Test:  [저자A의 기사 20개, 저자B의 기사 ...]

  문제: 모델이 "글의 정치적 내용"을 학습하는 게 아니라
        "저자 A의 문체"를 학습함
        → 저자 A의 기사면 항상 맞춤 → 높은 정확도
        → 새 저자 기사는 일반화 실패

올바른 분할: Author-level split
  Train: 저자 A, B, C, D, E, F, G, H (80% 저자)
  Test:  저자 I, J (20% 저자)
```

### Leakage 신호

```
경보 신호:
  ⚠️  최소한의 노력으로 99% AUC 달성
  ⚠️  테스트 성능이 실제보다 훨씬 높음
  ⚠️  특정 피처가 비상식적으로 중요도가 높음

발견 방법:
  → Nested Cross-Validation으로 공정한 평가
  → 피처 중요도 분석 (이 피처가 서빙 시점에 실제로 알 수 있나?)
```

### Nested Cross-Validation

```
일반 K-fold (Leakage 가능):
  전체 데이터 → K-fold
    각 fold: train/test 분리
    같은 데이터로 hyperparameter 탐색 + 최종 평가
    → HPT가 test set을 간접 사용 → 낙관적 추정

Nested K-fold (Leakage 없음):
  외부 loop (N-fold): 최종 성능 평가
    내부 loop (K-fold): 외부 fold의 train 내에서만 HPT
    → 완전한 분리 보장

  외부 fold 1:
    Train: [fold2, fold3, fold4, fold5]
    Test:  [fold1]
    내부 loop: fold2~5 내에서 K-fold로 HPT
    → fold1은 내부 loop에 전혀 영향 안 줌
```

**시험 포인트:** 99% AUC with minimal effort → data leakage → nested cross-validation

---

## Cloud DLP (Data Loss Prevention)

### 무엇인가?

텍스트, 이미지, 구조화 데이터에서 민감한 정보를 자동으로 감지하고 변환하는 서비스.

```
감지 가능한 정보 유형:
  개인정보: 이름, 주민번호, 전화번호, 이메일
  금융: 신용카드 번호, 계좌번호
  의료: 진단명, 처방
  생체: 지문, 얼굴 (IMAGE_SCANNER)
```

### PII 변환 방법 비교

```
같은 값이 어디서든 동일한 변환 결과? = 참조무결성(Referential Integrity)
  - 사용자 ID 123이 A에서도 B에서도 같은 가명으로 변환되어야 조인 가능

변환 불가 = 완전한 익명화

                 가역성     참조무결성  완전 익명화
Redact(삭제):    불가       ❌ 불가     ✅
Hash(단방향):    불가       ✅ 유지     ✅
Deterministic   가능       ✅ 유지     ❌ (키로 복호화)
Encryption:     (키 있으면)
```

**시험 포인트:**
- 익명화 + 참조무결성 → Key-based Hash (단방향, 복호화 불가)
- Deterministic Encryption은 키가 있으면 복호화 가능 → 완전 익명화 아님
