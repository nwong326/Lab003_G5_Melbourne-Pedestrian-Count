# Melbourne Pedestrian Count Forecasting — AISE 4010 (Lab 003 Group 5)
Repository for dataset 9, "Melbourne Pedestrian Count"

## Members
- Nicholas Wong
- Alex Fernandes
- Ethan Wong
- Kayla-Jane Kanga

## 1. Problem Statement
Accurate short-term forecasting of urban foot traffic is essential for smart-city operations, including public transit scheduling, crowd management, municipal resource allocation, and retail staffing. However, city-level pedestrian counts exhibit complex multi-scale seasonality (daily rush-hour peaks, overnight lulls, and weekday vs. weekend shifts) alongside irregular spikes and long-term structural shifts.

In this project, we formulate univariate, one-step-ahead hourly time-series forecasting: given the past **24 hours** of pedestrian counts at a city sensor, predict the pedestrian count for the next hour. Under a single, leakage-free chronological evaluation protocol (60% train / 20% validation / 20% test), we systematically benchmark a traditional naive baseline against six deep learning architectures—MLP, 1D CNN, SimpleRNN, LSTM, TCN, and Transformer—to evaluate the trade-offs between forecasting accuracy, computational cost, and reliability.

---

## 2. Dataset & Source
* **Dataset:** Melbourne Pedestrian Counts (City of Melbourne Pedestrian Counting System)
* **Source:** [Zenodo — Melbourne Pedestrian Counts Dataset](https://zenodo.org/records/3898350)
* **Original Source:** [City of Melbourne - Open Data](https://web.archive.org/web/20200311101329/https://data.melbourne.vic.gov.au/Transport/Pedestrian-Counting-System-2009-to-Present-counts-/b2ak-trbp)
* **Coverage & Frequency:** Hourly pedestrian counts from **2009 to 2019** (1 observation per hour), originally updated on a monthly basis across 66 pedestrian sensor devices throughout Melbourne.
* **Selected Subset (Sensor 1):** Because the full multi-sensor dataset is massive and not all 66 sensors began recording in 2009, we isolated Sensor 1 (`T1`), which has been recording continuously since 2009 and provides the longest uninterrupted historical sequence (84,331 hourly observations).
* **CSV Structure:** The extracted Sensor 1 CSV contains three columns:
  * `series_name` — Sensor identifier (e.g., `T1`)
  * `start_timestamp` — Start timestamp of the sensor's recording
  * `data` — Recorded hourly pedestrian count

---

## 3. Setup & Environment
1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd Lab003_G5_Melbourne-Pedestrian-Count
   ```
2. **Create and activate a Python virtual environment** (recommended).
3. **Install dependencies:**
   Run the **`Setup & Dependencies`** installation cell at the top of `AISE4010_Project_Group5.ipynb` (which installs `numpy`, `pandas`, `plotly-express`, `nbformat`, `matplotlib`, `scikit-learn`, `keras`, `tensorflow`, and `optuna`).
4. **GPU Acceleration (Optional):** If running on a machine with a CUDA-compatible NVIDIA GPU, execute the **`For Utilizing GPU`** cell under `Setup & Dependencies` to verify GPU detection and enable memory growth.

---

## 4. Data Placement & Download
1. Download the Melbourne Pedestrian Counts dataset from [Zenodo (Record 3898350)](https://zenodo.org/records/3898350).
2. Extract the desired sensor series into a 3-column CSV (`series_name`, `start_timestamp`, `data`).
3. Place the CSV file in the same directory as the main notebook and rename it to **`pedestrian_counts_TX.csv`**, where `X` is the sensor number you wish to analyze. For this project, we used Sensor 1:
   ```text
   .
   ├── AISE4010_Project_Group5.ipynb
   ├── pedestrian_counts_T1.csv      <-- Place extracted Sensor 1 CSV here
   ├── README.md
   └── requirements.txt
   ```

---

## 5. Exact Run Order
The notebook is structured sequentially so that all cells can be executed top-to-bottom without modification.

### Fast Reproducibility Run (Skipping Hyperparameter Optimization)
Because exhaustive Grid Search and Optuna tuning take several hours, all winning hyperparameters have been hardcoded into each model's final training cell. To reproduce all final model results without re-running hyperparameter optimization (HPO), execute the notebook sections in the following exact order (referring to top-level headings unless otherwise specified):

1. **Top of Notebook**
   * `Setup & Dependencies` *(run `For Utilizing GPU` if your machine has an NVIDIA GPU)*
2. **Stage 1**
   * `Loading & Visualizing Dataset`
   * `Preprocessing`
   * `Baseline`
   * `MLP` *(`Training and Evaluating Optimized MLP`)*
   * `CNN` *(`Training and Evaluating Optimized CNN`)*
3. **Stage 2**
   * `RNN` *(`Training and Evaluating Optimized RNN`)*
   * `LSTM` *(`Training and Evaluating Optimized LSTM`)*
   * `TCN` *(`Training and Evaluating Optimized TCN`)*
4. **Stage 3**
   * `Transformer` *(run the cell defining the `AddPositionalEncoding` class, followed by `Training and Evaluating Optimized Transformer`)*
   * `Model Comparison and Final Model Selection`
   * `Evaluating Final Model`
   * `Additional Analysis components (Time/Frequency & Failure Analysis) and the lightweight Smoke Test cell.`

---

## 6. Expected Runtime

### System Specifications Used for Final Outputs
* **GPU:** NVIDIA GeForce RTX 3060 Ti (8 GB VRAM)
* **CPU:** AMD Ryzen 7 3700X
* **System Memory:** 32 GB DDR5 RAM (3600 MT/s)
* **Storage:** 512 GB NVMe SSD
* **Software Stack:** Python 3.14.4, TensorFlow 2.22.0-rc0

### Runtime Breakdown (Excluding Hyperparameter Optimization Cells)
| Stage | Notebook Section / Component | Expected Runtime (seconds) | 
| :--- | :--- | :---: | 
| **Setup** | Setup & Dependencies | 13.0 | 
| **Stage 1** | Data preprocessing, exploratory analysis, data split pipeline | 1.0 | 
| **Stage 1** | Baselines | 1.0 | 
| **Stage 1** | Optimized MLP *(1 min 58 s)* | 118.0 | 
| **Stage 1** | Optimized CNN *(3 min 7 s)* | 187.0 | 
|  | **Stage 1 Subtotal** *(5 min 7 s)* | **307.0** | 
| **Stage 2** | Optimized RNN *(1 hr 39 min 33 s)* | 5,973.0 | 
| **Stage 2** | Optimized LSTM *(11 min 4 s)* | 664.0 | 
| **Stage 2** | Optimized TCN *(10 min 31 s)* | 631.0 | 
|  | **Stage 2 Subtotal** *(2 hr 1 min 8 s)* | **7,268.0** | 
| **Stage 3** | Optimized Transformer *(5 min 39 s)* | 339.0 | 
| **Stage 3** | Model Comparison and Final Model Selection | 0.0 | 
| **Stage 3** | Evaluating Final Model *(7 min 11.8 s)* | 431.8 | 
| **Stage 3** | Additional Analysis Components *(6 min 47 s)* | 407.0 | 
|  | **Stage 3 Subtotal** *(19 min 37.8 s)* | **1,177.8** | 
| **Total** | **Full Notebook (Excluding HPO)** *(2 hr 26 min 5.8 s)* | **8,765.8** | 

> **Note on Full Runtime (Including All HPO Cells):** Re-running every Grid Search and Optuna hyperparameter tuning cell across all six model families adds several additional hours of compute time *(replace with exact total if timed, e.g., ~7+ hours total)*.