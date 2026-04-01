# 모델 최적화 기법

## 왜 최적화가 필요한가?

학습된 모델이 실제 프로덕션 요구사항을 충족 못하는 경우:

```
문제 상황:
  모바일 기기에서 추론해야 함 → 모델이 너무 크다 (500MB)
  실시간 응답이 필요함 → 추론 시간이 너무 길다 (200ms)
  엣지 디바이스에 올려야 함 → 메모리가 부족하다 (RAM 512MB)

해결:
  모델 크기를 줄이거나 속도를 높이는 최적화 기법 적용
```

---

## Post-training Quantization (학습 후 양자화)

### 개념

```
일반 모델:         양자화된 모델:
파라미터 = float32  파라미터 = int8
(4 bytes/값)       (1 byte/값)
                   → 크기 4배 감소
                   → 연산 속도 향상 (정수 연산이 부동소수점보다 빠름)
```

**"Post-training"의 의미:** 학습이 이미 끝난 모델에 적용. 재학습 불필요.

```
학습 완료 → [float32 모델]
               │
               │ 양자화 변환 (재학습 없음)
               ▼
           [int8 모델]
               │
               ├── 크기: 약 1/4
               └── 정확도: 약간 손실 (보통 무시 가능)
```

**언제 쓰나:**
- "minimizing modifications to the model" 조건이 붙을 때
- 재학습 없이 빠르게 모델을 경량화해야 할 때
- 모바일/엣지 배포가 목표일 때

---

## Pruning (가지치기)

### 개념

```
DNN에는 실제로 거의 쓰이지 않는 파라미터들이 많다.
이 파라미터들을 0으로 만들거나 제거한다.

Before Pruning:        After Pruning:
[뉴런1]─[뉴런A]        [뉴런1]─[뉴런A]
[뉴런2]─[뉴런B]        [뉴런2]
[뉴런3]─[뉴런C]        [뉴런3]─[뉴런C]
[뉴런4]─[뉴런D]                        ← 뉴런B, D 제거
```

**핵심 차이 — Quantization과 비교:**
```
Quantization:  파라미터 값을 압축 (float32 → int8)
Pruning:       파라미터 자체를 제거 (구조 변경)
```

**중요:** Pruning 후에는 **Fine-tuning(재학습)** 이 필요하다.
왜? 파라미터를 제거하면 정확도가 떨어지므로, 남은 파라미터로 다시 학습해야 한다.

---

## Knowledge Distillation (지식 증류)

### 개념

```
Teacher 모델 (크고 정확한 모델)
  │
  │ Teacher의 "소프트 레이블"로 학습
  ▼
Student 모델 (작고 빠른 새 모델)

소프트 레이블이란?
  일반 레이블: [강아지: 1, 고양이: 0, 차: 0]
  소프트 레이블: [강아지: 0.8, 고양이: 0.15, 차: 0.05]
                → Teacher가 "강아지랑 고양이가 좀 비슷해" 라는 지식을 전달
```

**다른 방법들과의 핵심 차이:**
```
Quantization:          기존 모델 → 작아진 기존 모델 (같은 구조)
Pruning:               기존 모델 → 파라미터 줄인 기존 모델 (같은 구조)
Knowledge Distillation: 기존 모델 → 완전히 새 모델 (다른 구조)
```

---

## Weight Clustering (가중치 클러스터링)

### 개념

```
파라미터들을 N개의 그룹으로 묶어서 각 그룹의 대표값(centroid)으로 대체.

Before:        After (4 clusters):
 1.23           1.25  ─┐
 1.24           1.25  ─┤ cluster 1: 대표값 1.25
 1.26           1.25  ─┘
-0.51          -0.50  ─┐
-0.48          -0.50  ─┤ cluster 2: 대표값 -0.50
-0.52          -0.50  ─┘
```

**무엇을 줄이나:** 고유한 파라미터 값의 수 → 파일 압축 효율 증가 → **모델 크기 감소**

**중요한 함정:**
```
Clustering은 크기만 줄임. 추론 속도(Latency)는 줄지 않음!

왜? 실제 연산 시 파라미터 수는 같음.
    단지 같은 값이 많아 파일이 잘 압축될 뿐.

시험 포인트:
  "reduce latency" 목적 → Clustering은 오답
  "reduce model size" 목적 → Clustering 가능
```

---

## 4가지 방법 비교

| 방법 | 재학습 필요? | 새 모델? | 크기 감소 | 속도 향상 |
|------|------------|---------|----------|----------|
| **Post-training Quantization** | ❌ | ❌ | ✅ 4배 | ✅ |
| **Pruning** | ✅ Fine-tuning | ❌ | ✅ | ✅ |
| **Knowledge Distillation** | ✅ (학생 모델 학습) | ✅ 새 모델 | ✅ | ✅ |
| **Weight Clustering** | 선택적 | ❌ | ✅ (압축 의존) | ❌ |

**"minimizing modifications"** → Post-training Quantization (재학습 없음, 기존 모델 그대로 변환)

---

## TensorFlow Serving CPU 최적화

### 문제 상황

```
배포 환경: GKE에서 CPU-only 포드로 TF Serving 실행
문제: 추론 지연시간이 목표치를 초과
제약: 인프라 변경 불가 (GPU 추가, 머신 타입 변경 안 됨)
```

### 해결: CPU-specific 컴파일

```
일반 TF Serving 빌드:
  - 범용 CPU 명령어 사용
  - AVX, AVX2, FMA 같은 고성능 명령어 미사용
  - 왜? 모든 CPU에서 동작해야 하므로

CPU-optimized 빌드:
  - 특정 CPU 아키텍처에 맞게 컴파일
  - AVX2, FMA 등 벡터 연산 명령어 활성화
  - 행렬 연산이 2~4배 빨라질 수 있음

+ GKE에서 minimum CPU platform 지정:
  - 해당 CPU 명령어를 지원하는 노드에만 배포
  - 컴파일한 최적화가 실제로 동작하도록 보장
```

**TF Serving 파라미터 함정:**

```
max_batch_size 증가:
  → 더 많은 요청을 묶어서 한 번에 처리 (Throughput ↑)
  → 하지만 배치가 찰 때까지 기다림 (Latency ↑)
  → 지연시간이 목표라면 ❌

max_enqueued_batches 증가:
  → 큐 크기 증가 → 더 많이 대기 → Latency ↑
  → 지연시간이 목표라면 ❌

tensorflow-model-server-universal:
  → CPU 최적화를 끈 범용 버전 → 성능 오히려 나빠짐 ❌

CPU 최적화 컴파일:
  → 실제 연산 속도 향상 → Latency ↓ ✅
```

**시험 포인트:** "improve latency without changing infrastructure" on CPU → CPU-specific compilation + minimum CPU platform

---

## AutoML Vision Edge — 엣지/모바일 배포

### 문제

클라우드에 API 콜이 불가능한 환경:
- 오프라인 환경 (네트워크 없음)
- 모바일 앱에서 실시간 처리 (레이턴시 < 5ms)
- 엣지 디바이스 (라즈베리파이, NVIDIA Jetson)

### AutoML Vision Edge 모델 타입

```
mobile-low-latency-1:   속도 최우선 (가장 빠름, 정확도 낮음)
mobile-versatile-1:     균형 (속도와 정확도 중간)
mobile-high-accuracy-1: 정확도 최우선 (가장 느림, 정확도 높음)
```

**시험 포인트:** 오프라인/엣지 환경 + 빠른 추론 → AutoML Vision Edge, mobile-low-latency-1
