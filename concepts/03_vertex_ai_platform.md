# Vertex AI 플랫폼 — 서비스 총정리

> Vertex AI = ML 전용 쿠버네티스 + CI/CD + 모니터링 플랫폼
> "ML 전체 라이프사이클을 한 곳에서 관리"

---

## 서비스 지도

```
┌────────────────────────────────────────────────────────┐
│                      Vertex AI                         │
│                                                        │
│  데이터 준비           학습               서빙          │
│  ┌──────────┐   ┌──────────────┐   ┌───────────────┐  │
│  │ Data     │   │ AutoML       │   │ Endpoints     │  │
│  │ Labeling │   │ Custom Train │   │ (Online/Batch)│  │
│  │ Feature  │   │ Workbench    │   │ Model Monitor │  │
│  │ Store    │   │ (Notebooks)  │   │               │  │
│  └──────────┘   └──────────────┘   └───────────────┘  │
│                                                        │
│  ┌────────────────────────────────────────────────┐    │
│  │         Vertex AI Pipelines (Kubeflow)         │    │
│  │    전체 단계를 연결하는 오케스트레이터          │    │
│  └────────────────────────────────────────────────┘    │
└────────────────────────────────────────────────────────┘
```

---

## AutoML vs Custom Training vs Pre-built API

이 세 가지 선택지는 시험에서 가장 자주 나온다.

```
"이 문제에 코드가 필요한가?"

도메인 특화 용어 없음 + 일반 태스크?
    → Pre-built API (코드 0줄, 즉시 사용)

도메인 특화 데이터 + 커스텀 카테고리?
    → AutoML (코드 최소, 데이터만 올리면 됨)

복잡한 아키텍처 / 특수 학습 로직?
    → Custom Training (코드 직접 작성, Docker 컨테이너)
```

### Pre-built API — 학습 없이 바로 쓰는 AI

| API | 기능 | 못 하는 것 |
|-----|------|-----------|
| Cloud Vision API | 이미지: 물체/얼굴 감지, OCR | 동영상 ❌, 커스텀 레이블 ❌ |
| Video Intelligence API | 동영상: 물체/장면/부적절 콘텐츠 | 커스텀 카테고리 ❌ |
| Cloud Natural Language API | 텍스트: 감성 분석, 엔티티 추출 | 도메인 특화 분류 ❌ |
| Speech-to-Text API | 음성 → 텍스트 | - |

**시험 포인트:** "no domain-specific jargon" + NLP → Cloud Natural Language API

### AutoML

| AutoML 종류 | 데이터 | 사용 예 |
|-------------|-------|---------|
| AutoML Vision | 이미지 | 이미지 분류, 객체 감지 |
| AutoML Natural Language | 텍스트 | 커스텀 감성 분석, 텍스트 분류 |
| AutoML Tables | 테이블(정형) | 가격 예측, 사기 탐지 |
| AutoML Video Intelligence | 동영상 | 커스텀 카테고리 동영상 분류 |

**시험 포인트:** "without writing code" → AutoML

### Custom Training — Custom Containers

어떤 프레임워크든 Docker로 감싸면 Vertex AI에서 실행.

```
Dockerfile:
  FROM pytorch/pytorch:latest
  COPY train.py .
  CMD ["python", "train.py"]

→ PyTorch, TensorFlow, JAX, scikit-learn 뭐든 OK
```

**시험 포인트:** "managed service" + "any/multiple frameworks" → Custom Containers

### 이미지/동영상 분석 — 헷갈리는 조합 정리

```
분석 대상이 동영상인가?
    YES + 사전 정의 레이블 (부적절 콘텐츠 등)
          → Video Intelligence API
    YES + 커스텀 카테고리 (우리 브랜드가 등장하는가?)
          → AutoML Video Intelligence

    NO (이미지)
        사전 정의 레이블로 충분?
            YES → Cloud Vision API
        커스텀 카테고리 필요?
            YES → AutoML Vision

함정:
  ❌ Cloud Vision API로 동영상 분석 → 이미지 전용
  ❌ Cloud Vision API로 커스텀 레이블 → 사전 학습만 지원
```

---

## Vertex AI Workbench — 관리형 Jupyter Notebook

```
일반 Jupyter:              Workbench:
로컬 컴퓨터에서 실행       GCP VM에서 실행 (GPU 가능)
데이터를 로컬로 다운       BigQuery/GCS에 직접 접근
혼자만 씀                  팀 공유 가능
```

**시험 함정:** Workbench 예약 실행은 프로덕션 부적합.
- 실패해도 알림 없음, 로그 모니터링 제한적
- 프로덕션 파이프라인 → 반드시 Vertex AI Pipelines

---

## Vertex AI Feature Store — "ML용 중앙 데이터 캐시"

### 왜 필요한가?

```
문제 1 — 팀간 피처 계산 불일치:
  팀 A: 평균 구매 금액 = 최근 30일 평균
  팀 B: 같은 피처를 90일 평균으로 계산 → 모델 결과 불일치

문제 2 — Training-Serving Skew:
  학습 시: 과거 데이터 배치로 피처 계산
  서빙 시: 실시간으로 피처 계산
  계산 로직 다르면 → 같은 사용자인데 학습/서빙에서 다른 값 입력

Feature Store = 피처를 한 곳에서 계산/저장/공유:
  학습 시 → Feature Store에서 배치 조회
  서빙 시 → Feature Store에서 실시간 조회
  → 항상 동일한 값 보장
```

**시험 포인트:** "low latency" + "scalable" + "minimal maintenance" → Feature Store + Endpoint

---

## Vertex AI Endpoints — 모델을 REST API로

```
클라이언트 앱
      │ POST /predict
      ▼
Vertex AI Endpoint (로드밸런서 내장)
      ├── Model v1 (90% 트래픽)
      └── Model v2 (10% 트래픽)  ← 카나리 배포
```

### Online vs Batch Prediction

| | Online | Batch |
|--|--------|-------|
| 방식 | 실시간 HTTP 요청 | 대량 데이터 일괄 처리 |
| 지연 | 밀리초 | 분~시간 |
| 비용 | 상시 | 실행 시간만 |
| 예시 | 실시간 추천, 사기 탐지 | 야간 배치 스코어링 |

---

## Data Labeling Service — 미라벨 데이터 → 라벨링

```
원본 이미지 (정답 없음) → 인간 라벨러가 보고 분류 → 라벨링된 데이터셋

시험 패턴:
  미라벨 이미지 + 바운딩박스 필요 → Data Labeling Service + AutoML Object Detection
```

---

## Recommendations AI — 추천 모델

```
추천 타입별 비즈니스 목표:

"Frequently Bought Together"
  → 함께 구매되는 상품 추천 → 장바구니 크기 ↑ → Revenue ↑
  시험 포인트: "increase revenue" → Frequently Bought Together

"Other Products You May Like"
  → 관심 있을 법한 상품 → Click-through Rate ↑ → Engagement ↑
```

---

## Firebase Cloud Messaging (FCM) — 대규모 개인화 알림

```
상황: 수백만 사용자에게 각자 다른 예측 결과를 push notification

잘못된 접근: Pub/Sub topic per user → 백만 개 topic = 비현실적

올바른 접근:
  사용자 등록 → FCM token 매핑
  예측 완료 → FCM API로 해당 사용자 디바이스에 push
  → iOS, Android, Web 모두 지원, 수백만 동시 가능

시험 포인트: "notify millions of users" + per-user prediction → FCM
```
