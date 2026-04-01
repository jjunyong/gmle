# GMLE Question Bank — ExamTopics Q01–Q32

Source: https://geniewishescometrue.tistory.com/entry/EXAMTOPIC-DUMPS-Q*
Note: 비공식 블로그 출처. 정답/해설은 공식 검증되지 않음.

---

## Q01

You are building an ML model to detect anomalies in real-time sensor data. You will use Pub/Sub to handle incoming requests. You want to store the results for analytics and visualization. How should you configure the pipeline?

A. 1 = DataProc, 2 = AutoML, 3 = Cloud Bigtable

B. 1 = BigQuery, 2 = AutoML, 3 = Cloud Functions

C. 1 = BigQuery, 2 = AI Platform, 3 = Cloud Storage

D. 1 = Dataflow, 2 = AI Platform, 3 = BigQuery

**Answer: D**

> Dataflow is the standard for real-time/streaming data processing on GCP. Pipeline: Pub/Sub → Dataflow (processing) → AI Platform (inference) → BigQuery (analytics/visualization).
> A: DataProc is for batch Spark jobs, not streaming. Bigtable is for low-latency reads, not analytics.
> B/C: BigQuery cannot directly consume Pub/Sub streams without a processing layer.

---

## Q02

Your organization wants to make its internal shuttle service route more efficient. The shuttles currently stop at all pick-up points across the city every 30 minutes between 7 am and 10 am. The development team has already built an application on Google Kubernetes Engine that requires users to confirm their presence and shuttle station one day in advance. What approach should you take?

A. Build a tree-based regression model to predict the number of passengers at each stop, and dispatch a shuttle of the appropriate size with the required stops.

B. Build a tree-based classification model to predict whether a shuttle needs to pick up passengers at each stop, and dispatch a shuttle with the required stops.

C. Define the optimal route as the shortest route passing through all confirmed stations within capacity constraints, and dispatch an appropriately sized shuttle.

D. Build a reinforcement learning model combined with a tree-based classification model for presence prediction, and dispatch a shuttle based on simulation results.

**Answer: C**

> Since users confirm presence in advance, the input (which stops have passengers) is already known. No prediction is needed — this is a classic routing/optimization problem.
> A/B: ML regression/classification is unnecessary when the data (confirmed stops) is already available.
> D: Reinforcement learning adds complexity where none is needed.
> Key insight: When a classical algorithm solves the problem directly, ML is not the right tool.

---

## Q03

You were asked to investigate failures of a production line component based on sensor readings. After receiving the dataset, you discover that less than 1% of the readings are positive examples representing failure incidents. You have tried to train several classification models, but none of them converge. How should you resolve the class imbalance problem?

A. Use class distribution to generate 10% positive examples using a synthetic data generation method.

B. Use a convolutional neural network with max pooling and softmax activation.

C. Downsample the majority class and apply upweighting to create a sample with 10% positive examples.

D. Remove negative examples until the number of positive and negative examples is equal.

**Answer: C**

> C: Downsampling (reducing majority class) + upweighting (increasing loss weight for minority class) maintains statistical validity while fixing convergence. Target ~10% positive rate is a practical threshold.
> A: Generating synthetic examples without a principled method risks introducing bias.
> B: CNN architecture choice does not address class imbalance.
> D: Removing negatives until equal discards most data — wasteful and statistically unsound.

---

## Q04

You want to rebuild your ML pipeline for structured data on Google Cloud. You are using PySpark to conduct data transformations at scale, but your pipelines are taking over 12 hours to run. To speed up development and pipeline run time, you want to use a serverless tool and SQL syntax. You have already moved your raw data into Cloud Storage. How should you build the pipeline on Google Cloud while meeting the speed and processing requirements?

A. Use the Data Fusion GUI to build transformation pipelines, and write the data into BigQuery.

B. Convert PySpark into SparkSQL queries, and run the pipeline on Dataproc to write the results into BigQuery.

C. Ingest data into Cloud SQL, convert PySpark to SQL queries, and use BigQuery federated queries to run the pipeline.

D. Ingest data into BigQuery using BigQuery Load jobs, convert PySpark to BigQuery SQL queries, and write the transformations to a new table.

**Answer: D**

> Requirements: serverless + SQL syntax.
> D: BigQuery is fully serverless, supports SQL natively, and handles large-scale transformations efficiently.
> A: Data Fusion is a managed ETL tool but not SQL-based; involves GUI workflow, not SQL syntax.
> B: Dataproc (Spark) is not serverless — requires cluster management.
> C: Cloud SQL is a transactional RDBMS, not designed for large-scale transformations. Federated queries add latency.

---

## Q05

You manage a team of data scientists using a cloud-based backend system to submit training jobs. This system has become difficult to administer, and you want to use a managed service instead. The data scientists use many different frameworks, including Keras, PyTorch, Theano, Scikit-learn, and custom libraries. What should you do?

A. Use the AI Platform custom containers feature to receive training jobs using any framework.

B. Configure Kubeflow to run on Google Kubernetes Engine and receive training jobs through TF Job.

C. Create a library of VM images on Compute Engine, and publish these images on a centralized repository.

D. Set up Slurm workload manager to receive jobs that can be scheduled to run on your cloud infrastructure.

**Answer: A**

> A: Vertex AI (AI Platform) Custom Containers supports any framework via Docker containers — fully managed.
> B: Kubeflow on GKE is NOT a managed service — requires cluster administration.
> C: Managing VM images is more work, not less — opposite of the goal.
> D: Slurm is an HPC job scheduler, not a managed GCP service.

---

## Q06

You work for an online retail company creating a visual search engine. You set up an end-to-end ML pipeline on Google Cloud to classify whether images contain your company's product. You configured retraining functionality for new products and want to use AI Platform's continuous evaluation service. What should you do to manage your test dataset?

A. Keep the original test dataset unchanged even if newer products are incorporated into retraining.

B. Extend your test dataset with images of the newer products when they are introduced to retraining.

C. Replace your test dataset with images of the newer products when they are introduced to retraining.

D. Update your test dataset with images of the newer products only when evaluation metrics drop below a pre-decided threshold.

**Answer: B**

> B: Extending keeps the test set representative of ALL products (old + new). Evaluation remains comprehensive.
> A: A static test set becomes unrepresentative as new products are added — evaluation becomes misleading.
> C: Replacing removes coverage of older products — evaluation loses historical completeness.
> D: Metric-based triggers delay necessary updates and result in inconsistent evaluation coverage.
> Key rule: As the model scope expands, the test dataset must expand proportionally.

---

## Q07

You need to build classification workflows over several structured datasets currently stored in BigQuery. You will perform classification several times and want to complete the following steps without writing code: exploratory data analysis, feature selection, model building, training, hyperparameter tuning, and serving. What should you do?

A. Configure AutoML Tables to perform the classification task.

B. Run a BigQuery ML task to perform logistic regression for the classification.

C. Use AI Platform Notebooks to run the classification model with the pandas library.

D. Use AI Platform to run the classification model job configured for hyperparameter tuning.

**Answer: A**

> A: AutoML Tables handles the full pipeline (EDA → feature selection → model building → training → HPT → serving) without writing code.
> B: BigQuery ML requires SQL — code is needed. Also limited to specific model types.
> C: AI Platform Notebooks requires Python/pandas code.
> D: AI Platform custom jobs require code and manual configuration.
> Key phrase: "without writing code" → AutoML

---

## Q08

You work for a public transportation company building a model to estimate delay times for multiple routes. Predictions are served directly to users in an app in real time. Different seasons and population increases impact data relevance, so you will retrain the model every month. You want to follow Google-recommended best practices. How should you configure the end-to-end architecture?

A. Configure Kubeflow Pipelines to schedule your multi-step workflow from training to deploying your model.

B. Use a model trained and deployed on BigQuery ML, and trigger retraining with the scheduled query feature.

C. Write a Cloud Functions script that launches a training and deploying job on AI Platform triggered by Cloud Scheduler.

D. Use Cloud Composer to programmatically schedule a Dataflow job that executes the workflow from training to deploying your model.

**Answer: A**

> A: Kubeflow Pipelines (= Vertex AI Pipelines) is Google's recommended best practice for end-to-end ML pipeline orchestration — training → evaluation → deployment in a repeatable, versioned workflow.
> B: BigQuery ML scheduled query only handles retraining, not the full pipeline to deployment.
> C: Cloud Functions has execution time limits and is not designed for long-running ML training jobs.
> D: Dataflow is for data processing, not ML pipeline orchestration. Cloud Composer adds unnecessary overhead.

---

## Q09

You are developing ML models with AI Platform for image segmentation on CT scans. You frequently update your model architectures based on the newest research papers and must rerun training on the same dataset to benchmark performance. You want to minimize computation costs and manual intervention while maintaining version control. What should you do?

A. Use Cloud Functions to identify changes to code in Cloud Storage and trigger retraining.

B. Use the gcloud command-line tool to submit training jobs on AI Platform when updating the code.

C. Use Cloud Build linked with Cloud Source Repositories to trigger retraining when new code is pushed.

D. Create an automated workflow in Cloud Composer that runs daily and looks for code changes in Cloud Storage.

**Answer: C**

> C: Cloud Build + Cloud Source Repositories = automated CI/CD. Triggers on code push — no manual intervention. Provides version control natively.
> A: Cloud Functions is for lightweight event triggers, not ML training orchestration. Polling Cloud Storage for changes is fragile.
> B: Manual gcloud submission = manual intervention (violates requirement).
> D: Daily polling wastes compute and doesn't respond immediately to code changes. Composer adds overhead.

---

## Q10

Your team needs to build a model that predicts whether images contain a driver's license, passport, or credit card. The dataset has 10,000 driver's license images, 1,000 passport images, and 1,000 credit card images. The label map is: ['drivers_license', 'passport', 'credit_card']. Which loss function should you use?

A. Categorical hinge

B. Binary cross-entropy

C. Categorical cross-entropy

D. Sparse categorical cross-entropy

**Answer: C**

> C: Categorical cross-entropy is the standard loss for multi-class classification with one-hot encoded labels. Handles class imbalance without over-weighting specific classes.
> B: Binary cross-entropy is for binary (two-class) classification only.
> D: Sparse categorical cross-entropy is used when labels are integers (not one-hot encoded) — functionally equivalent but depends on label format.
> A: Categorical hinge is used for max-margin classification (SVM-style), less common for neural networks.

---

## Q11

You are designing an ML recommendation model for shoppers on your ecommerce website using Recommendations AI. How should you develop recommendations that increase revenue while following best practices?

A. Use "Other Products You May Like" to increase the click-through rate.

B. Use "Frequently Bought Together" to increase the shopping cart size per order.

C. Import user events then the product catalog to ensure the highest quality event stream.

D. Use placeholder values for the product catalog to test model viability before full implementation.

**Answer: B**

> B: "Frequently Bought Together" directly increases cart size → increases revenue per order. Aligns with stated business goal.
> A: "Other Products You May Like" optimizes click-through rate, not revenue — different business objective.
> C: Import order matters (catalog first, then events) for Recommendations AI best practices — this is reversed.
> D: Placeholder values produce meaningless recommendations — no valid test of viability.

---

## Q12

You are designing a serverless ML system to enrich customer support tickets with metadata before routing. Models needed: predict ticket priority, predict resolution time, perform sentiment analysis. Tickets lack domain-specific jargon. Which endpoints should the Cloud Functions call?

A. 1 = AI Platform, 2 = AI Platform, 3 = AutoML Vision

B. 1 = AI Platform, 2 = AI Platform, 3 = AutoML Natural Language

C. 1 = AI Platform, 2 = AI Platform, 3 = Cloud Natural Language API

D. 1 = Cloud Natural Language API, 2 = AI Platform, 3 = Cloud Vision API

**Answer: C**

> C: Priority prediction and resolution time are custom ML tasks → AI Platform (custom models). Sentiment analysis on general text (no domain jargon) → Cloud Natural Language API (pre-trained, no custom training needed).
> B: AutoML Natural Language requires custom training — unnecessary when pre-trained API suffices.
> A: Cloud Vision API is for images, not text sentiment.
> D: Priority and resolution time require custom models, not pre-built APIs.
> Key rule: No domain-specific jargon → pre-built API. Domain-specific → AutoML or custom model.

---

## Q13

You have trained a deep neural network model on Google Cloud. The model has low loss on the training data, but is performing worse on the validation data. You want the model to be resilient to overfitting. Which strategy should you use when retraining the model?

A. Apply a dropout parameter of 0.2, and decrease the learning rate by a factor of 10.

B. Apply an L2 regularization parameter of 0.4, and decrease the learning rate by a factor of 10.

C. Run a hyperparameter tuning job on AI Platform to optimize for the L2 regularization and dropout parameters.

D. Run a hyperparameter tuning job on AI Platform to optimize for the learning rate, and increase the number of neurons by a factor of 2.

**Answer: C**

> C: Hyperparameter tuning finds the optimal L2 regularization and dropout values — directly addresses overfitting without guessing parameter values.
> A/B: Manually setting these parameters is suboptimal; decreasing learning rate alone does not fix overfitting and may cause memorization.
> D: Increasing neurons expands model capacity → worsens overfitting. Optimizing learning rate alone doesn't fix overfitting.

---

## Q14

You built and manage a production system that predicts sales numbers. Model accuracy is crucial because it must keep up with market changes. Since deployment, accuracy has steadily deteriorated without any model changes. What issue most likely causes this decline?

A. Poor data quality

B. Lack of model retraining

C. Too few layers in the model for capturing information

D. Incorrect data split ratio during training, evaluation, validation, and test

**Answer: B**

> B: "Steadily deteriorated" over time without code changes = classic concept drift. Market conditions change → input data distribution shifts → model becomes stale. Fix: periodic retraining on fresh data.
> A: Poor data quality would cause immediate degradation, not gradual drift.
> C: Model architecture issues would show up at training time, not post-deployment.
> D: Data split errors affect initial accuracy, not cause gradual decline.

---

## Q15

You developed an input pipeline for ML training that processes images from disparate sources at low latency. Your input data does not fit in memory. How should you create a dataset following Google-recommended best practices?

A. Create a tf.data.Dataset.prefetch transformation.

B. Convert images to tf.Tensor objects, then run Dataset.from_tensor_slices().

C. Convert images to tf.Tensor objects, then run tf.data.Dataset.from_tensors().

D. Convert images into TFRecords, store in Cloud Storage, and use the tf.data API to read them for training.

**Answer: D**

> D: TFRecords are the recommended format for large datasets that don't fit in memory. Store sharded TFRecord files in Cloud Storage, stream with tf.data.TFRecordDataset.
> A: prefetch is a performance optimization on top of a dataset — not a dataset creation strategy.
> B/C: from_tensor_slices and from_tensors load data into memory first — cannot work if data doesn't fit in memory.

---

## Q16

You work at a grocery retailer creating an inventory prediction model. Features include region, location, historical demand, and seasonal popularity. The algorithm must learn from new inventory data daily. Which algorithm should you use?

A. Classification

B. Reinforcement Learning

C. Recurrent Neural Networks (RNN)

D. Convolutional Neural Networks (CNN)

**Answer: C**

> C: RNN is designed for sequential/time series data. Inventory demand has strong temporal dependencies — previous days' demand predicts future demand. RNNs (including LSTM, GRU) capture these patterns.
> A: Classification outputs discrete labels, not continuous inventory quantities.
> B: Reinforcement learning requires an environment and reward signal — not applicable to demand forecasting.
> D: CNNs excel at spatial patterns (images) — not designed for time series.

---

## Q17

You are building a real-time prediction engine that streams files which may contain Personally Identifiable Information (PII) to Google Cloud. You want to use the Cloud Data Loss Prevention (DLP) API to scan the files. How should you ensure that PII is not accessible by unauthorized individuals?

A. Stream files to Google Cloud, write to BigQuery, and periodically conduct a bulk scan using the DLP API.

B. Stream files to Google Cloud, write batches to BigQuery, and conduct a bulk scan during the write using the DLP API.

C. Create Sensitive and Non-sensitive buckets, write all data to the Non-sensitive bucket, and periodically scan using the DLP API.

D. Create three buckets (Quarantine, Sensitive, Non-sensitive), write all incoming data to the Quarantine bucket, periodically scan using the DLP API, and move data to the appropriate bucket based on findings.

**Answer: D**

> D: 3-bucket quarantine pattern ensures PII is never accessible before classification. Data lands in Quarantine (no access), DLP scans it, then it's moved to Sensitive (restricted) or Non-sensitive (open).
> A/B: Writing directly to BigQuery before scanning means PII is briefly accessible to anyone with BigQuery access.
> C: Writing to Non-sensitive bucket before scanning assumes data is clean — unsafe assumption.

---

## Q18

You work for a large hotel chain preparing tabular data for training with AutoML Tables to predict user lifetime value over the next 20 days. This data has a time signal spread across multiple columns. How should you ensure AutoML fits the best model?

A. Combine all time-signal columns into an array, allow AutoML to interpret it, and use automatic data split.

B. Submit data without transformations, allow AutoML to handle it, and use automatic data split.

C. Submit data without transformations, indicate the appropriate column as the Time column, and allow AutoML to perform a time-based split.

D. Submit data without transformations, manually split using the time-signal columns, and ensure 30-day gaps between training, validation, and test sets.

**Answer: D**

> D: For time series prediction, manual splitting with temporal gaps prevents data leakage. 30-day gap between train/validation and validation/test ensures the model truly generalizes to future data.
> C: AutoML's automatic time-based split may not enforce sufficient gaps to prevent leakage.
> A/B: Automatic split on time series data risks leaking future information into training (temporal leakage).
> Key rule: Time series data → manual time-based split with explicit gaps.

---

## Q19

You have written unit tests for a Kubeflow Pipeline that requires custom libraries. You want to automate test execution with each push to your development branch in Cloud Source Repositories. What should you do?

A. Write a script that performs sequential push and test execution on Cloud Run.

B. Using Cloud Build, set an automated trigger to execute the tests when changes are pushed to the development branch.

C. Set a Cloud Logging sink to Pub/Sub to capture Cloud Source Repositories interactions, and configure a Pub/Sub trigger for Cloud Run.

D. Set a Cloud Logging sink to Pub/Sub, and execute tests using a Cloud Function triggered by Pub/Sub messages.

**Answer: B**

> B: Cloud Build is the standard CI/CD tool on GCP. Native integration with Cloud Source Repositories — triggers automatically on branch push. Designed for build/test pipelines.
> A: Cloud Run requires explicit push logic and doesn't integrate natively with repository events.
> C/D: Pub/Sub + Cloud Logging is an indirect, fragile approach. Cloud Functions has execution time limits unsuitable for test suites.

---

## Q20

You are training an LSTM model on AI Platform to summarize text. You want to ensure training time is minimized without significantly compromising model accuracy. What should you do?

A. Modify the epochs parameter.

B. Modify the scale-tier parameter.

C. Modify the batch size parameter.

D. Modify the learning rate parameter.

**Answer: B**

> B: Scale tier controls the number and type of machines used for training — more machines = faster training. It does NOT affect model accuracy (no change to hyperparameters).
> A: Fewer epochs = less training time but directly reduces model accuracy.
> C: Larger batch size = slightly faster per-epoch time but affects convergence behavior (accuracy trade-off).
> D: Learning rate directly affects convergence and accuracy.
> Key rule: "minimize training time without compromising accuracy" → scale-tier (infrastructure), not hyperparameters.

---

## Q21

You have deployed multiple versions of an image classification model on AI Platform. You want to monitor the performance of the model versions over time. How should you perform this comparison?

A. Compare the loss performance for each model on a held-out dataset.

B. Compare the loss performance for each model on the validation data.

C. Compare the receiver operating characteristic (ROC) curve for each model using the What-If Tool.

D. Compare the mean average precision across the models using the Continuous Evaluation feature.

**Answer: D**

> D: AI Platform Continuous Evaluation tracks mean average precision (mAP) for multiple model versions over time — purpose-built for this use case.
> A/B: Manual held-out/validation comparisons don't scale to ongoing monitoring of multiple versions over time.
> C: What-If Tool is for interactive analysis of a single model's behavior, not ongoing version comparison.

---

## Q22

You trained a text classification model with specific SignatureDefs (input shape: (-1, 2)). You started a TensorFlow Serving component server and tried to send an HTTP request to get a prediction. What is the correct way to write the predict request?

A. `data = json.dumps({"signature_name": "seving_default", "instances": [['ab', 'bc', 'cd']]})`

B. `data = json.dumps({"signature_name": "serving_default", "instances": [['a', 'b', 'c', 'd', 'e', 'f']]})`

C. `data = json.dumps({"signature_name": "serving_default", "instances": [['a', 'b', 'c'], ['d', 'e', 'f']]})`

D. `data = json.dumps({"signature_name": "serving_default", "instances": [['a', 'b'], ['c', 'd'], ['e', 'f']]})`

**Answer: D**

> Input shape (-1, 2) means: any number of rows, exactly 2 columns per row.
> D: [['a','b'], ['c','d'], ['e','f']] = 3 rows × 2 columns ✅
> A: Typo in "seving_default" + wrong structure.
> B: Single row with 6 elements — wrong shape.
> C: 2 rows × 3 columns — wrong shape.

---

## Q23

Your organization's call center needs a sentiment analysis model for customer calls (over one million daily). Data stored in Cloud Storage must remain regional, with no PII storage or analysis. The data science team requires a SQL ANSI-2011 compliant interface for visualization. Design the data pipeline.

A. 1 = Dataflow, 2 = BigQuery

B. 1 = Pub/Sub, 2 = Datastore

C. 1 = Dataflow, 2 = Cloud SQL

D. 1 = Cloud Function, 2 = Cloud SQL

**Answer: A**

> A: Dataflow handles large-scale stream/batch processing (1M+ calls/day). BigQuery is ANSI SQL 2011 compliant — meets the visualization requirement.
> B: Datastore is NoSQL — not SQL compliant.
> C: Cloud SQL is SQL but not designed for analytics at this scale (1M+ records/day).
> D: Cloud Functions has execution time limits unsuitable for large-scale processing.

---

## Q24

You need to build a model that recommends new products to users based on their purchase behavior and similarity with other users. What approach should you use?

A. Build a classification model.

B. Build a knowledge-based filtering model.

C. Build a collaborative filtering model.

D. Build a regression model using the features as predictors.

**Answer: C**

> C: Collaborative filtering recommends items based on user-user or item-item similarity — exactly matches "similarity with other users" and "purchase behavior."
> A: Classification predicts discrete categories, not personalized recommendations.
> B: Knowledge-based filtering uses explicit rules/constraints — doesn't learn from user behavior.
> D: Regression predicts continuous values, not item recommendations.

---

## Q25

A social media company wants to use a neural network to detect cars in images. They have deployed an object detection model. The model's precision does not meet the business requirements. How should you adjust the model's softmax threshold to increase precision?

A. Increase the recall.

B. Decrease the recall.

C. Increase the number of false positives.

D. Decrease the number of false negatives.

**Answer: B**

> Precision = TP / (TP + FP). To increase precision, raise the softmax threshold so the model only predicts positive when more confident. This reduces false positives (precision ↑) but increases false negatives (recall ↓).
> A: Increasing recall would lower the threshold, increasing false positives and decreasing precision.
> C/D: Increasing FP decreases precision; decreasing FN increases recall — both wrong direction.

---

## Q26

You are building a unified analytics platform across on-premises data marts. You need a fully managed, cloud-native data integration service with a codeless ETL interface. Which service should you use?

A. Dataflow

B. Cloud Dataprep

C. Apache Flink on Dataproc

D. Cloud Data Fusion

**Answer: D**

> Cloud Data Fusion is Google Cloud's fully managed, cloud-native enterprise data integration service built for building and managing pipelines with a codeless, visual (GUI-based) ETL interface.
> A: Dataflow is a managed stream/batch processing service but requires code (Apache Beam).
> B: Cloud Dataprep is for data wrangling/cleaning, not full ETL pipeline management.
> C: Apache Flink on Dataproc requires significant infrastructure management.

---

## Q27

You are developing a model to predict insurance approval at a highly regulated company. The model uses sensitive customer data. Which factors should you prioritize?

A. Redaction, reproducibility, explainability

B. Traceability, reproducibility, explainability

C. Federated learning, reproducibility, explainability

D. Differential privacy, federated learning, explainability

**Answer: D**

> In a regulated environment with sensitive data:
> - Differential privacy: Adds noise to training so individual records cannot be inferred from the model.
> - Federated learning: Trains on decentralized data without centralizing sensitive records.
> - Explainability: Required for regulatory compliance and fairness auditing.
> A/B: Redaction and traceability don't address training on sensitive distributed data.
> C: Reproducibility is important but not a primary privacy/compliance mechanism.

---

## Q28

You are training a ResNet model on TPUs and observe that training is input-bound (I/O bottleneck). Which two modifications to your tf.data pipeline would reduce the bottleneck? (Choose two.)

A. Use the interleave option to read from multiple files in parallel.

B. Reduce the value of the repeat parameter.

C. Increase the shuffle buffer size.

D. Set the prefetch buffer size equal to the training batch size.

E. Decrease the batch size.

**Answer: A, D**

> A: `interleave` parallelizes reading from multiple data files simultaneously, overlapping I/O with computation.
> D: `prefetch` pre-loads the next batch while the current one is being processed, hiding I/O latency.
> B: Reducing repeat means fewer training passes — doesn't help I/O throughput.
> C: Shuffle buffer affects data randomness, not I/O speed.
> E: Smaller batch reduces memory, not I/O bottleneck.

---

## Q29

You have trained a model on a dataset that required computationally expensive preprocessing operations. You need to execute the same preprocessing at prediction time. You deployed the model on AI Platform for high-throughput online prediction. Which architecture should you use?

A. Validate the accuracy of the model trained on preprocessed data. Create a new model that uses raw data and is available in real time. Deploy the new model onto AI Platform for online prediction.

B. Send incoming prediction requests to a Pub/Sub topic. Transform the incoming data using a Dataflow job. Submit a prediction request to AI Platform using the transformed data. Write the predictions to an outbound Pub/Sub queue.

C. Stream incoming prediction request data into Cloud Spanner. Create a view to abstract your preprocessing logic. Query the view every second for new records. Submit a prediction request to AI Platform using the transformed data. Write the predictions to an outbound Pub/Sub queue.

D. Send incoming prediction requests to a Pub/Sub topic. Set up a Cloud Function that is triggered when messages are published to the Pub/Sub topic. Implement your preprocessing logic in the Cloud Function. Submit a prediction request to AI Platform using the transformed data. Write the predictions to an outbound Pub/Sub queue.

**Answer: B**

> B: Dataflow handles computationally expensive, large-scale preprocessing in a managed, scalable way. Pub/Sub → Dataflow (preprocess) → AI Platform (predict) → Pub/Sub is the correct streaming pipeline pattern.
> A: Retraining a model on raw data changes the model — not a preprocessing solution.
> C: Polling Spanner every second is not real-time and adds unnecessary latency.
> D: Cloud Functions has memory/time limits — unsuitable for computationally expensive preprocessing at high throughput.

---

## Q30

Your team trained and tested a DNN regression model with good results. Six months after deployment, the model is performing poorly due to a change in the distribution of the input data. How should you address the input differences in production?

A. Create alerts to monitor for skew, and retrain the model.

B. Perform feature selection on the model, and retrain the model with fewer features.

C. Retrain the model, and select an L2 regularization parameter with a hyperparameter tuning service.

D. Perform feature selection on the model, and retrain the model on a monthly basis with fewer features.

**Answer: A**

> A: Distribution shift (data skew) requires: 1) monitoring to detect it, 2) retraining on fresh data to adapt. This is the correct approach to concept drift.
> B/D: Feature selection addresses irrelevant features, not distribution shift. Fewer features makes the model less capable.
> C: L2 regularization addresses overfitting, not distribution shift.

---

## Q31

You need to train a computer vision model that predicts the type of government ID present in a given image using a GPU-powered VM on Compute Engine. Parameters: Optimizer=SGD, Image shape=224×224, Batch size=64, Epochs=10, Verbose=2. During training you encounter: ResourceExhaustedError: Out Of Memory (OOM) when allocating tensor. What should you do?

A. Change the optimizer.

B. Reduce the batch size.

C. Change the learning rate.

D. Reduce the image shape.

**Answer: B**

> B: Batch size directly determines GPU memory usage. Each training step loads batch_size × image_size × channels into GPU memory. Reducing batch size (e.g., 64 → 32) is the standard fix for OOM errors.
> A: Optimizer choice has minimal impact on memory usage.
> C: Learning rate has no effect on memory usage.
> D: Reducing image shape degrades model quality — acceptable only as last resort. Batch size reduction is preferable.

---

## Q32

You developed an ML model with AI Platform and want to move it to production. You serve a few thousand queries per second and are experiencing latency issues. Incoming requests are served by a load balancer distributing traffic across multiple Kubeflow CPU-only pods on GKE. Your goal is to improve serving latency without changing the underlying infrastructure. What should you do?

A. Significantly increase the max_batch_size TensorFlow Serving parameter.

B. Switch to the tensorflow-model-server-universal version of TensorFlow Serving.

C. Significantly increase the max_enqueued_batches TensorFlow Serving parameter.

D. Recompile TensorFlow Serving using the source to support CPU-specific optimizations, and instruct GKE to choose an appropriate baseline minimum CPU platform for serving nodes.

**Answer: D**

> D: CPU-specific compiler optimizations (AVX, AVX2, FMA instructions) and selecting the right CPU baseline significantly improve inference throughput on CPU without hardware changes.
> A: Larger max_batch_size increases latency per request (waits longer to fill batch) — opposite of goal.
> B: tensorflow-model-server-universal disables CPU optimizations — worse performance.
> C: Larger max_enqueued_batches increases queue depth — does not reduce latency.

---

## Supplementary Questions — Korean Blog (Different Source)

Source: https://geniewishescometrue.tistory.com/entry/Professional-Machine-Learning-Engineer-샘플-문제-정리
Note: 아래 문제번호는 위 ExamTopics 번호와 별개임. Q3~Q6 누락.

---

## Blog-Q01

You work for a textile manufacturer and have been asked to build a model to detect and classify fabric defects. You trained a machine learning model with high recall based on high resolution images taken at the end of the production line. You want quality control inspectors to gain trust in your model. Which technique should you use to understand the rationale of your classifier?

A. Use K-fold cross-validation to assess model performance.

B. Use the Integrated Gradients method to compute feature attributions for each predicted image.

C. Use PCA to reduce the number of features.

D. Use K-means clustering to group similar defects.

**Answer: B**

> A: Cross-validation measures performance, not explainability.
> B: Integrated Gradients is an XAI technique that attributes each pixel's contribution to the prediction — helps inspectors understand *why* the model made a decision.
> C: PCA reduces dimensionality, unrelated to explainability.
> D: Clustering is unsupervised grouping, not model explanation.

---

## Blog-Q02

You need to write a generic test to verify whether Dense Neural Network (DNN) models automatically released by your team have a sufficient number of parameters to learn the task for which they were built. What should you do?

A. Train the model and check whether there are any NaN values in the loss.

B. Train the model and verify that the loss is constant throughout the training.

C. Train the model and compare the loss with a simple linear model.

D. Train the model without regularization and verify that the loss is close to zero.

**Answer: D**

> A: NaN loss indicates numerical issues (e.g., exploding gradients or bad inputs), not model capacity.
> B: Constant loss means the model is not learning at all.
> C: Comparing with a linear model tests relative complexity, not absolute capacity.
> D: "Useful overfitting" — without regularization, a model with sufficient parameters should be able to memorize training data and drive loss near zero. If it can't, the model is too small.

---

## Blog-Q07

You are an ML engineer at a media company. You want to use machine learning to analyze video content, identify objects, and alert users if there is inappropriate content. Which Google Cloud products should you use to build this project?

A. Pub/Sub, Cloud Functions, Cloud Vision API, Cloud Logging

B. Pub/Sub, Cloud IoT, Dataflow, Cloud Vision API, Cloud Logging

C. Pub/Sub, Cloud Functions, Video Intelligence API, Cloud Logging

D. Pub/Sub, Cloud Functions, AutoML Video Intelligence, Cloud Logging

**Answer: C**

> A: Cloud Vision API analyzes static images, not video streams.
> B: Cloud IoT is for IoT device management — unrelated. Dataflow is unnecessary here.
> C: Video Intelligence API analyzes video with pre-trained labels (objects, explicit content, etc.). Cloud Functions handles lightweight processing. Cloud Logging enables alerts.
> D: AutoML Video Intelligence requires custom training data — unnecessary when pre-trained labels suffice.

---

## Blog-Q08

You work for a large retailer. You want to use ML to forecast future sales leveraging 10 years of historical sales data. The historical data is stored in Cloud Storage in Avro format. You want to rapidly experiment with all the available data. How should you build and train your model for the sales forecast?

A. Load the data into BigQuery and use BigQuery ML to train an ARIMA model.

B. Convert the data into CSV format and use Vertex AI AutoML Tables to train a regression model.

C. Convert the data into TFRecords and use AI Platform to train a TensorFlow RNN model.

D. Convert the data into CSV format and use AI Platform Training to train an XGBoost model.

**Answer: A**

> A: BigQuery natively supports Avro — no conversion needed. BigQuery ML ARIMA is purpose-built for time series forecasting. Fastest path to experimentation.
> B: CSV conversion adds time. AutoML Tables is for general regression, not time series-specific.
> C: TFRecord conversion and custom RNN training takes significant development time.
> D: CSV conversion adds time. XGBoost is not designed for sequential time series data.

---

## Blog-Q09

You need to build an object detection model for a small startup company to identify if and where the company's logo appears in an image. You were given a large repository of images, some with logos and some without. These images are not yet labelled. You need to label these pictures, and then train and deploy the model. What should you do?

A. Use the Google Cloud Data Labeling Service to label your images, and use Vertex AI AutoML Object Detection to train and deploy the model.

B. Use the Cloud Vision API to label your images, and use Vertex AI to train a custom CNN for object detection.

C. Manually sort images into folders (logo / no logo), and use AI Platform to train and deploy a custom CNN.

D. Manually sort images into folders, and train and deploy a real-time object detection model.

**Answer: A**

> A: Cloud Data Labeling Service provides human labelers for accurate bounding box annotation. AutoML Object Detection handles training and deployment with minimal code.
> B: Cloud Vision API uses pre-trained labels — cannot label custom logo bounding boxes.
> C/D: Manual sorting is inaccurate for bounding box annotation. Custom CNN requires more development time.
