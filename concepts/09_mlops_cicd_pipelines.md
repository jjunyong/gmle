# MLOps: CI/CD & 파이프라인 자동화

## MLOps란? — DevOps의 ML 버전

DevOps가 "개발-운영의 경계를 허물어 빠르게 배포하는 문화"라면,
MLOps는 "ML 실험-프로덕션의 경계를 허물어 모델을 빠르게 배포하고 안정적으로 운영하는 문화"다.

```
DevOps 파이프라인:                MLOps 파이프라인:
코드 push                         데이터 변경 or 코드 push
    │                                 │
    ▼                                 ▼
CI: 빌드 + 단위 테스트              CI: 데이터 검증 + 모델 학습
    │                                 │
    ▼                                 ▼
CD: 스테이징 → 프로덕션             CD: 모델 평가 → Endpoint 배포
    │                                 │
    ▼                                 ▼
모니터링 (에러율, 레이턴시)          모니터링 (예측 정확도, 데이터 드리프트)
```

---

## GCP CI/CD 도구 — 백엔드 도구와 대응

| GCP 도구 | 역할 | 백엔드 도구 대응 |
|----------|------|----------------|
| **Cloud Source Repositories** | Git 저장소 | GitHub, GitLab |
| **Cloud Build** | CI/CD 실행 엔진 | GitHub Actions, Jenkins |
| **Artifact Registry** | 아티팩트 저장소 | Docker Hub, ECR |
| **Vertex AI Pipelines** | ML 파이프라인 실행 | (ML 전용) |

---

## Cloud Build — GCP의 GitHub Actions

### 개념

코드 저장소 이벤트(push, PR 등)에 반응해서 자동으로 작업을 실행하는 CI/CD 엔진.

```
Cloud Source Repositories (또는 GitHub)
    │ push to branch
    ▼
Cloud Build trigger 자동 실행
    │
    ├── 단위 테스트 (pytest 등)
    ├── 통합 테스트
    ├── Docker 이미지 빌드 → Artifact Registry
    └── Vertex AI Training Job 실행
            │
            ▼
        모델 평가 → (통과 시) Vertex AI Endpoint 배포
```

**cloudbuild.yaml 예시:**
```yaml
steps:
  # 1단계: 테스트 실행
  - name: 'python:3.10'
    entrypoint: 'python'
    args: ['-m', 'pytest', 'tests/']

  # 2단계: Docker 이미지 빌드
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/trainer:$COMMIT_SHA', '.']

  # 3단계: 학습 Job 실행
  - name: 'gcr.io/cloud-builders/gcloud'
    args: ['ai', 'custom-jobs', 'create', '--region=us-central1', ...]
```

**시험 포인트:** "automate test execution on each push to branch" → Cloud Build + Cloud Source Repositories

### Cloud Build vs Cloud Composer vs Cloud Functions

```
Cloud Functions:
  - 가벼운 이벤트 트리거 (수 초 이내 처리)
  - 실행 시간 9분 제한
  - ML 학습 같은 장시간 작업 불가

Cloud Composer:
  - 관리형 Apache Airflow
  - 복잡한 DAG 워크플로우 (여러 팀, 여러 시스템 연결)
  - 항상 켜져 있어 비용 높음
  - ML 전용 기능 없음

Cloud Build:
  - Git 이벤트 기반 CI/CD
  - 코드 변경 → 자동 빌드/테스트/배포
  - ML CI/CD에 적합 (학습 → 배포 자동화)
```

---

## Scale Tier — 학습 인프라 설정

```
AI Platform Training에서 학습 잡의 규모를 정하는 설정.

BASIC:       단일 CPU worker (실험/프로토타입)
BASIC_GPU:   단일 GPU worker
STANDARD_1:  여러 worker (중규모)
PREMIUM_1:   많은 worker (대규모)
CUSTOM:      직접 머신 타입, 수량 지정
```

**핵심 이해:**
```
Scale tier를 높이면:
  ✅ 같은 epoch를 더 빨리 처리 (병렬화)
  ❌ 모델 수렴 품질 변화 없음
  ❌ 최적 하이퍼파라미터 값 변화 없음

비유:
  10명이 보고서 쓰는 것 vs 1명이 보고서 쓰는 것
  → 빠르게 끝나지만 보고서 내용(품질)은 같음
```

**시험 포인트:** "minimize training time without compromising accuracy" → Scale tier 변경
- epochs 변경 → 정확도에 직접 영향 → 오답
- batch size 변경 → 수렴 특성에 영향 → 오답

---

## Hyperparameter Tuning (HPT) 가속화

### 하이퍼파라미터란?

```
모델이 학습하는 파라미터: 가중치(weights) - 학습이 알아서 조정
엔지니어가 설정하는 파라미터: 하이퍼파라미터 - 우리가 직접 선택

하이퍼파라미터 예시:
  학습률(learning rate): 0.001? 0.01? 0.1?
  배치 크기: 32? 64? 128?
  레이어 수: 3? 5? 10?
  Dropout 비율: 0.1? 0.3? 0.5?
```

### AI Platform HPT 가속화 방법

**방법 1: 탐색 범위 좁히기**
```
Before: learning_rate = [0.0001, 1.0]  ← 너무 넓음
After:  learning_rate = [0.001, 0.1]   ← 경험 기반으로 좁힘

→ 탐색해야 할 공간이 줄어듦 → 같은 시험 횟수로 더 촘촘히 탐색
```

**방법 2: Early Stopping 활성화**
```
각 하이퍼파라미터 조합을 시험할 때:
  - 초반에 성능이 안 좋으면 → 더 학습해도 좋아지지 않음
  - Early stopping으로 해당 시험 조기 종료
  - 더 나은 조합 시험에 시간 투자

early_stopping = True  ← 설정 한 줄로 효과
```

**잘못된 가속화 방법:**
```
❌ 병렬 시험 수 줄이기: 벽시계 시간 오히려 늘어남
❌ Random Search로 교체: Bayesian optimization보다 비효율적
   (Bayesian: 이전 시험 결과를 참고해 다음 시험 위치 결정)
   (Random: 아무 곳이나 무작위로)
```

---

## GCS 이벤트 → 자동 학습 트리거

### 아키텍처

```
새 학습 데이터가 Cloud Storage에 도착
    │ (GCS Object Finalize 이벤트)
    ▼
Pub/Sub Topic에 메시지 발행
    │ (GCS → Pub/Sub 네이티브 통합)
    ▼
Cloud Function 트리거
    │ (Pub/Sub → Cloud Function 네이티브 통합)
    ▼
Kubeflow/Vertex AI Pipelines API 호출
    │
    ▼
학습 파이프라인 시작
```

**왜 이 패턴인가?**
```
이벤트 기반:
  파일 도착 → 즉시 트리거 → 레이턴시 낮음

Polling 기반 (나쁜 패턴):
  App Engine이 5분마다 GCS 체크 → 최대 5분 지연
  → 불필요한 API 호출 비용
  → 즉시 반응 못함
```

**시험 포인트:** "automatically trigger training when data arrives in GCS" → GCS → Pub/Sub → Cloud Function → Kubeflow

---

## Kubeflow Pipelines Experiment Tracking

### 왜 필요한가?

```
데이터 과학 팀이 하루에 여러 실험을 한다:
  실험 1: learning_rate=0.001, dropout=0.3, accuracy=0.87
  실험 2: learning_rate=0.01, dropout=0.3, accuracy=0.89
  실험 3: learning_rate=0.001, dropout=0.5, accuracy=0.85
  ...

이걸 스프레드시트나 Slack으로 관리?
  → 누락, 중복, 비교 어려움
  → Kubeflow Pipelines로 체계적으로 관리
```

### Kubeflow Experiment API 사용

```python
import kfp

client = kfp.Client(host='https://my-kubeflow-endpoint')

# 실험 생성 (논리적 그룹)
experiment = client.create_experiment(name="lr-dropout-study")

# 파이프라인 실행 (실험 하위)
run = client.run_pipeline(
    experiment_id=experiment.id,
    job_name="lr0.001-drop0.3",
    pipeline_package_path="pipeline.yaml",
    params={"learning_rate": 0.001, "dropout": 0.3}
)

# 실험의 모든 run과 메트릭 조회
runs = client.list_runs(experiment_id=experiment.id)
for r in runs.runs:
    print(r.name, r.metrics)
```

**UI에서:** 여러 run의 정확도, 손실을 같은 차트에서 비교 가능.

**시험 포인트:** "track metrics across experiments" + "programmatic API" → Kubeflow Pipelines experiment API

---

## Preprocessing at Prediction Time — 학습/서빙 일관성

### 문제: Training-Serving Skew in Preprocessing

```
학습 시 전처리:
  Dataflow 파이프라인에서 복잡한 피처 계산
  예: 7일 이동평균, 이상치 제거, 정규화

서빙 시 전처리:
  Cloud Functions에서 간단하게 구현
  → 로직이 미묘하게 다를 수 있음
  → 모델이 학습 때와 다른 입력을 받음
```

### 올바른 아키텍처

```
High-throughput Online Prediction with Expensive Preprocessing:

사용자 요청 → Pub/Sub
                  │
                  ▼
             Dataflow  ← 복잡한 전처리 (학습 때와 동일 코드)
                  │
                  ▼
          Vertex AI Endpoint  ← 추론
                  │
                  ▼
          Pub/Sub (결과 아웃바운드)
```

**왜 Cloud Functions 대신 Dataflow인가?**
```
Cloud Functions:
  - 실행 시간 9분 제한
  - 메모리 최대 수 GB
  - computationally expensive 작업 처리 불가

Dataflow:
  - 실행 시간 제한 없음
  - 자동 확장 (수천 worker)
  - high-throughput 처리 가능
  - 배치/스트리밍 동일 코드 → 학습/서빙 일관성
```

---

## AutoML Tables: 시계열 데이터 분할

### 왜 랜덤 분할이 안 되나?

```
시계열 데이터:
  1월 1일: 판매량 100
  1월 2일: 판매량 120
  ...
  12월 30일: 판매량 90
  12월 31일: 판매량 95

랜덤 분할하면:
  Train: [1월1일, 3월5일, 8월12일, 12월30일, ...]
  Test:  [2월3일, 5월7일, ...]

  → Train에 미래 데이터(12월)가 포함됨
  → 모델이 "미래를 본 것처럼" 학습 → 과대평가
```

### 올바른 시계열 분할

```
Timeline:
[──────── Training ────────][gap][── Validation ──][gap][── Test ──]
1월~8월                    1개월  10월~11월          1개월  12월

gap의 역할:
  예측 horizon(예측 기간)만큼의 gap이 필요
  20일 예측 모델이라면 → 적어도 20일 gap

왜 gap이 필요한가?
  gap 없이 train 8/31, validation 9/1 이면:
  8/31 데이터가 9/1을 예측하는 데 쓰임 → 당연히 정확 → Data Leakage
```

---

## Firebase Cloud Messaging (FCM) — 대규모 푸시 알림

### 왜 Pub/Sub per user가 나쁜가?

```
수백만 사용자에게 각자 다른 예측 결과를 알림으로 보내야 함

Pub/Sub Topic per user:
  Topic-user1, Topic-user2, ..., Topic-user1000000
  → 백만 개의 Topic 생성 → 비현실적, 관리 불가

Firebase Cloud Messaging:
  1. 사용자 등록 시: user_id → FCM token 매핑
  2. 예측 완료 시: FCM API에 user_id + 메시지 전달
  3. FCM이 해당 디바이스에 push notification 발송

→ 서버 측 복잡성 없이 수백만 사용자에게 개인화 알림
```

---

## BigQuery SQL 정규화 패턴

### 언제 BigQuery에서 정규화를 해야 하나?

```
상황:
  - Dataflow로 데이터를 전처리하고 BigQuery에 적재
  - 매주 새 학습 데이터가 추가됨
  - Z-score 정규화가 필요

잘못된 접근 — TF Feature Column에서 정규화:
  학습 시: mean=35, std=10 으로 정규화 (학습 데이터 기준)
  서빙 시: mean, std를 다시 계산? → 학습 때와 다를 수 있음 → Skew

올바른 접근 — BigQuery SQL로 정규화:
  SELECT
    (age - AVG(age) OVER()) / STDDEV(age) OVER() as normalized_age
  FROM training_data;

  → 정규화 로직이 BigQuery에 있음
  → 새 데이터 추가 시 SQL 한 번만 실행 → 자동화 쉬움
  → 별도 Dataflow step 불필요 → computation time 최소화
```

---

## PII 3-Bucket Quarantine Pattern

### 왜 3단계가 필요한가?

```
잘못된 패턴 1: 그냥 BigQuery에 쓰고 나중에 스캔
  데이터 → BigQuery ← 스캔 전에 접근 가능!
                  │
                  ▼ DLP 스캔 (나중에)
  → 스캔 전 PII 노출 기간 존재

잘못된 패턴 2: Non-sensitive 버킷에 먼저 쓰고 스캔
  데이터 → [Non-sensitive Bucket] ← 스캔 전에 접근 가능!
                  │
                  ▼ DLP 스캔
  → 마찬가지로 스캔 전 PII 노출

올바른 패턴 — 3-Bucket Quarantine:
  데이터 → [Quarantine Bucket]  ← 아무도 접근 못함
                  │
                  ▼ DLP API 스캔
                  │
          ┌───────┴───────┐
          ▼               ▼
  [Sensitive]      [Non-sensitive]
  (제한 접근)       (일반 접근)
```

**핵심 원칙:** 분류되지 않은 데이터는 접근 불가 상태여야 한다.
