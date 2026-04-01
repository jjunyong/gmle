# GMLE Question Bank — ExamTopics Q33–Q60

Source: https://geniewishescometrue.tistory.com/entry/EXAMTOPIC-DUMPS-Q*
Note: 비공식 블로그 출처. 정답/해설은 공식 검증되지 않음.
Note: Q35, Q45-Q47, Q49-Q52 미수집.

---

## Q33

You are optimizing a demand forecasting pipeline. You use Dataflow to preprocess raw data and Z-score normalize it before writing to BigQuery. New training data is added weekly. You want to minimize computation time and manual intervention. How should you handle normalization?

A. Normalize using a Google Kubernetes Engine job.

B. Translate the normalization algorithm into a SQL query and run it in BigQuery.

C. Use the `normalizer_fn` parameter in TensorFlow Feature Column API during training.

D. Normalize the data with Apache Spark using the Dataproc connector for BigQuery.

**Answer: B**

> BigQuery can execute Z-score normalization directly via SQL (AVG, STDDEV functions), eliminating a separate Dataflow normalization step. This minimizes computation time and manual intervention.
> A: GKE adds infrastructure overhead.
> C: Normalizing in TF Feature Column API applies normalization at training time only — causes training-serving skew at prediction time.
> D: Dataproc adds infrastructure management overhead.

---

## Q34

You are designing a deep neural network in Keras to predict customer purchases. You want to explore multiple architectures and compare evaluation metrics across runs in a single dashboard. What should you do?

A. Create multiple models using AutoML Tables and compare results.

B. Automate training runs using Cloud Composer.

C. Run multiple training jobs on AI Platform with similar names and compare them.

D. Create an experiment in Kubeflow Pipelines to organize multiple runs.

**Answer: D**

> Kubeflow Pipelines provides end-to-end ML orchestration with experiment management — you can organize multiple runs under a single experiment and compare metrics in its built-in UI dashboard.
> A: AutoML Tables handles model selection automatically — not for custom Keras architectures.
> B: Cloud Composer is a general-purpose workflow orchestrator, not ML-experiment focused.
> C: Similar job names don't provide structured experiment comparison.

---

## Q36

You trained a temperature prediction model. It achieves 97% accuracy on the test set but only 66% in production. The data was split randomly. How should you improve production accuracy?

A. Normalize the training and test datasets separately to avoid data leakage.

B. Split the training and test data by time rather than randomly.

C. Add more data to the test set.

D. Apply transformations before splitting the data, then use cross-validation.

**Answer: B**

> This is a classic time-series data leakage problem. Random splitting allows future data points to appear in training, inflating test accuracy. Temporal splitting (older data in train, newer in test) prevents leakage and produces realistic production estimates.
> A: Normalizing separately isn't the source of this accuracy gap.
> C: More test data doesn't fix the train/test leakage issue.
> D: Standard cross-validation on time-series data still causes leakage; temporal CV is required.

---

## Q37

Your team has ML models built with TensorFlow Estimators on-premises. You need to migrate them to Google Cloud, handling large datasets while minimizing code refactoring and infrastructure overhead. What should you do?

A. Use AI Platform for distributed training.

B. Create a Dataproc cluster for distributed training.

C. Create a Managed Instance Group with autoscaling for distributed training.

D. Use Kubeflow Pipelines on GKE for distributed training.

**Answer: A**

> AI Platform (Vertex AI Training) natively supports TensorFlow Estimators with minimal code changes and no container or infrastructure management required.
> B: Dataproc is for Spark/Hadoop workloads — requires significant refactoring for TF.
> C: Managed Instance Groups require manual infrastructure setup.
> D: Kubeflow on GKE requires containerization and significant infrastructure management.

---

## Q38

You have a text classification model trained in TensorFlow on AI Platform. You need to run batch predictions on text data stored in BigQuery with minimal computational overhead. What should you do?

A. Export the model to BigQuery ML.

B. Deploy the model to an AI Platform endpoint and call it from Dataflow.

C. Use Dataflow with the SavedModel to process BigQuery data.

D. Submit a batch prediction job on AI Platform directly against BigQuery.

**Answer: A**

> BigQuery ML supports importing TensorFlow SavedModels and running predictions directly in BigQuery using SQL. This eliminates the need to move data out of BigQuery, minimizing computational overhead and data transfer costs.
> B: Deploying an endpoint and calling from Dataflow adds infrastructure overhead.
> C: Dataflow requires additional setup and data movement.
> D: AI Platform batch prediction on BigQuery data still requires data export in some configurations.

---

## Q39

You want to automatically trigger a Kubeflow Pipelines training job on GKE whenever cleaned data lands in a Cloud Storage bucket. What is the best architecture?

A. Use a Dataflow pipeline that polls Cloud Storage for new files.

B. Deploy an App Engine service that polls Cloud Storage for new files on a schedule.

C. Configure a Cloud Storage trigger to publish a message to a Pub/Sub topic; use a Cloud Function triggered by Pub/Sub to start the Kubeflow training job.

D. Use Cloud Scheduler to check Cloud Storage for new files on a fixed schedule.

**Answer: C**

> Cloud Storage → Pub/Sub → Cloud Function is the event-driven, serverless pattern for triggering workflows on object uploads. Cloud Function invokes the Kubeflow Pipelines API to launch the training job.
> A/B/D: Polling approaches introduce latency, unnecessary cost, and complexity compared to event-driven triggers.

---

## Q40

Your AI Platform hyperparameter tuning job is taking too long. You want to speed it up without significantly compromising effectiveness. Which two actions should you take? (Choose two.)

A. Decrease the number of parallel trials.

B. Decrease the range of floating-point hyperparameter values.

C. Set the early stopping parameter to TRUE.

D. Switch from Bayesian optimization to random search.

E. Decrease the number of trials in subsequent phases.

**Answer: B, C**

> B: Narrowing the float range reduces the search space, allowing the tuner to converge faster with fewer trials.
> C: Early stopping terminates underperforming trials early, saving compute time.
> A: Fewer parallel trials slows total wall-clock time.
> D: Random search is less efficient than Bayesian optimization — would require more trials for same quality.
> E: Reducing trials in subsequent phases reduces search quality significantly.

---

## Q41

A global bank serves millions of customers. A forecasting model predicts each customer's account balance 3 days in advance. You need to send a notification to customers when their predicted balance may drop below $25. What should you do?

A. Create a Pub/Sub topic for each customer and publish predictions there.

B. Use Cloud Functions triggered by the prediction model output to send emails.

C. Store predictions in Firestore and poll from a mobile app.

D. Build a notification system using Firebase. Register each user with a user ID on Firebase Cloud Messaging (FCM). When the model predicts a balance below $25, send a targeted notification via FCM.

**Answer: D**

> Firebase Cloud Messaging (FCM) is designed for large-scale, per-user push notifications to mobile devices.
> A: Creating a Pub/Sub topic per user is not scalable (millions of topics).
> B: Email is not a mobile push notification mechanism and doesn't scale efficiently for millions of users.
> C: Client-side polling is inefficient and increases battery/data usage.

---

## Q42

You have 500 MB of advertising campaign data streamed into BigQuery. You need to query the table and manipulate the results using pandas in an AI Platform Notebook. What is the most efficient approach?

A. Use the AI Platform Notebooks BigQuery cell magic (`%%bigquery`) to query the data and ingest results as a pandas DataFrame.

B. Export BigQuery data to Cloud Storage as CSV, then read it with pandas.

C. Use the BigQuery Python client library to run a query and convert results to a DataFrame.

D. Use Dataflow to extract BigQuery data and write to a local file for pandas.

**Answer: A**

> The `%%bigquery` magic command in AI Platform Notebooks directly executes SQL against BigQuery and returns results as a pandas DataFrame in one step.
> B: CSV export/import adds unnecessary steps and storage.
> C: The Python client library works but requires more boilerplate than the magic command.
> D: Dataflow is overkill for a single query in a notebook.

---

## Q43

You are building an ML model to predict car sales across different cities. You want features that capture city-specific relationships between car type and sales volume. Which feature engineering approach should you use?

A. Create a single feature by combining car type and city name as a string.

B. Use one-hot encoding for car type and city name separately.

C. Create a feature cross as the element-wise product of binned latitude, binned longitude, and one-hot encoded car type.

D. Embed latitude and longitude using a neural network layer.

**Answer: C**

> A feature cross of (binned latitude × binned longitude × one-hot car type) captures the joint relationship between location and car type, allowing the model to learn city-specific sales patterns.
> A: String concatenation creates high-cardinality categorical but loses numeric spatial relationships.
> B: Separate features can't capture interaction effects between location and car type.
> D: Neural embedding is more complex and requires significantly more data.

---

## Q44

A large technology company is modernizing their contact center. Incoming calls are transcribed via the Speech-to-Text API. You need to classify transcripts by product category to route calls correctly, while minimizing preprocessing and development time. What should you do?

A. Use the Cloud Natural Language API for entity extraction.

B. Use AutoML Natural Language to train a custom text classification model.

C. Build a custom LSTM classifier using TensorFlow.

D. Use regex rules to match product keywords in transcripts.

**Answer: B**

> AutoML Natural Language enables training custom text classification models with minimal code and preprocessing, ideal for domain-specific product classification.
> A: Cloud Natural Language API provides pre-built categories — not customizable to company-specific product categories.
> C: Custom LSTM requires significant development time.
> D: Regex is brittle and doesn't generalize to varied customer language.

---

## Q48

You are building a classification model. With very little effort, your model achieves 99% AUC ROC on the training set. What should you do next?

A. Deploy the model immediately since it achieves near-perfect accuracy.

B. Address potential data leakage by applying nested cross-validation during model training.

C. Collect more training data to validate the result.

D. Switch to a simpler model to reduce overfitting.

**Answer: B**

> 99% AUC ROC with minimal effort is a strong signal of data leakage — the model may be using target information not available at prediction time. Nested cross-validation creates properly isolated train/validation/test splits to provide an unbiased performance estimate.
> A: Deploying without investigating a suspiciously high metric is dangerous.
> C: More data won't fix leakage — the split methodology is the problem.
> D: The issue is likely leakage, not overfitting; simpler model doesn't address root cause.

---

## Q53

You are working on an NLP project to predict political affiliation from text. Your dataset contains many articles by the same authors. How should you distribute data across train/validation/test subsets while maintaining an 80/10/10 split?

A. Distribute articles randomly across subsets.

B. Distribute authors randomly across the train/validation/test subsets.

C. Put the most recent articles in the test set and older articles in train/validation.

D. Stratify by political affiliation across all subsets.

**Answer: B**

> Distributing authors randomly ensures all articles from a given author appear in only one subset. If the same author appears in both train and test, the model may learn author-specific writing style rather than generalizable signals — causing data leakage.
> A: Random article split allows the same author to appear in train and test.
> C: Time-based split is for time-series problems, not NLP author attribution.
> D: Stratification by label ensures class balance but doesn't prevent author-level leakage.

---

## Q54

You are building a text classifier using TensorFlow and Kubeflow Pipelines, and want to leverage existing resources efficiently. Which approach minimizes training time and infrastructure effort?

A. Train a custom TensorFlow model from scratch on Vertex AI.

B. Use AutoML Natural Language for classification.

C. Use an established pre-trained text classification model on AI Platform to perform transfer learning.

D. Deploy a custom BERT model on GKE with Kubeflow.

**Answer: C**

> Transfer learning from a pre-trained model on AI Platform leverages existing weights, dramatically reducing training time and data requirements while maintaining TensorFlow + Kubeflow Pipelines compatibility.
> A: Training from scratch wastes existing pre-trained resources.
> B: AutoML NL doesn't integrate with custom Kubeflow pipelines.
> D: Custom BERT on GKE requires significant infrastructure management.

---

## Q55

Your team has completed feature testing, data validation, model development, and infrastructure testing. Which additional production-readiness check should be performed before deployment?

A. Run additional unit tests on the model code.

B. Perform a load test on the serving infrastructure.

C. Ensure that model performance is monitored in production.

D. Validate data schemas one more time.

**Answer: C**

> Monitoring is the final pillar of ML production readiness. After data, model, and infrastructure are validated, you must establish model performance monitoring (prediction drift, data skew, latency) to catch issues after deployment.
> A/D: Already covered in earlier testing phases.
> B: Load testing is part of infrastructure testing, already completed.

---

## Q56

You are building a fraud detection model. Fraudulent transactions are rare. You want to maximize detection of fraudulent transactions while minimizing false positives. Which evaluation metric should you optimize?

A. Maximize AUC ROC.

B. Maximize F1 score.

C. Maximize the area under the precision-recall curve (AUC PR).

D. Maximize accuracy.

**Answer: C**

> AUC PR is the correct metric for imbalanced classification where the positive class (fraud) is rare. It focuses on the tradeoff between precision (minimizing false positives) and recall (maximizing fraud detection), without being influenced by the large number of true negatives.
> A: AUC ROC can appear inflated with imbalanced data because it includes true negatives.
> B: F1 is a single threshold metric; AUC PR evaluates across all thresholds.
> D: Accuracy is misleading with class imbalance — predicting "not fraud" always gives 99%+ accuracy.

---

## Q57

A company manages a video sharing website. You are building an ML model to predict which newly uploaded videos will be most popular, to prioritize them in recommendations. Which result indicates the model is successful?

A. The model predicts the absolute number of likes within 7 days.

B. The model maximizes the number of clicks on recommended videos.

C. The model predicts 95% of the most popular videos measured by watch time within 30 days of upload.

D. The model's predictions have a high Pearson correlation coefficient with actual popularity.

**Answer: C**

> Watch time within 30 days is a direct, meaningful measure of video popularity and viewer engagement quality.
> A: Absolute like counts are a proxy metric and not the direct goal.
> B: Optimizing for clicks encourages clickbait — high CTR but low watch time (misaligned metric).
> D: Pearson correlation measures linear relationship, not classification accuracy for top-K prediction.

---

## Q58

Your neural network has convergence issues during gradient optimization. The dataset contains numeric columns with very different ranges (e.g., age 0–100 vs. income 0–1,000,000). What should you do?

A. Increase the learning rate.

B. Apply feature normalization (representation transformation) to bring all features to a common scale.

C. Add more layers to the network.

D. Use a different optimizer.

**Answer: B**

> Features with different scales cause gradient descent to have an uneven loss landscape. Normalization (e.g., min-max scaling, Z-score) brings all features to a comparable scale, enabling stable and faster convergence.
> A: Increasing learning rate makes instability worse with unscaled features.
> C: More layers don't address the numeric scale mismatch.
> D: While some optimizers (Adam) are more robust to scale, normalization is the correct fix.

---

## Q59

Your data science team needs to rapidly experiment with multiple feature combinations, model architectures, and hyperparameters. You need to track accuracy metrics across experiments and query metrics programmatically over time with minimal manual effort. What should you do?

A. Use Kubeflow Pipelines to execute experiments and export metrics; query results using the Kubeflow Pipelines API.

B. Log metrics to Cloud Logging and use Log Explorer to query them.

C. Store metrics in BigQuery after each training run and query with SQL.

D. Use TensorBoard for visualization and manually export metrics.

**Answer: A**

> Kubeflow Pipelines provides a built-in experiment tracking UI, structured run management, and a Python API to programmatically query metrics across runs.
> B: Cloud Logging is not purpose-built for ML metric tracking or experiment comparison.
> C: Manual BigQuery logging requires significant boilerplate code per experiment.
> D: TensorBoard lacks a programmatic API for querying metrics across multiple experiments.

---

## Q60

A bank is building a random forest model for fraud detection. The dataset has 1% fraudulent transactions and 99% legitimate transactions. Which data transformation strategy would most likely improve classifier performance?

A. Downsample legitimate transactions to 50% of the dataset.

B. Use class weights to penalize misclassification of fraudulent transactions.

C. Oversample the fraudulent transactions 10 times.

D. Apply SMOTE to generate synthetic fraudulent examples.

**Answer: C**

> Oversampling the minority class (fraud) 10 times increases its representation in training data, helping the random forest learn fraud patterns that would otherwise be drowned out by legitimate transactions.
> A: Downsampling to 50% removes too much legitimate data and may hurt generalization.
> B: Class weights work well but the question asks for a data transformation strategy.
> D: SMOTE is also valid but not listed as the target answer here.
