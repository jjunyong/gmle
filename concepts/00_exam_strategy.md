# 시험 전략 — 키워드 & 함정 패턴

## 답 좁히는 키워드

| 키워드 | 정답 방향 |
|--------|----------|
| "minimize cost and maintenance" | Vertex AI 관리형 서비스 |
| "minimize time to train" | AutoML |
| "zero downtime" 만 | 카나리 배포 (Vertex AI 트래픽 분할) |
| "zero downtime" + "optimal user experience" | **Shadow deployment** (로깅만, 서빙 안 함) |
| "PII", "anonymize" | Key-based hash (단방향, 비가역) |
| "low latency" + "scalable" + "minimal maintenance" | Vertex AI Feature Store + Endpoint 자동 확장 |
| "interpretability" | TabNet (Vertex AI Tabular Workflow) |
| "high-precision arithmetic" | **GPU** (TPU 아님) |
| "trains for weeks or months" | TPU |
| "minimizing modifications to the model" | Post-training quantization |
| 소형 이미지 수십만 개 | Filestore + 직렬화 레코드 |
| 모델 자주 업데이트 + 스트리밍 추론 | Dataflow RunInference + WatchFilePattern |
| "gain trust" + 이미지 모델 설명 | Integrated Gradients (Vertex Explainable AI) |
| DNN 파라미터 충분성 검증 | 정규화 없이 학습 → loss ≈ 0 (useful overfitting) |
| 동영상 + 사전 정의 레이블 + 부적절 콘텐츠 | Video Intelligence API |
| 동영상 + 커스텀 카테고리 | AutoML Video Intelligence |
| 시계열 예측 + 빠른 실험 | BigQuery ML ARIMA |
| 미라벨 데이터 + 바운딩 박스 필요 | Cloud Data Labeling Service + AutoML Object Detection |
| Avro 형식 + 빠른 실험 | BigQuery 직접 로드 (변환 불필요) |
| 실시간/스트리밍 + Pub/Sub | Dataflow (서버리스 Apache Beam) |
| 서버리스 + SQL 변환 | BigQuery (PySpark 대체) |
| 클래스 1% 미만 + 모델 수렴 안 됨 | Downsampling + Upweighting |
| 입력이 이미 확정된 최적화 문제 | ML 아님 → 고전 알고리즘 (라우팅 등) |
| "without writing code" + structured data | AutoML Tables |
| "managed service" + "any/multiple frameworks" | Vertex AI Custom Containers |
| retraining에 새 category 추가 시 test set | Extend (replace/keep static 아님) |
| "minimize training time without compromising accuracy" | Scale tier (epochs/batch size 아님) |
| OOM (ResourceExhaustedError) during GPU training | Reduce batch size |
| "automate tests on each push to branch" | Cloud Build + Cloud Source Repositories |
| sequential/time series data | RNN / LSTM |
| "similar users" + "purchase behavior" recommendations | Collaborative filtering |
| multi-class classification (3+ classes, one-hot labels) | Categorical cross-entropy |
| "increase revenue" in Recommendations AI | "Frequently Bought Together" |
| "no domain-specific jargon" + NLP task | Pre-built API (Cloud Natural Language API) |
| streaming PII + unauthorized access prevention | 3-bucket quarantine pattern (DLP) |
| "computationally expensive preprocessing" + high-throughput | Dataflow (not Cloud Functions) |
| time series + AutoML Tables data split | Manual split with time-based gaps |
| "improve serving latency" on CPU without infra change | Recompile TF Serving with CPU optimizations |
| model accuracy degrades gradually post-deployment | Concept drift → retrain + monitoring alert |
| "increase precision" + object detection | Raise softmax threshold → recall decreases |
| codeless ETL + GUI + fully managed | Cloud Data Fusion (Dataflow/Dataprep 아님) |
| sensitive regulated data + ML | Differential privacy + Federated learning + Explainability |
| input-bound (I/O bottleneck) during training | tf.data interleave + prefetch |
| time series + random split → high test / low prod accuracy | Data leakage → time-based split |
| 99% AUC with minimal effort | Data leakage → nested cross-validation |
| same author in train and test (NLP) | Author-level split (entity-level split) |
| BigQuery 데이터 + TF 모델 + batch prediction + minimal overhead | Export model to BigQuery ML |
| "notify millions of users" + per-user prediction | Firebase Cloud Messaging (FCM) |
| "track metrics across experiments" + programmatic API | Kubeflow Pipelines experiment API |
| GCS new file arrives → auto trigger training | GCS → Pub/Sub → Cloud Function → Kubeflow |
| gradient convergence issues + different feature ranges | Feature normalization (representation transformation) |
| city/location × product-type relationship feature | Feature cross: binned lat × binned lon × one-hot |
| fraud detection + imbalanced dataset → best metric | AUC PR (not AUC ROC) |
| slow HPT + speed up without quality loss | Narrow float range + Early stopping=TRUE |
| "classify support calls by product" + minimal dev | AutoML Natural Language |
| video recommendation success metric | 30-day watch time prediction (not clicks/likes) |
| TF Estimator on-prem → GCP, minimal refactor | AI Platform (Vertex AI Training) |
| oversample minority class (random forest + fraud) | Oversample fraudulent transactions 10x |

---

## 자주 나오는 오답 함정

- **GKE + Istio + Seldon** — 특별한 이유 없으면 과잉 엔지니어링
- **Cloud Composer** — ML 전용 파이프라인에는 과잉, 항상 켜져 있어 비용 높음
- **Workbench 예약 실행** — 실험용, 프로덕션 파이프라인으로 부적합 (알림 없음)
- **Deterministic encryption** — 키로 복호화 가능 → 완전 익명화 아님
- **TPU + 고정밀 연산** — TPU는 bfloat16 최적화, float32/64 고정밀에 부적합
- **Canary + "optimal user experience"** — 카나리는 일부 사용자에게 새 모델 노출
- **자동 재학습 트리거** — 스큐의 원인이 전처리 로직 차이면 재학습으로 해결 안 됨
- **모델 크기 비교로 품질 판단** — 크기는 간접 지표, TensorBoard 지표가 더 직접적
- **Clustering = 지연시간 감소** — Clustering은 크기만 줄임, 속도 향상 아님
- **이메일로 PII 전송** — 암호화 첨부파일이라도 권장 안 함
- **Cloud Vision API로 동영상 분석** — 정적 이미지 전용, 동영상에 사용 불가
- **Cloud Vision API로 커스텀 라벨 생성** — 사전 학습 레이블만 지원, 로고 등 커스텀 불가
- **NaN loss = 모델 용량 부족** — NaN은 수치 불안정 문제 (입력/그래디언트), 용량과 무관
- **Pub/Sub topic per user** — 수백만 사용자에게 topic 생성 불가 → Firebase Cloud Messaging
- **Cloud Dataprep = ETL 파이프라인** — Dataprep은 데이터 정제/탐색 도구, 완전한 ETL 파이프라인 아님 → Data Fusion
- **Random split for time series** — 미래 데이터 누출 → 반드시 시간 기반 split
- **optimizer 변경 for OOM** — optimizer는 메모리에 거의 영향 없음 → batch size 감소
- **App Engine polling GCS** — 이벤트 기반(GCS → Pub/Sub → Cloud Function)이 polling보다 효율적
- **TF normalizer_fn for BigQuery data** — 학습 시만 적용, BigQuery 데이터엔 서빙 시 스큐 발생 → BigQuery SQL로 정규화
- **accuracy for imbalanced fraud detection** — 99% 정상 → 항상 "정상" 예측으로 99% 달성 가능 → AUC PR
- **increase max_batch_size to reduce latency** — batch size 크면 latency 증가 (throughput은 증가)

---

## 서비스 선택 판단 트리

### 파이프라인 오케스트레이션
```
ML 파이프라인인가?
  YES → Vertex AI Pipelines (Kubeflow SDK)
  NO  → Cloud Composer (범용 복잡 워크플로우)
            → Cloud Workflows (단순 서비스 연결)
```

### 가속기 선택
```
고정밀 산술(float32/64) 필요?
  YES → GPU
    단일 머신 → MirroredStrategy
    다중 머신 → MultiWorkerMirroredStrategy + TF_CONFIG
  NO + 수 주~수 개월 학습?
    YES → TPU VM + TPUStrategy
```

### 배포 전략
```
"optimal user experience" 언급?
  YES → Shadow deployment (새 모델 결과 로깅만)
  NO  → Canary (Vertex AI 트래픽 분할)
```

### 모델 압축/최적화
```
재학습 없이 수정 최소화?
  YES → Post-training quantization
지연시간보다 크기가 목표?
  → Pruning or Knowledge Distillation
속도 향상이 목표인데 Clustering 선택지에 있음?
  → 오답 (Clustering은 크기만 줄임)
```
