<div align="center">

<img src="Assets/banner.svg" alt="Network Intrusion Detection: deep learning on CIC-IDS2017" width="100%"/>

<br/>

[![Status: Complete](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Module](https://img.shields.io/badge/CM3015-Machine%20Learning%20%26%20Neural%20Networks-16a34a?style=for-the-badge)]()
[![Assessment](https://img.shields.io/badge/Assessment-Final-16a34a?style=for-the-badge)]()

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)]()
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)]()
[![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)]()
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)]()
[![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)]()
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)]()

**Can a neural network spot a cyberattack in 52 numbers about a network flow?**<br/>
A deep-learning intrusion detection system trained on 2.5 million real flows from CIC-IDS2017, built step by step with the *Deep Learning with Python* (DLWP 4.5) universal workflow.

[Results](#-results) •
[Security Calibration](#-security-calibration) •
[Experiments](#-experiments) •
[Architecture](#-the-champion-model) •
[Quick Start](#-quick-start)

</div>

<br/>

## ✦ At a Glance

<table>
<tr>
<td align="center" width="25%"><h2>2.52 M</h2><sub>network flows<br/>52 features each</sub></td>
<td align="center" width="25%"><h2>99.02 %</h2><sub>of attacks caught<br/>on unseen test data</sub></td>
<td align="center" width="25%"><h2>0.9998</h2><sub>ROC-AUC<br/>(PR-AUC 0.9994)</sub></td>
<td align="center" width="25%"><h2>98.96 %</h2><sub>test F1-score<br/>champion model</sub></td>
</tr>
</table>

<br/>

## 🏆 Results

<div align="center">
<img src="Assets/model-progression.png" alt="Model progression from a naive baseline to the champion network" width="100%"/>
</div>

<br/>

| Model | Architecture | Evaluated on | F1-score | Notes |
|---|---|:-:|:-:|---|
| Naive baseline | always predicts *benign* | validation | 0.0 % | 83.1 % accuracy, 0 attacks caught |
| Minimal network | Dense 32 · 5 epochs | validation | 93.3 % | precision 96.1 % · recall 90.5 % |
| Large network | 512 → 256 → 128, unregularised | test | 98.69 % | test loss 0.0153, overfits after epoch 27 |
| 🏆 **Champion** | **128 → 64**, retrained 46 epochs | **test** | **98.96 %** | **test loss 0.0115** · ROC-AUC 0.9998 |

- **Accuracy is a trap here.** 83 % of traffic is benign, so a model that never raises an alarm is "83 % accurate" while catching nothing. The study is judged on precision, recall and F1 instead.
- **Right-sizing beat regularisation.** Across the capacity, dropout and L2 experiments, simply choosing a medium network (128 → 64) generalised best, ahead of every dropout and L2 variant.
- **Smaller generalises better.** On the test set, the right-sized champion (15k parameters) beats the 13× larger network (191k) on both F1 (98.96 % vs 98.69 %) and loss (0.0115 vs 0.0153).

<details>
<summary><b>🔬 Forensic diagnostics: confusion matrix, ROC and precision–recall</b></summary>
<br/>
<img src="Assets/forensic-diagnostics.png" alt="Confusion matrix, ROC curve and precision-recall curve on the test set" width="100%"/>
<br/><br/>
<img src="Assets/test-showdown.png" alt="Test set showdown between the champion and the overfit model" width="100%"/>
</details>

<br/>

## 🛡️ Security Calibration

<div align="center">
<img src="Assets/threshold-tradeoff.png" alt="Threshold tuning: 0.50 vs 0.2855" width="100%"/>
</div>

<br/>

At the default threshold of **0.50**, the model misses **628** attacks out of 63,854. Lowering the threshold to **0.2855**, chosen from the precision–recall curve, lets through only **319**, half as many, at the cost of 881 extra false alarms. Recall rises from **99.02 % to 99.50 %**, while precision stays at **97.57 %**.

<details>
<summary><b>📊 Calibration dashboard from the notebook</b></summary>
<br/>
<img src="Assets/threshold-calibration.png" alt="Baseline vs security-priority confusion matrices" width="100%"/>
</details>

<br/>

## 🧪 Experiments

Every experiment uses the same controls: stratified 70 / 15 / 15 split, `StandardScaler` fitted on training data only, batch size 512, up to 50 epochs with early stopping (patience 5), and `RANDOM_SEED = 42`.

| | Experiment | What was varied | Finding |
|:-:|---|---|---|
| **6** | Forcing overfitting | 512 → 256 → 128, no regularisation, 35 epochs | Validation loss turns unstable after epoch 27 |
| **A** | Capacity sweep | Small 64→32 · **Medium 128→64** · Large 512→256→128 | Medium wins: val loss **0.0096**, val F1 **99.08 %** |
| **B** | Dropout × learning rate | dropout 0.2 / 0.4 / 0.6 × LR 1e-3 / 1e-4 | Best: dropout 0.2 at LR 1e-4, val F1 98.96 % |
| **C** | L2 penalty | λ = 1e-2 / 1e-3 / 1e-4 | Heavier penalties hurt. Best λ = 1e-4 still trails (val F1 95.72 %) |

<details>
<summary><b>📈 Experiment figures</b></summary>
<br/>
<img src="Assets/overfitting-curve.png" alt="High-capacity model bias-variance tradeoff" width="100%"/>
<br/><br/>
<img src="Assets/exp-a-capacity.png" alt="Experiment A: validation loss by architecture capacity" width="100%"/>
<br/><br/>
<img src="Assets/exp-b-dropout-lr.png" alt="Experiment B: dropout and learning rate" width="100%"/>
<br/><br/>
<p align="center"><img src="Assets/exp-c-l2.png" alt="Experiment C: L2 regularisation sensitivity" width="70%"/></p>
<img src="Assets/champion-selection.png" alt="Final champion selection dashboard" width="100%"/>
</details>

<br/>

## 🧠 The Champion Model

```mermaid
flowchart LR
    A["🌐 Network flow<br/>52 features"] --> B["⚖️ StandardScaler"]
    B --> C["Dense 128<br/>ReLU"]
    C --> D["Dense 64<br/>ReLU"]
    D --> E["Dense 1<br/>Sigmoid"]
    E --> F{"p ≥ threshold?"}
    F -- yes --> G["🚨 Attack"]
    F -- no --> H["✅ Benign"]
```

**Training:** Adam (lr 1e-3), binary cross-entropy, batch size 512. It's retrained for the optimal 46 epochs on train + validation combined (2,142,638 flows, 85 % of the data), then evaluated **once** on the untouched 15 % test set (378,113 flows).

<br/>

## 🚀 Quick Start

```bash
git clone https://github.com/naveenlabs/Network-Intrusion-Detection-Deep-Learning.git
cd Network-Intrusion-Detection-Deep-Learning
pip install -r requirements.txt
```

**Get the data (717 MB).** Download `cicids2017_cleaned.csv` from [**CICIDS2017: Cleaned & Preprocessed**](https://www.kaggle.com/datasets/ericanacletoribeiro/cicids2017-cleaned-and-preprocessed) on Kaggle and put it in `Data/`.

```bash
jupyter notebook Notebooks/Network_Intrusion_Detection_DLWP_Report.ipynb
```

> [!NOTE]
> The notebook **ships already executed**, so every result and dashboard is readable on GitHub without downloading the data. It finds the CSV in `Data/` or next to the notebook, and `.gitignore` stops the 717 MB file from ever being committed.

<br/>

## 📁 Repository Structure

```
Network-Intrusion-Detection-Deep-Learning/
├── Notebooks/
│   └── Network_Intrusion_Detection_DLWP_Report.ipynb   70 cells · 47 markdown · 23 code
├── Data/
│   └── README.md                                       download instructions
├── Assets/                                             README images
├── requirements.txt
└── LICENSE
```

<details>
<summary><b>📓 The DLWP 4.5 workflow, section by section</b></summary>
<br/>

1. **Defining the problem:** binary classification of 52 flow features, and the two deep-learning hypotheses
2. **Measure of success:** why accuracy is rejected for precision, recall and F1
3. **Evaluation protocol:** stratified hold-out validation with an untouched test set
4. **Preparing the data:** stratified 70/15/15 split, NaN/Inf integrity checks, leak-free scaling, tensor conversion
5. **Baselines:** the naive "always benign" trap vs a minimal 32-unit network
6. **Scaling up:** forcing a 191k-parameter network to overfit
7. **Systematic investigation:** capacity, dropout × learning rate, and L2 sweeps, then champion selection
8. **Final evaluation:** retraining, the test-set showdown, ROC/PR forensics and threshold calibration
9. **Conclusion** and **10. References**

</details>

<br/>

## 📚 Dataset

**CIC-IDS2017.** Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization.* ICISSP 2018. This project uses the cleaned and preprocessed Kaggle release: 52 features selected from the original 78, with 83.11 % benign and 16.89 % attack flows.

## 👤 Author

**Dhanarasu Naveen** · BSc Computer Science, University of London (via SIM Singapore)

## 📝 License

Released under the [MIT License](LICENSE).

<div align="center">
<br/>
<sub>Built for <b>CM3015 Machine Learning and Neural Networks</b> (final) · BSc Computer Science, University of London</sub><br/>
<sub>The midterm for this module → <a href="https://github.com/naveenlabs/Machine-Learning-Comparative-Analysis">Machine Learning Comparative Analysis</a></sub>
</div>
