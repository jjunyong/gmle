# Vertex AI 전체 구조 이해

## Vertex AI가 뭔가? — DevOps 관점에서

ML 엔지니어에게 Vertex AI는 **"ML 전용 쿠버네티스 + CI/CD + 모니터링 플랫폼"** 이라고 보면 된다.

백엔드 개발자가 서비스를 운영하려면 이런 것들이 필요하다:
- 코드 실행 환경 (서버/컨테이너)
- 데이터 저장소 (DB, 스토리지)
- 트래픽 처리 (로드밸런서, API 게이트웨이)
- 파이프라인 자동화 (CI/CD)
- 모니터링 (Grafana, Datadog)

ML 엔지니어도 똑같이 필요하다. 다만 "학습(Training)"이 "빌드"에 해당하고, "모델 서빙"이 "배포된 API"에 해당한다.

```
일반 백엔드 흐름:
코드 작성 → 빌드 → 테스트 → 배포 → API 서빙 → 모니터링

ML 흐름:
데이터 수집 → 전처리 → 학습 → 평가 → 배포 → 추론(Inference) → 모니터링
```

Vertex AI는 이 ML 흐름 전체를 GCP에서 관리해주는 플랫폼이다.

---

## Vertex AI 서비스 지도

```
┌─────────────────────────────────────────────────────────────┐
│                        Vertex AI                            │
│                                                             │
│  ┌───────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │   데이터 준비  │  │     학습     │  │      서빙       │  │
│  │               │  │              │  │                 │  │
│  │ Data Labeling │  │ AutoML       │  │ Endpoints       │  │
│  │ Service       │  │ Custom Train │  │ Batch Predict   │  │
│  │ Feature Store │  │ Workbench    │  │ Model Monitor   │  │
│  └───────────────┘  └──────────────┘  └─────────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │           Vertex AI Pipelines (Kubeflow)            │    │
│  │      위의 모든 단계를 연결하는 오케스트레이터       │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## AutoML vs Custom Training — 언제 무엇을 쓰나?

### AutoML: "노코드 ML"

```
내가 할 일:        데이터 업로드 + 목표 설정
Vertex AI가 할 일: 전처리 → 모델 선택 → 학습 → HPT → 배포
```

**비유:** Heroku나 Vercel처럼 인프라 신경 안 쓰고 코드(여기선 데이터)만 올리면 되는 것.

**언제 쓰나:**
- "without writing code"라는 조건이 붙을 때
- 빠른 프로토타입이 필요할 때
- 데이터는 있는데 ML 엔지니어가 없을 때

| AutoML 종류 | 데이터 타입 | 사용 예 |
|-------------|------------|---------|
| AutoML Vision | 이미지 | 이미지 분류, 객체 감지 |
| AutoML Natural Language | 텍스트 | 감성 분석, 텍스트 분류 |
| AutoML Tables | 테이블(정형) | 가격 예측, 사기 탐지 |
| AutoML Video Intelligence | 동영상 | 동영상 내 객체/이벤트 감지 |

### Custom Training: "직접 짜는 ML"

```
내가 할 일:        모델 코드 + 학습 스크립트 + Docker 이미지 빌드
Vertex AI가 할 일: GPU 할당, 분산 학습, 인프라 관리
```

**비유:** GKE에 내 Docker 이미지를 올려서 실행하는 것과 유사. 코드는 내 것, 인프라는 GCP 것.

**Custom Containers:** 어떤 프레임워크든 Docker로 감싸면 Vertex AI에서 실행 가능.
- PyTorch, TensorFlow, JAX, scikit-learn, 커스텀 라이브러리 모두 OK

**시험 포인트:** "managed service" + "any/multiple frameworks" → Custom Containers

---

## Vertex AI Workbench — 관리형 Jupyter Notebook

데이터 과학자들이 쓰는 **GCP 위에서 돌아가는 Jupyter Notebook**이다.

```
일반 Jupyter:              Vertex AI Workbench:
로컬 컴퓨터에서 실행       GCP에서 실행 (GPU 붙여서)
데이터를 로컬로 다운       BigQuery/GCS에 직접 접근
혼자만 씀                  팀 공유 가능
```

**시험 함정 — Workbench 예약 실행은 프로덕션 부적합:**
- 왜? 실패해도 알림이 없다. 로그 모니터링도 제한적이다.
- Cron job처럼 그냥 실행만 하고 결과를 추적할 방법이 없다.
- 프로덕션 파이프라인 → 반드시 **Vertex AI Pipelines** 써야 한다.

---

## Vertex AI Pipelines — ML용 CI/CD 파이프라인

GitHub Actions나 Jenkins가 "코드 push → 빌드 → 테스트 → 배포"를 자동화하듯,
Vertex AI Pipelines는 "새 데이터 → 전처리 → 학습 → 평가 → 배포"를 자동화한다.

```
Vertex AI Pipelines 흐름:

[새 데이터 도착]
      │
      ▼
[전처리 컴포넌트]  ← Dataflow 등으로 처리
      │
      ▼
[학습 컴포넌트]    ← Custom Training or AutoML
      │
      ▼
[평가 컴포넌트]    ← 정확도 기준 충족?
      │ YES
      ▼
[배포 컴포넌트]    ← Vertex AI Endpoint에 배포
      │
      ▼
[Model Monitoring 시작]
```

**기반 기술:** Kubeflow Pipelines SDK로 파이프라인을 Python 코드로 정의한다.
- 각 단계를 "컴포넌트"라고 부름
- 각 컴포넌트는 독립된 컨테이너로 실행됨 (Docker 컨테이너와 동일한 개념)

**시험 포인트:** ML 파이프라인 자동화 = Vertex AI Pipelines (Cloud Composer 아님)

---

## Vertex AI Feature Store — "ML용 중앙 데이터 캐시"

### 피처(Feature)란?

모델에 입력되는 값들. 예: 사용자 평균 구매 금액, 최근 7일 접속 횟수, 지역 코드 등.

### 피처 스토어가 왜 필요한가?

**문제 1 — 팀간 중복 계산:**
```
팀 A: "사용자 평균 구매 금액" = 최근 30일 평균으로 계산
팀 B: 같은 피처를 최근 90일 평균으로 계산
→ 같은 개념인데 서로 다른 값 → 모델 결과 불일치
```

**문제 2 — Training-Serving Skew:**
```
학습 시:  과거 데이터 배치로 피처 계산 → 학습에 사용
서빙 시:  실시간으로 피처 계산 → 추론에 사용

계산 로직이 조금이라도 다르면
→ 학습 때와 서빙 때 입력값이 달라짐
→ 모델이 예상과 다르게 동작
```

**Feature Store = 피처를 한 곳에서 계산/저장/공유하는 중앙 저장소**

```
Feature Store 구조:

데이터 파이프라인 ──→ ┌──────────────────┐
                      │  Feature Store   │ ──→ 학습 시: 배치로 피처 조회
                      │                  │
                      │ user_avg_spend   │ ──→ 서빙 시: 실시간 피처 조회
                      │ user_click_rate  │         (저지연)
                      │ item_popularity  │
                      └──────────────────┘

둘 다 같은 Store에서 가져오므로 → 항상 동일한 값 보장
```

**시험 포인트:** "low latency" + "scalable" + "minimal maintenance" → Feature Store + Endpoint 자동 확장

---

## Vertex AI Endpoints — 모델을 REST API로

학습된 모델을 HTTP 요청으로 사용할 수 있게 해주는 서빙 레이어다.

```
클라이언트 앱
      │
      │ POST /predict
      │ {"instances": [{"age": 25, "income": 50000}]}
      ▼
Vertex AI Endpoint (로드밸런서 내장)
      │
      ├── 모델 v1 (90% 트래픽)  ← 기존 안정 버전
      └── 모델 v2 (10% 트래픽)  ← 카나리 테스트 중인 새 버전
```

**트래픽 분할:** 여러 모델 버전에 % 단위로 트래픽 라우팅 가능 = 카나리 배포.

### Online Prediction vs Batch Prediction

| | Online Prediction | Batch Prediction |
|--|-------------------|-----------------|
| 요청 방식 | 실시간 HTTP 요청 | 대량 데이터 일괄 처리 |
| 지연시간 | 밀리초 단위 | 수 분~수 시간 |
| 서버 유지 | 항상 켜져 있음 | 필요할 때만 실행 |
| 비용 | 상시 비용 발생 | 실행 시간만 과금 |
| 사용 예 | 실시간 추천, 사기 탐지 | 야간 배치 스코어링 |

---

## Pre-built API — 학습 없이 바로 쓰는 AI

구글이 이미 학습해둔 모델을 API로 제공. 커스텀 데이터 없이 바로 호출 가능.

| API | 기능 | 못 하는 것 |
|-----|------|-----------|
| **Cloud Vision API** | 물체 감지, OCR, 얼굴 감지 (이미지) | 동영상 분석, 커스텀 레이블 |
| **Video Intelligence API** | 동영상 내 물체/장면/부적절 콘텐츠 감지 | 커스텀 카테고리 |
| **Cloud Natural Language API** | 감성 분석, 엔티티 추출, 구문 분석 | 도메인 특화 분류 |
| **Speech-to-Text API** | 음성 → 텍스트 변환 | - |
| **Translation API** | 텍스트 번역 | - |

**선택 기준:**
```
도메인 특화 용어 없음 + 일반적 태스크
    → Pre-built API (빠르고 저렴)

도메인 특화 데이터 + 커스텀 카테고리 필요
    → AutoML (중간 노력)

복잡한 아키텍처 / 특수 학습 로직
    → Custom Training (최대 유연성)
```

---

## Cloud Vision API vs Video Intelligence API vs AutoML — 헷갈리는 조합

```
분석 대상이 동영상인가?
    YES → Video Intelligence API (사전 학습 레이블)
          또는 AutoML Video Intelligence (커스텀 레이블)

    NO (이미지)
        커스텀 카테고리 필요?
            NO  → Cloud Vision API
            YES → AutoML Vision
```

**Cloud Vision API 함정:**
- ❌ 동영상 분석 불가 (정적 이미지 전용)
- ❌ 커스텀 레이블 불가 (사전 학습된 카테고리만)

---

## Vertex AI Data Labeling Service

### 라벨링이 왜 필요한가?

ML 모델은 "정답이 붙은 데이터(labeled data)"로 학습한다. 그런데 원본 데이터에는 정답이 없다.

```
원본 이미지 파일들 (미라벨)
      │
      │  누군가가 직접 보고 "이건 강아지", "이건 바운딩박스 여기"
      ▼
라벨이 붙은 데이터셋
      │
      ▼
모델 학습 가능
```

**Data Labeling Service:** 구글 Cloud가 연결해주는 인간 라벨러(Human Labelers) 서비스.
- 이미지 분류, 바운딩박스(객체 감지), 텍스트 라벨링 지원.

**시험 패턴:** 미라벨 데이터 + 객체 감지 필요 → Data Labeling Service → AutoML Object Detection

---

## Vertex AI Model Monitoring

배포 후에도 모델을 감시해야 한다. 왜?

```
모델은 과거 데이터로 학습됨 (예: 2023년 데이터)
            │
            │ 시간이 지남
            ▼
현실 세계가 변함 (예: 2024년 사용자 행동 패턴 변화)
            │
            ▼
입력 데이터 분포가 달라짐 (Distribution Shift)
            │
            ▼
모델 성능 저하 (정확도 하락)
```

**Model Monitoring 동작 원리:**

```
학습 데이터 분포 (기준선으로 등록)
            │
            │ 통계적 비교 (Jensen-Shannon divergence 등)
            │
실시간 서빙 요청 분포
            │
            ▼
차이가 임계값 초과? → 알림 발송 (이메일, Cloud Logging)
```

**주의 — 스큐 감지 시 자동 재학습이 항상 답은 아님:**
- 원인이 "학습/서빙 간 전처리 로직 차이" → 재학습해도 소용없음, 로직 수정 필요
- 원인이 "데이터 드리프트 (세상이 변함)" → 새 데이터로 재학습 필요

---

## 서비스 선택 요약표

| 상황 | 선택 | 이유 |
|------|------|------|
| 코드 없이 이미지 분류 | AutoML Vision | No-code ML |
| 코드 없이 정형 데이터 예측 | AutoML Tables | No-code ML |
| 어떤 프레임워크든 사용 | Custom Container | 유연성 |
| 모델을 REST API로 서빙 | Vertex AI Endpoint | 관리형 서빙 |
| ML 파이프라인 자동화 | Vertex AI Pipelines | 오케스트레이션 |
| 피처 중앙 관리 + 저지연 조회 | Feature Store | 재사용성, 일관성 |
| 배포 후 성능 감시 | Model Monitoring | 드리프트 감지 |
| 미라벨 데이터 라벨링 | Data Labeling Service | 사람 라벨러 연결 |
