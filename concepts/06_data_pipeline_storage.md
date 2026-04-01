# 데이터 파이프라인 & 스토리지

## GCP 데이터 서비스가 왜 이렇게 많은가?

백엔드 엔지니어 입장에서 GCP 데이터 서비스들이 처음엔 너무 많아 보인다.
하지만 실제로는 용도가 다르다. "어떤 문제를 해결하는 서비스인가"로 분류하면 명확해진다.

```
문제: 실시간 스트리밍 데이터 처리?   → Dataflow
문제: 기존 Spark 코드 그대로 실행?   → Dataproc
문제: SQL로 대용량 분석?             → BigQuery
문제: GUI로 ETL 파이프라인?          → Cloud Data Fusion
문제: 대용량 파일 고속 I/O?          → Cloud Filestore
문제: 이미지/모델 아티팩트 저장?     → Cloud Storage (GCS)
```

---

## Dataflow — 서버리스 스트리밍/배치 처리

### 무엇인가?

Apache Beam 기반의 **서버리스 데이터 처리 엔진**.
Kafka Streams나 Flink와 비슷한 역할이지만, 인프라 관리가 필요 없다.

```
Dataflow의 위치:

Pub/Sub (데이터 수집)
    │
    ▼
Dataflow (처리/변환)  ← 여기가 Dataflow
    │
    ├── BigQuery (분석용 저장)
    ├── Cloud Storage (원본 저장)
    └── Vertex AI Endpoint (실시간 추론)
```

### 왜 Dataflow를 써야 하는가?

**비교 대상: Cloud Functions**

| | Dataflow | Cloud Functions |
|--|----------|----------------|
| 실행 시간 제한 | 없음 | 9분 |
| 메모리 | 수십 GB | 수 GB |
| 확장성 | 자동 (수천 worker) | 제한적 |
| 적합한 작업 | 대용량, 오래 걸리는 처리 | 가벼운 이벤트 트리거 |

```
computationally expensive preprocessing
    → Cloud Functions: ❌ 시간/메모리 초과 위험
    → Dataflow: ✅ 자동 확장, 시간 제한 없음
```

**시험 포인트:** "computationally expensive preprocessing" + high-throughput → Dataflow

### Dataflow RunInference API

Dataflow 파이프라인 안에서 ML 추론을 실행하는 API.

```
실시간 추론 파이프라인:

Pub/Sub
  │ 실시간 이벤트
  ▼
Dataflow
  │ 전처리
  ▼
RunInference   ← ML 모델 추론 (Vertex AI 호출 없이 로컬에서)
  │ 추론 결과
  ▼
BigQuery / Pub/Sub 아웃바운드
```

### WatchFilePattern — 재배포 없이 모델 업데이트

Dataflow 잡이 실행 중에 Cloud Storage의 모델 파일 변경을 감지하면 자동으로 새 모델 로드.

```
시나리오:
  - Dataflow 잡이 24시간 돌고 있음
  - 새 모델 버전을 gs://bucket/model/에 업로드
  - WatchFilePattern이 변경 감지 → 자동으로 새 모델로 교체
  - Dataflow 잡 재시작 불필요

시험 포인트:
  "모델 자주 업데이트" + "스트리밍 추론" → RunInference + WatchFilePattern
```

---

## Dataproc — 관리형 Spark/Hadoop

### 무엇인가?

기존에 온프레미스에서 Hadoop/Spark를 쓰던 팀이 GCP로 옮길 때 쓰는 서비스.
**기존 PySpark/Scala Spark 코드를 거의 수정 없이** 실행할 수 있다.

```
온프레미스:  Spark 클러스터 직접 관리 (서버 구매, OS 설치, 설정...)
Dataproc:   클러스터 생성 명령 한 줄 → 실행 → 자동 종료
```

**언제 쓰나:** 기존 PySpark 코드가 있고, 이를 그대로 활용해야 할 때.

**왜 서버리스가 아닌가:** 클러스터를 직접 생성/관리해야 한다.

---

## BigQuery — 서버리스 SQL 데이터 웨어하우스

### 무엇인가?

수 TB/PB 규모의 데이터를 SQL로 분석하는 서버리스 서비스.
백엔드의 PostgreSQL/MySQL과 달리 **읽기(분석) 전용으로 최적화**되어 있다.

```
일반 RDB (PostgreSQL):           BigQuery:
- OLTP 최적화 (트랜잭션)          - OLAP 최적화 (분석)
- 행(row) 단위 저장              - 열(column) 단위 저장
- 수천 건 빠른 읽기/쓰기          - 수십억 건 집계 빠름
- 서버 관리 필요                  - 서버리스
```

### BigQuery ML

BigQuery 안에서 SQL로 ML 모델을 학습하고 예측하는 기능.

```sql
-- 모델 학습
CREATE OR REPLACE MODEL my_dataset.my_model
OPTIONS(model_type='linear_reg', input_label_cols=['price'])
AS SELECT * FROM my_dataset.training_data;

-- 예측
SELECT predicted_price
FROM ML.PREDICT(MODEL my_dataset.my_model,
  (SELECT * FROM my_dataset.new_data));
```

**지원 모델:** 선형 회귀, 로지스틱 회귀, XGBoost, DNN, ARIMA, TF SavedModel import 등.

**BigQuery ML TF 모델 import:**
```
AI Platform에서 학습한 TF 모델이 있고
BigQuery에 있는 대용량 데이터로 예측해야 할 때

→ 모델을 BigQuery ML로 가져와서 SQL로 예측
→ 데이터를 BigQuery 밖으로 내보낼 필요 없음 = minimal overhead
```

**시험 포인트:** TF 모델 + BigQuery 데이터 + batch prediction + minimal overhead → BigQuery ML

### BigQuery ARIMA (시계열 예측)

ARIMA = AutoRegressive Integrated Moving Average. 시계열 데이터 예측 모델.

```
사용 사례:
  - 과거 판매량 → 미래 판매량 예측
  - 과거 주가 → 미래 주가 예측
  - 과거 서버 트래픽 → 미래 트래픽 예측

BigQuery ML에서 SQL 한 줄로 학습:
CREATE OR REPLACE MODEL my_model
OPTIONS(model_type='ARIMA_PLUS',
        time_series_timestamp_col='date',
        time_series_data_col='sales')
AS SELECT date, sales FROM historical_data;
```

**시험 포인트:** 시계열 예측 + 빠른 실험 → BigQuery ML ARIMA

---

## Cloud Data Fusion — 코드 없는 ETL 파이프라인

### 무엇인가?

Informatica, Talend 같은 **엔터프라이즈 ETL 도구의 GCP 버전**.
코드 없이 드래그앤드롭 GUI로 데이터 파이프라인을 만든다.

```
GUI에서:
  [Oracle DB] → [변환] → [GCS] → [변환] → [BigQuery]
  각 단계를 아이콘으로 연결하면 됨
```

**vs Dataflow:** Dataflow는 Apache Beam 코드를 작성해야 함. Data Fusion은 코드 불필요.

**시험 포인트:** "codeless ETL" + "GUI" + "fully managed" → Cloud Data Fusion

---

## Cloud Storage (GCS) — 객체 스토리지

ML에서 GCS의 역할:
```
- 학습 데이터 저장
- 모델 아티팩트 저장 (SavedModel, checkpoint)
- 전처리된 데이터 저장
- 학습 로그 저장
```

**Vertex AI와 네이티브 통합:** GCS 경로를 그대로 Training Job, Endpoint에 지정 가능.

---

## Cloud Filestore — 고성능 NFS

### GCS와의 차이

```
Cloud Storage:           Cloud Filestore:
- 객체 스토리지          - NFS 파일시스템 (POSIX)
- HTTPS로 접근           - 마운트해서 로컬 디스크처럼 사용
- 소형 파일 다수에 느림  - 고속 파일 I/O
- 추가 설정 불필요       - 마운트 설정 필요
```

### 소형 이미지 수십만 개 처리 — 처리량 순위

```
상황: 224×224 이미지가 500,000장 있을 때

방법 비교:
┌──────────────────────────────────────┬───────────┐
│ 방법                                  │ 처리량    │
├──────────────────────────────────────┼───────────┤
│ Filestore + TFRecord (직렬화)         │ ★★★★★    │
│ GCS + TFRecord (직렬화)              │ ★★★★     │
│ Filestore + 개별 파일 직접 접근       │ ★★★      │
│ GCS + 개별 파일 직접 접근            │ ★         │
└──────────────────────────────────────┴───────────┘
```

**왜 직렬화(TFRecord)가 빠른가?**
```
개별 파일 접근:
  파일 1개 = HTTP 연결 1번 + 데이터 전송
  500,000개 = 500,000번 연결 → 오버헤드 폭발

TFRecord (직렬화):
  500,000개 이미지를 큰 파일 몇 개로 묶음
  큰 파일 100개 = HTTP 연결 100번 → 훨씬 효율적
```

**시험 포인트:** 소형 이미지 수십만 개 → Filestore + 직렬화 레코드

---

## tf.data Pipeline 최적화 — I/O Bottleneck 해결

### 문제: Input-bound 학습

TPU/GPU가 계산보다 데이터 로딩 속도를 기다리는 상황.

```
이상적인 학습:
GPU: [처리중][처리중][처리중][처리중]...
데이터: [준비][준비][준비][준비]...

Input-bound 상황:
GPU: [처리중][대기][처리중][대기]...
                ↑ 데이터 없어서 기다림
데이터: [준비][  로딩중  ][준비][  로딩중  ]...
```

### 해결책: interleave + prefetch

```python
dataset = (
    tf.data.TFRecordDataset(file_list)
    # interleave: 여러 파일을 병렬로 동시에 읽음
    .interleave(
        lambda f: tf.data.TFRecordDataset(f),
        num_parallel_calls=tf.data.AUTOTUNE
    )
    .batch(batch_size)
    # prefetch: GPU가 현재 배치 처리하는 동안 다음 배치 미리 준비
    .prefetch(tf.data.AUTOTUNE)
)
```

```
prefetch 동작:

시점 1: GPU가 배치1 처리 중
        동시에 CPU가 배치2를 미리 준비
        (겹침 = 대기 없음)

시점 2: GPU가 배치2 처리 시작
        배치2는 이미 준비되어 있음 → 즉시 시작
        동시에 CPU가 배치3 준비
```

**시험 포인트:** training이 input-bound → **interleave + prefetch** (batch size 변경이나 shuffle 아님)

---

## Pub/Sub — 이벤트 메시지 버스

### 무엇인가?

Kafka와 같은 역할. **발행-구독(Publish-Subscribe) 메시지 큐**.

```
발행자(Publisher)              구독자(Subscriber)
  웹서버 ──→ [Pub/Sub Topic] ──→ Dataflow
  IoT기기 ──→                 ──→ Cloud Functions
  앱서버 ──→                  ──→ BigQuery
```

**ML 파이프라인에서의 역할:**
```
실시간 예측 요청 흐름:

사용자 앱 → Pub/Sub → Dataflow (전처리) → Vertex AI → Pub/Sub (결과)
```

---

## 데이터 파일 형식 비교

| 형식 | 특징 | BigQuery 직접 지원 | ML 추천 |
|------|------|------------------|---------|
| **Avro** | 행 기반 바이너리, 스키마 내장 | ✅ | 변환 없이 BQ 로드 |
| **Parquet** | 열 기반 바이너리, 압축 효율 ↑ | ✅ | 분석 쿼리에 유리 |
| **TFRecord** | TF 전용 바이너리 | ❌ | 이미지/텍스트 학습 |
| **CSV** | 텍스트, 범용 | ✅ | 소규모, 공유 목적 |

**Avro 시험 포인트:** Avro 형식 + BigQuery 빠른 실험 → 변환 없이 직접 로드 (TFRecord 변환 불필요)

---

## PII 3-Bucket Quarantine Pattern

### 왜 3단계인가?

```
나쁜 패턴 (데이터 노출 위험):

모든 데이터 → BigQuery에 저장 → DLP 스캔 → 삭제
                  ↑
              스캔 전에 PII가 BigQuery에 노출됨!
```

```
올바른 패턴 (3-Bucket):

모든 데이터 → [Quarantine Bucket]  ← 아무도 접근 못함
                      │
                      ▼
               DLP API 스캔
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
  [Sensitive Bucket]      [Non-sensitive Bucket]
  (제한된 접근)            (일반 접근 가능)
```

**핵심 원칙:** 스캔 전에는 데이터에 누구도 접근할 수 없어야 한다.

**시험 포인트:** streaming PII + 비인가 접근 방지 → 3-bucket quarantine pattern

---

## GCP 데이터 서비스 선택 가이드

```
실시간/스트리밍 + Pub/Sub 연동?
    → Dataflow (서버리스, Apache Beam)

기존 PySpark/Hadoop 코드 그대로?
    → Dataproc (클러스터 관리 필요)

SQL + 대용량 분석 + 서버리스?
    → BigQuery

코드 없이 GUI로 ETL?
    → Cloud Data Fusion

고속 파일 I/O + NFS 프로토콜?
    → Cloud Filestore

이미지/모델/일반 파일 저장?
    → Cloud Storage (GCS)
```
