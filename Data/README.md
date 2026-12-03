# Data

## CIC-IDS2017 · Cleaned & Preprocessed

The dataset (717 MB) is too large for GitHub, so it is downloaded separately from Kaggle.

### Download

1. Open [**CICIDS2017: Cleaned & Preprocessed**](https://www.kaggle.com/datasets/ericanacletoribeiro/cicids2017-cleaned-and-preprocessed) on Kaggle
2. Download `cicids2017_cleaned.csv`
3. Place it in this `Data/` folder (placing it next to the notebook in `Notebooks/` also works)
4. Run the notebook

The file is listed in `.gitignore`, so it will never be committed by accident.

### Dataset info

| | |
|---|---|
| Flow records | 2,520,751 |
| Features | 52 numerical flow features + `Attack Type` label |
| Task | Binary classification: `Normal Traffic` → Benign (0), every attack type → Attack (1) |
| Class balance | 83.11 % benign · 16.89 % attack |
| Source | Canadian Institute for Cybersecurity, CIC-IDS2017 ([Sharafaldin et al., 2018](https://www.unb.ca/cic/datasets/ids-2017.html)) |
