# Urban-Reasoning

> **Current MVP:** Sentinel-2 L2A → Prithvi-EO v1 → spectral indices + latent representation change → structured evidence → Qwen3 tool orchestration and interpretation.

## 1. Project status

The current implementation has successfully demonstrated:

- Sentinel-2 data access through the **Copernicus Data Space Ecosystem (CDSE)**;
- Sentinel-2 L2A patch retrieval through the Sentinel Hub Process API;
- GPU inference with the TerraTorch Prithvi backbone (**Prithvi-EO v1**);
- temporal GeoFM embeddings with shape `[1, 3, 768]`;
- NDVI, NDMI, and EVI temporal statistics;
- latent-space cosine and L2 change metrics;
- structured evidence generation;
- Qwen3 tool calling through Ollama;
- evidence-grounded natural-language interpretation.

---

# 2. User interface

The Gradio application currently exposes three tabs.

## 2.1 Find data

Purpose:

- search CDSE/STAC;
- inspect actual Sentinel-2 acquisitions;
- inspect acquisition dates;
- inspect cloud-cover metadata;
- inspect available assets.

## 2.2 Deterministic analysis

Purpose:

- accept exactly three acquisition dates;
- retrieve Sentinel-2 data;
- preprocess inputs;
- run Prithvi;
- calculate spectral indices;
- calculate embedding change;
- construct structured evidence.

## 2.3 Agent
Prompt: "Investigate urban heat island for bbox between 2026-06-01 and 2026-07-31."

Purpose:

- accept a natural-language EO request;
- let Qwen3 select high-level tools;
- execute deterministic EO analysis;
- present a tool trace;
- generate an evidence-grounded interpretation.



---
# 4. Repository structure

The important logical structure is:

```text
urban-reasoning/
│
├── agent/
│   ├── agent.py
│   ├── prompts.py
│   └── tool_registry.py
│
├── analysis/
│   ├── temporal.py
│   ├── embedding_change.py
│   └── ...
│
├── data/
│   ├── cdse_auth.py
│   ├── stac_client.py
│   ├── sentinel2.py
│   └── preprocessing.py
│
├── models/
│   ├── prithvi.py
│   ├── temporal_encoder.py
│   ├── embeddings.py
│   └── evidence.py
│
├── tools/
│   ├── cdse_tools.py
│   ├── geofm_tools.py
│   ├── analysis_tools.py
│   ├── physics_tools.py
│   ├── evidence_tools.py
│   ├── agent_tools.py
│   └── pipeline.py
│
├── tests/
│   └── ...
│
├── app.py
├── requirements.txt
├── pyproject.toml
└── README.md
```
