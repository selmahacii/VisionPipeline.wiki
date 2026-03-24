# Model Drift & PSI Monitoring

VisionPipeline prevents **Model Decay** (degradation of model performance in production) through automated **Population Stability Index (PSI)** calculation.

## What is PSI?
The PSI is a statistical formula used to measure how much a model’s input distribution has changed from its training distribution. 

###  Formula
`PSI = Σ (Actual % - Expected %) * ln(Actual % / Expected %)`

VisionPipeline calculates this score in real-time across the streaming dataset. 

##  Drift Thresholds & Actions
| PSI Score | Status | Required Action |
| --- | --- | --- |
| < 0.1 | Stable | None. Model is highly reliable. |
| 0.1 - 0.25 | Noticeable | Monitor closely. Minor drift detected. |
| > 0.25 | Critical | **AUTO-RETRAIN**. The Vision Core triggers an Airflow DAG to retrain the model. |

##  Automated Retraining Flow
1. **Detection**: PSI score exceeds 0.25 in the Gold Layer.
2. **Alert**: Triggered in the Alerts View of the Dashboard.
3. **Orchestration**: Airflow Worker pulls the last 10,000 frames from the Bronze/Silver layers.
4. **Training**: New YOLOv8 model trained with latest production data.
5. **Deployment**: Model registered in MLflow and hot-swapped into the streaming processor.

---
*Copyright © 2025 Selma Haci. All rights reserved.*
