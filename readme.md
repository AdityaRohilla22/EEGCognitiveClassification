# EEG Cognitive State Classification using Linear SVM

This project implements an electroencephalogram (EEG) feature classification model based on the methodology outlined in [Insert Research Paper Name/Link]. It classifies Power Spectral Density (PSD) data into four distinct cognitive states (Levels 0 through 3).

# Overview
The model processes high-dimensional EEG data and applies a Support Vector Machine (LinearSVC) to classify the cognitive levels. 

* **Dataset:** Extracted PSD features `.npy` arrays.
* **Preprocessing:** `StandardScaler` applied across 15,311 features.
* **Model:** `scikit-learn` LinearSVC (C=0.1, max_iter=10000).

# Results
The model achieved an overall accuracy of **84.2%** across 1,557 test samples.

| Class | Precision | Recall | F1-Score |
| **Level 0** | 0.85 | 0.84 | 0.85 |
| **Level 1** | 0.86 | 0.89 | 0.88 |
| **Level 2** | 0.81 | 0.77 | 0.79 |
| **Level 3** | 0.80 | 0.73 | 0.76 |

## How to Run
1. Clone the repository: `git clone https://github.com/adityarohilla/[repo-name].git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the inference script: `python inference.py --input sample_psd.npy`
