# 🫁 AI for Health — Sleep Breathing Irregularity Detection
### SRIP 2026 | Health Sensing Assignment

---

## 📌 Project Overview

This project focuses on detecting **breathing irregularities during sleep** (such as Apnea and Hypopnea) using overnight physiological signals collected from 5 participants. The pipeline covers signal visualization, preprocessing, dataset creation, and classification using a 1D CNN model.

---

## 📂 Directory Structure

```
Project Root/
│
├── Data/
│   ├── AP01/
│   │   ├── nasal_airflow.txt
│   │   ├── thoracic_movement.txt
│   │   ├── spo2.txt
│   │   ├── flow_events.csv
│   │   └── sleep_profile.csv
│   ├── AP02/
│   └── ...
│
├── Visualizations/
│   ├── AP01_visualization.pdf
│   └── ...
│
├── Dataset/
│   ├── breathing_dataset.csv
│   └── sleep_stage_dataset.csv
│
├── models/
│   ├── cnn_model.py
│   └── conv_lstm_model.py
│
├── scripts/
│   ├── vis.py
│   ├── create_dataset.py
│   └── train_model.py
│
├── README.md
├── requirements.txt
└── report.pdf
```

---

## 📊 Dataset

Each participant folder contains:

| File | Description | Sampling Rate |
|---|---|---|
| `nasal_airflow.txt` | Nasal airflow signal | 32 Hz |
| `thoracic_movement.txt` | Chest movement signal | 32 Hz |
| `spo2.txt` | Blood oxygen saturation | 4 Hz |
| `flow_events.csv` | Annotated breathing events (Apnea, Hypopnea) | — |
| `sleep_profile.csv` | Sleep stage annotations over time | — |

> All signals span an 8-hour overnight recording session.

---

## ⚙️ Pipeline

### 1. Visualization (`scripts/vis.py`)

Generates a multi-panel PDF plot for a given participant showing:
- Nasal Airflow, Thoracic Movement, and SpO₂ over the full 8-hour session
- Annotated breathing events overlaid on the signals

**Usage:**
```bash
python scripts/vis.py -name "Data/AP01"
```
Output is saved to `Visualizations/AP01_visualization.pdf`.

---

### 2. Preprocessing & Dataset Creation (`scripts/create_dataset.py`)

Steps performed:
- **Bandpass filtering** — retains breathing frequency range (0.17 Hz – 0.4 Hz) using SciPy/NumPy/PyWavelets
- **Windowing** — splits signals into 30-second windows with 50% overlap
- **Labeling** — assigns event labels to windows based on >50% overlap with annotated events; otherwise labels as `Normal`
- Saves processed dataset to the `Dataset/` directory

**Usage:**
```bash
python scripts/create_dataset.py -in_dir "Data" -out_dir "Dataset"
```

---

### 3. Model Training & Evaluation (`scripts/train_model.py`)

- Trains a **1D CNN** model on the labeled 30-second windows
- Evaluated using **Leave-One-Participant-Out Cross-Validation** (5 folds)
- Each fold: train on 4 participants, test on the remaining 1

**Metrics reported:**
- Accuracy
- Precision
- Recall
- Confusion Matrix

**Usage:**
```bash
python scripts/train_model.py
```

---

## 🧠 Models

| Model | File | Description |
|---|---|---|
| 1D CNN | `models/cnn_model.py` | Convolutional model for time-series classification |
| Conv-LSTM | `models/conv_lstm_model.py` | Hybrid convolutional-recurrent model |

---

## 🔧 Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt
```

---

## 📦 Requirements

Key libraries used (see `requirements.txt` for full list):

```
numpy
pandas
scipy
matplotlib
pywavelets
scikit-learn
tensorflow / torch
```

---

## 📈 Results

| Fold (Test Participant) | Accuracy | Precision | Recall |
|---|---|---|---|
| AP01 | — | — | — |
| AP02 | — | — | — |
| AP03 | — | — | — |
| AP04 | — | — | — |
| AP05 | — | — | — |
| **Average** | — | — | — |

> Results will be updated upon completion of training runs.

---

## 📝 Notes

- This project was completed as part of the **SRIP 2026 AI for Health** selection task.
- AI tools were used to assist with parts of the code. All code has been reviewed, understood, and can be explained in full during evaluation, in accordance with the assignment guidelines.

---

## 👤 Author

**[Your Name]**  
[Your Email] | [GitHub Profile]
