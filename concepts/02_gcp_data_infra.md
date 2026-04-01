# GCP 데이터 인프라 — DevOps 관점에서 이해하기

> 백엔드/DevOps 7년차가 이미 아는 도구에 대응시켜 GCP 데이터 서비스를 이해한다.

---

## 한눈에 보는 GCP 데이터 서비스

```
"이거 뭐랑 비슷해?" — 백엔드 도구 대응표

GCP 서비스                 익숙한 도구            역할
─────────────────────────────────────────────────────────
Cloud Storage (GCS)        S3                    객체 스토리지
BigQuery                   Snowflake/Redshift    분석용 데이터 웨어하우스
Cloud Filestore            EFS (NFS)             고속 파일 I/O
Cloud SQL                  RDS (MySQL/PG)        관리형 RDBMS
Cloud Bigtable             HBase/DynamoDB        저지연 NoSQL
Memorystore                ElastiCache           인메모리 캐시
─────────────────────────────────────────────────────────
Dataflow                   Kafka Streams/Flink   서버리스 스트리밍/배치
Dataproc                   EMR (Spark/Hadoop)    관리형 Spark 클러스터
Cloud Data Fusion          Informatica/Talend    GUI 기반 ETL
Pub/Sub                    Kafka/SNS+SQS         메시지 큐/이벤트 버스
```

---

## 스토리지 서비스 — 뭘 어디에 저장하나?

### Cloud Storage (GCS) — "S3"

```
ML에서의 역할:
  - 학습 데이터 원본 저장
  - 모델 아티팩트 (SavedModel, checkpoint) 저장
  - Vertex AI와 네이티브 통합 (gs:// 경로 직접 지정)
```

### BigQuery — "Snowflake + ML 엔진"

수 TB/PB 규모 데이터를 SQL로 분석하는 서버리스 서비스.

```
PostgreSQL:                    BigQuery:
- OLTP (트랜잭션) 최적화         - OLAP (분석) 최적화
- 행(row) 단위 저장              - 열(column) 단위 저장
- 수천 건 빠른 읽기/쓰기          - 수십억 건 집계 빠름
- 서버 관리 필요                  - 완전 서버리스
- ANSI SQL 2011 지원 ✅          - ANSI SQL 2011 지원 ✅
```

**BigQuery ML** — SQL로 ML 모델 학습/예측:

```sql
CREATE OR REPLACE MODEL my_dataset.my_model
OPTIONS(model_type='linear_reg', input_label_cols=['price'])
AS SELECT * FROM my_dataset.training_data;

-- 예측
SELECT * FROM ML.PREDICT(MODEL my_dataset.my_model,
  (SELECT * FROM new_data));
```

지원 모델: 선형 회귀, 로지스틱 회귀, XGBoost, DNN, ARIMA, **TF SavedModel import**

**BigQuery ML ARIMA** — 시계열 예측:
```
사용 사례: 과거 판매량 → 미래 판매량 예측

SQL 한 줄로 학습:
CREATE MODEL my_model
OPTIONS(model_type='ARIMA_PLUS',
        time_series_timestamp_col='date',
        time_series_data_col='sales')
AS SELECT date, sales FROM historical_data;

시험 포인트: 시계열 예측 + 빠른 실험 → BigQuery ML ARIMA
```

**BigQuery ML로 TF SavedModel import:**
```
상황: AI Platform에서 학습한 TF 모델 + BigQuery에 있는 대량 데이터로 예측
  → 모델을 BigQuery ML로 import → SQL로 바로 예측
  → 데이터를 BigQuery 밖으로 안 빼도 됨 = minimal overhead

시험 포인트: TF 모델 + BQ 데이터 + batch prediction → Export to BigQuery ML
```

**BigQuery %%bigquery Magic:**
```
AI Platform Notebook에서:
  %%bigquery df
  SELECT * FROM my_table LIMIT 1000

  → 결과가 pandas DataFrame(df)에 바로 들어옴
  → 별도 client 코드 불필요

시험 포인트: Notebook에서 BQ 데이터 → pandas → %%bigquery magic
```

### Cloud Filestore — "EFS (NFS 파일시스템)"

```
GCS와의 핵심 차이:

Cloud Storage:    객체 스토리지 (HTTPS로 접근)
Cloud Filestore:  NFS (마운트해서 로컬 디스크처럼 접근)
```

**소형 이미지 대량 처리 — 왜 Filestore가 빠른가?**

```
GCS + 개별 파일:
  파일 1개 = HTTP 연결 1번 + 데이터 전송
  500,000개 = 500,000번 연결 오버헤드 → 매우 느림

Filestore + TFRecord:
  500,000개 이미지를 TFRecord 파일 100개로 묶음
  NFS로 100개 파일만 순차 읽기 → 매우 빠름

처리량 순위:
  Filestore + TFRecord  ★★★★★
  GCS + TFRecord        ★★★★
  Filestore + 직접 접근 ★★★
  GCS + 직접 접근       ★
```

**시험 포인트:** 소형 이미지 수십만 개 → Filestore + 직렬화 레코드(TFRecord)

---

## 처리/파이프라인 서비스 — "데이터를 어떻게 가공하나?"

### Dataflow — "서버리스 Kafka Streams"

Apache Beam 기반의 서버리스 스트리밍/배치 처리 엔진.

```
Dataflow의 위치:

[Pub/Sub] → [Dataflow] → [BigQuery]
  이벤트       처리/변환      분석 저장

또는:
[Pub/Sub] → [Dataflow: 전처리] → [Vertex AI: 추론] → [Pub/Sub: 결과]
```

**Dataflow vs Cloud Functions — 결정적 차이:**

| | Dataflow | Cloud Functions |
|--|----------|----------------|
| 실행 시간 | 무제한 | 9분 |
| 메모리 | 수십 GB | 수 GB |
| 확장 | 자동 (수천 worker) | 제한적 |
| 적합한 작업 | 무겁고 오래 걸리는 처리 | 가벼운 이벤트 트리거 |

**시험 포인트:** "computationally expensive preprocessing" + high-throughput → Dataflow (Cloud Functions 아님)

**RunInference API:** Dataflow 파이프라인 안에서 ML 추론 실행.
```
Pub/Sub → Dataflow(전처리 + RunInference) → BigQuery
  → Vertex AI Endpoint 호출 없이 로컬에서 추론
  → 네트워크 지연 없음
```

**WatchFilePattern:** Dataflow 잡 실행 중에 GCS 모델 파일 변경 자동 감지 → 재배포 없이 모델 교체.

**시험 포인트:** 모델 자주 업데이트 + 스트리밍 추론 → RunInference + WatchFilePattern

### Dataproc — "관리형 EMR (Spark)"

기존 PySpark/Scala Spark 코드를 그대로 GCP에서 실행.

```
온프레미스:  Spark 클러스터 직접 관리 (서버 설치, Yarn 설정...)
Dataproc:   gcloud dataproc clusters create → 클러스터 생성 → 사용 → 삭제
```

**Dataproc은 서버리스가 아님.** 클러스터 직접 생성/관리 필요.
**언제 쓰나:** 기존 PySpark 코드가 있고 그대로 옮겨야 할 때.

### Cloud Data Fusion — "Informatica (GUI ETL)"

```
코드 없이 드래그&드롭 GUI로 ETL 파이프라인 구성:
  [Oracle DB] → [변환] → [GCS] → [변환] → [BigQuery]
```

**Dataflow와의 차이:** Dataflow는 Apache Beam 코드 필요. Data Fusion은 코드 불필요.

**시험 포인트:** "codeless ETL" + "fully managed" + "GUI" → Cloud Data Fusion

### Pub/Sub — "Kafka"

발행-구독 메시지 버스. 이벤트 스트리밍.

```
Publisher                     Subscriber
  웹서버 ──→ [Pub/Sub Topic] ──→ Dataflow
  IoT기기 ──→                  ──→ Cloud Functions
  앱서버 ──→                   ──→ BigQuery Streaming Insert
```

---

## tf.data Pipeline 최적화 — I/O Bottleneck 해결

GPU/TPU가 계산보다 데이터 로딩을 기다리는 상황 = Input-bound.

```
이상적:
  GPU: [처리][처리][처리][처리]
  데이터: [준비][준비][준비][준비]

Input-bound:
  GPU: [처리][  대기  ][처리][  대기  ]
                 ↑ 데이터 없음
```

**해결: interleave + prefetch**

```
interleave: 여러 TFRecord 파일을 동시에 병렬 읽기
prefetch:   GPU가 현재 배치 처리하는 동안 다음 배치 미리 준비

dataset = (
    tf.data.TFRecordDataset(files)
    .interleave(lambda x: tf.data.TFRecordDataset(x),
                num_parallel_calls=tf.data.AUTOTUNE)  # 병렬 읽기
    .batch(batch_size)
    .prefetch(tf.data.AUTOTUNE)  # 다음 배치 미리 준비
)
```

**시험에서 오답인 선택지:**
- reduce repeat → epoch 반복 횟수, I/O와 무관
- increase shuffle buffer → 랜덤성, I/O와 무관
- decrease batch size → 메모리 절감, I/O 해결 아님

---

## 데이터 파일 형식 비교

| 형식 | 유형 | BigQuery 직접 지원 | ML 학습용 |
|------|------|------------------|----------|
| **Avro** | 행 기반 바이너리, 스키마 내장 | ✅ | 변환 없이 BQ 로드 |
| **Parquet** | 열 기반 바이너리, 압축 효율 ↑ | ✅ | 분석 쿼리에 유리 |
| **TFRecord** | TF 전용 바이너리 | ❌ | 이미지/텍스트 학습 |
| **CSV** | 텍스트, 범용 | ✅ | 소규모, 공유 목적 |

**시험 포인트:** Avro 형식 + BigQuery 빠른 실험 → 변환 없이 직접 로드

---

## 서비스 선택 가이드

```
실시간/스트리밍 + Pub/Sub 연동?
    → Dataflow

기존 PySpark/Hadoop 코드 그대로?
    → Dataproc

SQL + 대용량 분석 + 서버리스?
    → BigQuery

코드 없이 GUI로 ETL?
    → Cloud Data Fusion

고속 파일 I/O + NFS?
    → Cloud Filestore

이미지/모델/일반 파일 저장?
    → Cloud Storage (GCS)

서버리스 + SQL 변환 (PySpark 대체)?
    → BigQuery (Dataproc 아님)
```
