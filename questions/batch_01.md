# GMLE Question Bank — Batch 01

Source: Google official sample questions

---

## Q01

Your organization's marketing team wants to send biweekly scheduled emails to customers that are expected to spend above a variable threshold. This is the first ML use case for the marketing team, and you have been tasked with the implementation. After setting up a new Google Cloud project, you use Vertex AI Workbench to develop model training and batch inference with an XGBoost model on the transactional data stored in Cloud Storage. You want to automate the end-to-end pipeline that will securely provide the predictions to the marketing team, while minimizing cost and code maintenance. What should you do?

A. Create a scheduled pipeline on Vertex AI Pipelines that accesses the data from Cloud Storage, uses Vertex AI to perform training and batch prediction, and outputs a file in a Cloud Storage bucket that contains a list of all customer emails and expected spending.

B. Create a scheduled pipeline on Cloud Composer that accesses the data from Cloud Storage, copies the data to BigQuery, uses BigQuery ML to perform training and batch prediction, and outputs a table in BigQuery with customer emails and expected spending.

C. Create a scheduled notebook on Vertex AI Workbench that accesses the data from Cloud Storage, performs training and batch prediction on the managed notebook instance, and outputs a file in a Cloud Storage bucket that contains a list of all customer emails and expected spending.

D. Create a scheduled pipeline on Cloud Composer that accesses the data from Cloud Storage, uses Vertex AI to perform training and batch prediction, and sends an email to the marketing team's Gmail group email with an attachment that contains an encrypted list of all customer emails and expected spending.

**Answer: A**

> A: Vertex AI Pipelines and Cloud Storage are cost-effective and secure. The marketing team can update pipeline/schedule parameters from the console — minimal code interactions.
> B: Cloud Composer is always-on, not cost-efficient for a single pipeline.
> C: Marketing team must enter the Workbench instance to update parameters — does not minimize code interactions.
> D: Cloud Composer is always-on. Sending PII via email is not recommended.

---

## Q02

You have developed a very large network in TensorFlow Keras that is expected to train for multiple days. The model uses only built-in TensorFlow operations to perform training with high-precision arithmetic. You want to update the code to run distributed training using tf.distribute.Strategy and configure a corresponding machine instance in Compute Engine to minimize training time. What should you do?

A. Select an instance with an attached GPU, and gradually scale up the machine type until the optimal execution time is reached. Add MirroredStrategy to the code, and create the model in the strategy's scope with batch size dependent on the number of replicas.

B. Create an instance group with one instance with attached GPU, and gradually scale up the machine type until the optimal execution time is reached. Add TF_CONFIG and MultiWorkerMirroredStrategy to the code, create the model in the strategy's scope, and set up data autosharding.

C. Create a TPU virtual machine, and gradually scale up the machine type until the optimal execution time is reached. Add TPU initialization at the start of the program, define a distributed TPUStrategy, and create the model in the strategy's scope with batch size and training steps dependent on the number of TPUs.

D. Create a TPU node, and gradually scale up the machine type until the optimal execution time is reached. Add TPU initialization at the start of the program, define a distributed TPUStrategy, and create the model in the strategy's scope with batch size and training steps dependent on the number of TPUs.

**Answer: B**

> A: MirroredStrategy only supports multiple GPUs on one instance — less performant than multi-instance.
> B: GPUs are correct for high-precision arithmetic. Multi-instance allows maximum flexibility. Starting with one worker is valid if gradient sync overhead is too high (equivalent to MirroredStrategy).
> C: TPUs are NOT recommended for high-precision arithmetic. TPUs are for models that train for weeks or months.
> D: Same issue as C. TPU nodes are also legacy/not recommended.

---

## Q03

You developed a tree model based on an extensive feature set of user behavioral data. The model has been in production for 6 months. New regulations were just introduced that require anonymizing personally identifiable information (PII), which you have identified in your feature set using the Cloud Data Loss Prevention API. You want to update your model pipeline to adhere to the new regulations while minimizing a reduction in model performance. What should you do?

A. Redact the features containing PII data, and train the model from scratch.

B. Mask the features containing PII data, and tune the model from the last checkpoint.

C. Use key-based hashes to tokenize the features containing PII data, and train the model from scratch.

D. Use deterministic encryption to tokenize the features containing PII data, and tune the model from the last checkpoint.

**Answer: C**

> A: Removing features breaks referential integrity and likely causes a performance drop.
> B: Masking does not enforce referential integrity. Also, tuning an existing model is not recommended because it may have memorized sensitive information.
> C: Hashing is irreversible (anonymization guaranteed) and maintains referential integrity — no expected performance drop.
> D: Deterministic encryption is reversible — does not satisfy anonymization requirements. Tuning existing model also not recommended.

---

## Q04

You need to train an object detection model to identify bounding boxes around Post-it Notes® in an image. Post-it Notes can have a variety of background colors and shapes. You have a dataset with 1000 images with a maximum size of 1.4MB and a CSV file containing annotations stored in Cloud Storage. You want to select a training method that reliably detects Post-it Notes of any relative size in the image and that minimizes the time to train a model. What should you do?

A. Use the Cloud Vision API in Vertex AI with OBJECT_LOCALIZATION type, and filter the detected objects that match the Post-it Note category only.

B. Upload your dataset into Vertex AI. Use Vertex AI AutoML Vision Object Detection with accuracy as the optimization metric, early stopping enabled, and no training budget specified.

C. Write a Python training application that trains a custom vision model on the training set. Autopackage the application, and configure a custom training job in Vertex AI.

D. Write a Python training application that performs transfer learning on a pre-trained neural network. Autopackage the application, and configure a custom training job in Vertex AI.

**Answer: B**

> A: Cloud Vision API OBJECT_LOCALIZATION is not reliable for detecting small objects of a custom category.
> B: AutoML minimizes training time (codeless), and detects bounding boxes down to 1% of image side length — including tiny objects (8–32 px).
> C/D: Custom training requires more development time. AutoML already achieves state-of-the-art even on tiny objects.

---

## Q05

You used Vertex AI Workbench notebooks to build a model in TensorFlow. The notebook i) loads data from Cloud Storage, ii) uses TensorFlow Transform to pre-process data, iii) uses built-in TensorFlow operators to define a sequential Keras model, iv) trains and evaluates the model with model.fit() on the notebook instance, and v) saves the trained model to Cloud Storage for serving. You want to orchestrate the model retraining pipeline to run on a weekly schedule while minimizing cost and implementation effort. What should you do?

A. Add relevant parameters to the notebook cells and set a recurring run in Vertex AI Workbench.

B. Use TensorFlow Extended (TFX) with Google Cloud executors to define your pipeline, and automate the pipeline to run on Cloud Composer.

C. Use Kubeflow Pipelines SDK with Google Cloud executors to define your pipeline, and use Vertex AI Pipelines to automate the pipeline to run.

D. Separate each cell in the notebook into a containerised application and use Cloud Workflows to launch each application.

**Answer: C**

> A: No alerting in Workbench — must log in weekly to check status. Does not minimize monitoring effort.
> B: Cloud Composer lacks ML-specific monitoring and is not cost-efficient for a single pipeline.
> C: Kubeflow Pipelines SDK is best practice for modular AI pipeline orchestration on GCP.
> D: More effort than Vertex AI Pipelines and not a best practice for ML pipelines.

---

## Q06

You need to develop an online model prediction service that accesses pre-computed near-real-time features and returns a customer churn probability value. The features are saved in BigQuery and updated hourly using a scheduled query. You want this service to be low latency and scalable and require minimal maintenance. What should you do?

A. 1. Configure Vertex AI Feature Store to automatically import features from BigQuery, and serve them to the model. 2. Deploy the prediction model as a custom Vertex AI endpoint, and enable automatic scaling.

B. 1. Configure a Cloud Run function that exports features from BigQuery to Memorystore. 2. Use a custom container on Google Kubernetes Engine to deploy a service that performs feature lookup from Memorystore and performs inference with an in-memory model.

C. 1. Configure a Cloud Run function that exports features from BigQuery to Vertex AI Feature Store. 2. Use the online service API from Vertex AI Feature Store to perform feature lookup. Deploy the model as a custom prediction endpoint in Vertex AI, and enable automatic scaling.

D. 1. Configure a Cloud Run function that exports features from BigQuery to Vertex AI Feature Store. 2. Use a custom container on Google Kubernetes Engine to deploy a service that performs feature lookup from Vertex AI Feature Store's online serving API and performs inference with an in-memory model.

**Answer: A**

> A: Vertex AI Feature Store with direct BigQuery import is fully managed — low latency, scalable, minimal maintenance.
> B: GKE increases maintenance. Feature lookup + inference can be done in Cloud Function.
> C: Feature Store is not as low-latency as Memorystore. Also, Cloud Run intermediary is unnecessary.
> D: GKE increases maintenance. Same latency issue as C.

---

## Q07

You are logged into the Vertex AI Pipeline UI and noticed that an automated production TensorFlow training pipeline finished three hours earlier than a typical run. You do not have access to production data for security reasons, but you have verified that no alert was logged in any of the ML system's monitoring systems and that the pipeline code has not been updated recently. You want to assure the quality of the pipeline results as quickly as possible so you can determine whether to deploy the trained model. What should you do?

A. Use Vertex AI TensorBoard to check whether the training metrics converge to typical values. Verify pipeline input configuration and steps have the expected values.

B. Upgrade to the latest version of the Vertex SDK and re-run the pipeline.

C. Determine the trained model's location from the pipeline's metadata in Vertex ML Metadata, and compare the trained model's size to the previous model.

D. Request access to production systems. Get the training data's location from the pipeline's metadata in Vertex ML Metadata, and compare data volumes of the current run to the previous run.

**Answer: A**

> A: TensorBoard gives a complete overview of loss/accuracy convergence. Verifying input config covers other potential causes.
> B: Re-running without diagnosis wastes time and doesn't confirm quality.
> C: Model size alone is not sufficient to determine safe deployment.
> D: Data is the most probable cause but not the only one. Access requests take time and are less secure.

---

## Q08

You recently developed a custom ML model that was trained in Vertex AI on a post-processed training dataset stored in BigQuery. You used a Cloud Run container to deploy the prediction service. The service performs feature lookup and pre-processing and sends a prediction request to a model endpoint in Vertex AI. You want to configure a comprehensive monitoring solution for training-serving skew that requires minimal maintenance. What should you do?

A. Create a Model Monitoring job for the Vertex AI endpoint that uses the training data in BigQuery to perform training-serving skew detection and uses email to send alerts. When an alert is received, use the console to diagnose the issue.

B. Update the model hosted in Vertex AI to enable request-response logging. Create a Data Studio dashboard that compares training data and logged data for potential training-serving skew and uses email to send a daily scheduled report.

C. Create a Model Monitoring job for the Vertex AI endpoint that uses the training data in BigQuery to perform training-serving skew detection and uses Cloud Logging to send alerts. Set up a Cloud Run function to initiate model retraining that is triggered when an alert is logged.

D. Update the model hosted in Vertex AI to enable request-response logging. Schedule a daily DataFlow Flex job that uses TensorFlow Data Validation to detect training-serving skew and uses Cloud Logging to send alerts. Set up a Cloud Run function to initiate model retraining that is triggered when an alert is logged.

**Answer: A**

> A: Vertex AI Model Monitoring is fully managed — minimal maintenance by definition. Console diagnostics are recommended because skew can have multiple causes requiring manual review.
> B: Custom dashboard requires updates for any schema change — not minimal maintenance.
> C: Auto-retraining does not necessarily fix skew (e.g., pre-processing logic differences cause skew regardless of retraining).
> D: Multiple custom components = high maintenance. Same retraining issue as C.

---

## Q09

You recently developed a classification model that predicts which customers will be repeat customers. Before deploying the model, you perform post-training analysis on multiple data slices and discover that the model is under-predicting for users who are more than 60 years old. You want to remove age bias while maintaining similar offline performance. What should you do?

A. Perform correlation analysis on the training feature set against the age column, and remove features that are highly correlated with age from the training and evaluation sets.

B. Review the data distribution for each feature against the bucketized age column for the training and evaluation sets, and introduce preprocessing to even irregular feature distributions.

C. Configure the model to support explainability, and modify the input-baselines to include min and max age ranges.

D. Apply a calibration layer at post-processing that matches the prediction distributions of users below and above 60 years old.

**Answer: B**

> A: Removing features could lead to large drops in offline performance.
> B: Addresses bias at the data level — the root cause. Useful steps: filling nulls, bucketizing, clipping outliers, sampling, or collecting new data.
> C: Modifying input baselines only adjusts explainability, not offline model performance.
> D: A brittle post-hoc fix that addresses symptoms, not causes. May introduce implicit bias.

---

## Q10

You downloaded a TensorFlow language model pre-trained on a proprietary dataset by another company, and you tuned the model with Vertex AI Training by replacing the last layer with a custom dense layer. The model achieves the expected offline accuracy; however, it exceeds the required online prediction latency by 20ms. You want to reduce latency while minimizing the offline performance drop and modifications to the model before deploying the model to production. What should you do?

A. Apply post-training quantization on the tuned model, and serve the quantized model.

B. Apply knowledge distillation to train a new, smaller "student" model that mimics the behavior of the larger, fine-tuned model.

C. Use pruning to tune the pre-trained model on your dataset, and serve the pruned model after stripping it of training variables.

D. Use clustering to tune the pre-trained model on your dataset, and serve the clustered model after stripping it of training variables.

**Answer: A**

> A: Post-training quantization reduces latency without re-training. Minimal performance drop.
> B: Knowledge distillation trains a whole new model — significant modifications.
> C: Pruning requires fine-tuning the whole model on the custom dataset — performance drop risk.
> D: Clustering requires fine-tuning. Also, clustering helps compress size but does NOT reduce latency.

---

## Q11

You have a dataset that is split into training, validation, and test sets. All the sets have similar distributions. You have sub-selected the most relevant features and trained a neural network. TensorBoard plots show the training loss oscillating around 0.9, with the validation loss higher than the training loss by 0.3. You want to update the training regime to maximize the convergence of both losses and reduce overfitting. What should you do?

A. Decrease the learning rate to fix the validation loss, and increase the number of training epochs to improve the convergence of both losses.

B. Decrease the learning rate to fix the validation loss, and increase the number and dimension of the layers in the network to improve the convergence of both losses.

C. Introduce L1 regularization to fix the validation loss, and increase the learning rate and the number of training epochs to improve the convergence of both losses.

D. Introduce L2 regularization to fix the validation loss.

**Answer: D**

> A: Changing learning rate alone does not reduce overfitting. More epochs won't help significantly.
> B: Changing learning rate alone does not reduce overfitting.
> C: Increasing learning rate risks training instability. L1 is less helpful when only relevant features are used. More epochs won't help significantly.
> D: L2 regularization prevents overfitting. Increasing model complexity boosts predictive ability, which is expected to improve loss convergence when underfitting.

---

## Q12

You recently used Vertex AI Prediction to deploy a custom-trained model in production. The automated re-training pipeline made available a new model version that passed all unit and infrastructure tests. You want to define a rollout strategy for the new model version that guarantees an optimal user experience with zero downtime. What should you do?

A. Release the new model version in the same Vertex AI endpoint. Use traffic splitting in Vertex AI Prediction to route a small random subset of requests to the new version and, if the new version is successful, gradually route the remaining traffic to it.

B. Release the new model version in a new Vertex AI endpoint. Update the application to send all requests to both Vertex AI endpoints, and log the predictions from the new endpoint. If the new version is successful, route all traffic to the new application.

C. Deploy the current model version with an Istio resource in Google Kubernetes Engine, and route production traffic to it. Deploy the new model version, and use Istio to route a small random subset of traffic to it. If the new version is successful, gradually route the remaining traffic to it.

D. Install Seldon Core and deploy an Istio resource in Google Kubernetes Engine. Deploy the current model version and the new model version using the multi-armed bandit algorithm in Seldon to dynamically route requests between the two versions before eventually routing all traffic over to the best-performing version.

**Answer: B**

> A: Canary deployment may affect user experience even on a small subset of users.
> B: Shadow deployment — all requests are served by the current model. The new model only receives mirrored traffic and logs predictions (not served to users). Zero impact on user experience.
> C: Canary via Istio still affects some users. Also risks downtime when switching between services.
> D: Multi-armed bandit exposes some users to the new model. Risks downtime when switching.

---

## Q13

You work as an analyst at a large banking firm. You are developing a robust, scalable ML pipeline to train several regression and classification models. Your primary focus for the pipeline is model interpretability. You want to productionize the pipeline as quickly as possible. What should you do?

A. Use Tabular Workflow for Wide & Deep through Vertex AI Pipelines to jointly train wide linear models and deep neural networks.

B. Use Cloud Composer to build the training pipelines for custom deep learning-based models.

C. Use Google Kubernetes Engine to build a custom training pipeline for XGBoost-based models.

D. Use Tabular Workflow for TabNet through Vertex AI Pipelines to train attention-based models.

**Answer: D**

> A: Wide & Deep is optimized for memorization/generalization (e.g., recommendations), not interpretability. Deep learning models are generally not preferred for interpretability.
> B: Cloud Composer is not the right tool for fast ML pipeline production. Deep learning = low interpretability.
> C: Building on GKE from scratch takes a long time.
> D: TabNet uses sequential attention — promotes interpretability. Tabular Workflows is fully managed, scalable, supports regression and classification.

---

## Q14

You are developing a custom image classification model in Python. You plan to run your training application on Vertex AI. Your input dataset contains several hundred thousand small images. You need to determine how to store and access the images for training. You want to maximize data throughput and minimize training time while reducing the amount of additional code. What should you do?

A. Store image files in Cloud Storage, and access them directly.

B. Store image files in Cloud Storage, and access them by using serialized records.

C. Store image files in Cloud Filestore, and access them by using serialized records.

D. Store image files in Cloud Filestore, and access them directly by using an NFS mount point.

**Answer: C**

> A: Cloud Storage has connection overhead when accessing many small files individually.
> B: Serialized records (TFRecords, WebDatasets) are faster than individual files, but Cloud Storage is still slower than Filestore for file access.
> C: Filestore is faster than Cloud Storage for file access. Serialized records further improve throughput. Throughput ranking: Filestore+serialized > GCS+serialized > Filestore direct > GCS direct.
> D: Filestore direct access is faster than Cloud Storage, but serialized records are still faster than individual file I/O.

---

## Q15

Your company manages an ecommerce website. You developed an ML model that recommends additional products to users in near real time based on items currently in the user's cart. The workflow will include the following processes:
1. The website will send a Pub/Sub message with the relevant data, and then receive a message with the prediction from Pub/Sub.
2. Predictions will be stored in BigQuery.
3. The model will be stored in a Cloud Storage bucket and will be updated frequently.

You want to minimize prediction latency and the effort required to update the model. How should you reconfigure the architecture?

A. Write a Cloud Run function that loads the model into memory for prediction. Configure the function to be triggered when messages are sent to Pub/Sub.

B. Expose the model as a Vertex AI endpoint. Write a custom DoFn in a Dataflow job that calls the endpoint for prediction.

C. Use the RunInference API with WatchFilePattern in a Dataflow job that wraps around the model and serves predictions.

D. Create a pipeline in Vertex AI Pipelines that performs preprocessing, prediction, and postprocessing. Configure the pipeline to be triggered by a Cloud Run function when messages are sent to Pub/Sub.

**Answer: C**

> A: Cloud Functions has limitations on request rate and model size.
> B: Calling an external endpoint from Dataflow adds network latency.
> C: RunInference API loads the model locally in Dataflow workers — lowest latency. WatchFilePattern automatically reloads the model when the file in Cloud Storage changes — no redeployment needed.
> D: Provisioning Vertex AI Pipelines per request adds significant latency.
