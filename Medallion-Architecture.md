# Medallion Architecture Implementation

VisionPipeline treats computer vision as a high-fidelity data engineering problem. We use the **Medallion Architecture** to separate concerns:

## Bronze Layer (Raw)
- **Ingestion**: 0.0.0.0 bind on RTSP/Webcam/Sim frames.
- **Goal**: Rapid capture, source of truth preservation.
- **Integrity**: Timestamps and frame metadata are preserved for downstream audit.

##  Silver Layer (Cleaned & Enriched)
- **Engine**: YOLOv8-Nano (Optimized for inference latency) + DeepSORT (Temporal coherence).
- **Goal**: High-fidelity detection events and cross-frame tracking.
- **Normalization**: Standardized JSON format for all detections, irrespective of original source.

##  Gold Layer (Aggregated Metrics)
- **Engine**: PSI (Population Stability Index) aggregator.
- **Goal**: Real-time KPIs for business intelligence.
- **Destination**: TimescaleDB hypertables for time-series analysis in Grafana.

---
*Copyright © 2025 Selma Haci. All rights reserved.*
