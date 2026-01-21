# Spatio-Temporal Disease Outbreak Forecasting 

A **climate-aware, district-level spatio-temporal deep learning framework** for forecasting vector-borne disease outbreaks in India by jointly modelling **temporal trends, spatial adjacency, and environmental drivers**.

This project delivers an **end-to-end pipeline**—from raw data preprocessing to advanced graph-based deep learning models—designed to support **early-warning public health decision-making**.

---

## Overview

Vector-borne diseases such as **Dengue, Malaria, Chikungunya, and Japanese Encephalitis** exhibit strong dependence on climatic conditions and spatial neighbourhood effects. Existing forecasting approaches typically treat regions independently and fail to capture:

- Climate-driven lag effects (2–6 weeks)
- Spatial diffusion across neighbouring districts
- Non-linear spatio-temporal interactions

This project addresses these limitations by integrating **ERA5 climate data**, **district-level epidemiology**, and **spatial graph/raster representations** within modern deep learning architectures.

---

## Key Features

 District-level weekly outbreak forecasting  
 Climate-aware modelling (temperature, rainfall, LAI)  
 Explicit spatial dependency modelling using graphs and grids  
 Comparative evaluation of multiple spatio-temporal deep learning models  
 Interpretable outputs: heatmaps, hotspots, trend analysis  

---

## Models Implemented

| Model | Description |
|-----|------------|
| **LSTM** | Captures temporal dynamics only |
| **LSTM–CA** | LSTM enhanced with Cellular Automata–based spatial diffusion |
| **ConvLSTM** | Raster-based spatial–temporal convolution |
| **GConvLSTM** | Graph convolution + LSTM for adjacency-aware learning |
| **GAST** | Graph Attention + GRU with adaptive neighbour influence |

---

## System Pipeline

### 1. Data Ingestion
- Epidemiological records (weekly cases, deaths)
- ERA5 climate variables (temperature, precipitation, LAI)

### 2. Preprocessing
- Missing-value imputation
- ISO-week temporal reconstruction
- Feature standardisation
- Geospatial validation

### 3. Spatial Representation
- 5-Nearest-Neighbour district adjacency graph
- 0.25° raster grid for convolution-based models

### 4. Feature Engineering
- 8-week sliding temporal windows
- Graph tensors and raster tensors

### 5. Model Training & Evaluation
- Metrics: RMSE, MAE, Spearman correlation, Precision@K

### 6. Visualisation
- Risk heatmaps
- Predicted hotspot trajectories

---

## Results Summary

| Model | RMSE ↓ |
|-----|--------|
| LSTM | 70.15 |
| LSTM–CA | 43.91 |
| ConvLSTM | **13.97** |
| GConvLSTM | 27.39 |
| **GAST** | **25.04** (Best balance of accuracy & spatial consistency) |

**Key Insight:**  
Incorporating spatial structure and climate lag effects is **critical** for reliable outbreak forecasting.

---

## Tech Stack

### Languages & Frameworks
- Python 3.8+
- PyTorch / TensorFlow

### Libraries
- **Data:** NumPy, Pandas  
- **Geospatial:** GeoPandas, Shapely, PySAL, libpysal, rasterio  
- **ML/DL:** scikit-learn  
- **Visualisation:** Matplotlib, Seaborn, contextily  

### Environment
- Jupyter Notebook / VS Code  
- GPU recommended for ConvLSTM and graph-based models

---

## License

This project is intended for **academic and research use**.  
Please cite appropriately if used in publications or derivative work.
