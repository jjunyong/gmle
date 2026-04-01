# 분산 학습 (Distributed Training)

## 왜 분산 학습이 필요한가?

대형 모델을 단일 GPU로 학습하면:

```
문제 1 — 메모리 부족:
  모델 파라미터 + 학습 데이터 배치 + 그래디언트
  = 단일 GPU VRAM (예: 40GB)에 다 안 들어감

문제 2 — 학습 시간:
  GPT-3 같은 모델을 단일 GPU로 학습하면 수십 년 걸림
  → 수백 개의 GPU를 병렬로 써야 현실적
```

**분산 학습 = 여러 GPU/머신에 작업을 나눠서 동시에 학습하는 방법**

---

## GPU vs TPU — 언제 무엇을 쓰나?

이게 시험에서 자주 헷갈린다.

### GPU (Graphics Processing Unit)

원래 그래픽 렌더링용으로 만들어진 칩. ML에서도 범용으로 사용.

```
GPU의 특징:
- float32, float64 고정밀 연산 지원
- CUDA 생태계 (PyTorch, TensorFlow 모두 지원)
- 단일 머신 또는 다중 머신 분산 학습
- 범용: 어떤 연산이든 가능
```

### TPU (Tensor Processing Unit)

구글이 ML 전용으로 설계한 칩.

```
TPU의 특징:
- bfloat16 연산에 최적화 (float32보다 정밀도 낮음)
- 행렬 곱셈(Matrix Multiplication)에 특화
- 수 주~수 개월 학습하는 대형 모델에 유리
- Google Cloud에서만 사용 가능
```

### 핵심 선택 기준

```
고정밀 산술 필요? (float32, float64)
    YES → GPU (TPU는 bfloat16이라 정밀도 부족)

수 주~수 개월 장기 학습?
    YES → TPU (대규모 행렬 연산 최적화)

일반적인 ML 학습?
    → GPU (더 범용적)
```

**시험 포인트:** "high-precision arithmetic" → GPU, NOT TPU
**왜?** TPU의 bfloat16은 float32보다 지수부는 같지만 가수부(소수점 아래)가 짧다. 금융 계산처럼 정밀도가 중요한 경우 오차가 발생한다.

---

## TensorFlow 분산 학습 전략 (Strategy)

TensorFlow는 `tf.distribute.Strategy` 라는 추상화 레이어로 분산 학습을 지원한다.
**어떤 Strategy를 선택하느냐 = 어떤 방식으로 GPU들을 조직화하느냐**

### 1. MirroredStrategy — 단일 머신 다중 GPU

```
머신 1대 안에 GPU가 여러 개 있을 때:

  ┌─────────────────────────────────┐
  │           Machine 1             │
  │                                 │
  │  GPU 0    GPU 1    GPU 2    GPU 3│
  │  [모델]   [모델]   [모델]   [모델]│
  │  [배치A]  [배치B]  [배치C]  [배치D]│
  └─────────────────────────────────┘
         ↕ 그래디언트 동기화 (AllReduce)
```

**동작 방식:**
1. 각 GPU가 동일한 모델 복사본을 가짐
2. 배치를 GPU 수로 나눠서 각자 처리
3. 그래디언트를 평균내어 모든 GPU의 모델을 동일하게 업데이트

**사용법:**
```python
strategy = tf.distribute.MirroredStrategy()
with strategy.scope():
    model = build_model()  # 모델을 strategy 안에서 생성
    model.compile(...)
model.fit(dataset, ...)
```

### 2. MultiWorkerMirroredStrategy — 다중 머신 다중 GPU

```
여러 머신에 GPU가 분산되어 있을 때:

  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │  Machine 1   │    │  Machine 2   │    │  Machine 3   │
  │  GPU 0  GPU 1│    │  GPU 0  GPU 1│    │  GPU 0  GPU 1│
  │  [모델] [모델]│    │  [모델] [모델]│    │  [모델] [모델]│
  └──────────────┘    └──────────────┘    └──────────────┘
         ↕                  ↕                  ↕
              네트워크를 통한 그래디언트 동기화
```

**필수 설정 — TF_CONFIG 환경변수:**
```json
{
  "cluster": {
    "worker": ["host1:port", "host2:port", "host3:port"]
  },
  "task": {"type": "worker", "index": 0}
}
```

각 머신마다 자신이 몇 번 worker인지 알아야 하므로 TF_CONFIG를 설정해야 한다.

**Autosharding:** 데이터셋을 worker 수로 자동으로 나눠주는 기능. 각 worker가 다른 데이터를 보도록 보장.

**시험 포인트:** 다중 머신 분산 학습 → MultiWorkerMirroredStrategy + TF_CONFIG

### 3. TPUStrategy — TPU 클러스터

```
TPU 클러스터:

  ┌──────────────────────────────────────┐
  │            TPU Pod                   │
  │                                      │
  │  Core0  Core1  Core2  ...  Core511  │
  │  (TPU는 코어 단위로 구성)             │
  └──────────────────────────────────────┘
```

**사용법:**
```python
resolver = tf.distribute.cluster_resolver.TPUClusterResolver()
tf.config.experimental_connect_to_cluster(resolver)
tf.tpu.experimental.initialize_tpu_system(resolver)

strategy = tf.distribute.TPUStrategy(resolver)
with strategy.scope():
    model = build_model()
```

### Strategy 선택 요약

```
GPU 필요한가?
    단일 머신, GPU 여러 개 → MirroredStrategy
    다중 머신, GPU 여러 개 → MultiWorkerMirroredStrategy + TF_CONFIG

TPU 필요한가?
    → TPUStrategy
    단, 고정밀 연산은 GPU로 돌려야 함
```

---

## 그래디언트(Gradient)란? — 수학 모르는 사람을 위한 설명

ML 학습은 결국 "오차를 줄이는 방향으로 모델 파라미터를 조금씩 조정하는 과정"이다.

```
현재 모델의 오차(Loss)
        │
        │ "어느 방향으로 파라미터를 바꿔야 오차가 줄어?"
        │ → 이게 그래디언트 (기울기)
        ▼
파라미터 업데이트:
  새 파라미터 = 현재 파라미터 - 학습률 × 그래디언트
```

분산 학습에서는 각 GPU가 다른 데이터 배치로 그래디언트를 계산하고, 이를 평균내어(AllReduce) 모두 같은 방향으로 업데이트한다.

---

## Scale Tier — 인프라 스케일 설정

AI Platform에서 학습 잡을 실행할 때 얼마나 큰 인프라를 쓸지 결정하는 설정.

```
BASIC        → 단일 CPU worker (작은 실험용)
BASIC_GPU    → 단일 GPU worker
STANDARD_1   → 여러 worker (중간 규모)
PREMIUM_1    → 많은 worker (대규모)
CUSTOM       → 직접 머신 타입과 수를 지정
```

**핵심:** Scale tier는 **학습 속도(벽시계 시간)** 에만 영향. 모델 정확도와는 무관.

```
Scale tier를 높이면:
  ✅ 같은 에포크를 더 빨리 돌 수 있음
  ❌ 모델 수렴(정확도)에는 영향 없음
  ❌ 하이퍼파라미터 최적값이 바뀌지 않음
```

**시험 포인트:** "minimize training time without compromising accuracy" → Scale tier 변경
- epochs 변경: 정확도에 영향 줌 → 오답
- batch size 변경: 수렴 특성에 영향 줌 → 오답
- Scale tier 변경: 인프라만 바꿈 → 정답

---

## OOM (Out Of Memory) — GPU 메모리 부족

```
GPU VRAM 사용량 = batch_size × (이미지 크기 × 채널 수 + 모델 파라미터 + 그래디언트)
```

ResourceExhaustedError: OOM 발생 시 조치 순서:

```
1순위: Batch size 감소 (64 → 32)
       → 모델 품질에 영향 최소
       → 학습 속도 약간 느려지지만 수렴은 가능

2순위: Mixed precision 사용 (float32 → float16)
       → 메모리 반으로 줄어듦

3순위: Gradient checkpointing
       → 중간 계산값을 저장하지 않고 재계산
       → 메모리 줄어들지만 속도 느려짐

4순위: 이미지 크기 축소
       → 모델 품질에 직접 영향 → 최후 수단
```

**왜 optimizer 변경은 답이 아닌가?**
- SGD, Adam 모두 비슷한 메모리 사용
- Optimizer가 OOM의 원인이 되는 경우는 거의 없음
