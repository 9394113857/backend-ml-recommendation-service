# AI Model Lab — Recommendation Service Boundary

**Status:** Scope clarification only. No recommendation endpoint, schema or model change is proposed.

The initial AI Model Lab is a user-controlled image-classification workspace. It does not need product recommendation records, recommendation ranking or recommendation model training.

Keep recommendation-service data and model lifecycle independent from temporary image projects. Do not store uploaded training images or temporary image-classifier artifacts in recommendation tables.

A future integration may allow an explicitly selected, retained model to inform product discovery, but it must be designed separately with a clear user-facing purpose and consent, verified user/project ownership, documented model input/output contract, product-service data as authority for product details/price/availability, and evaluation/monitoring/rollback controls.

The temporary MVP must not silently promote user-trained models into recommendation production.
