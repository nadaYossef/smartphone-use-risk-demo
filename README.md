# Smartphone Use Risk Demo

A Streamlit demo that runs a saved gradient-boosting classifier on self-reported smartphone-use habits. The percentage is the model’s score for the positive class. This is an exploratory machine-learning project and has no clinical validation.

## Run locally

Use Python 3.12 and start Streamlit from the repository root so it can find `gbc_model.pkl`.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt "scikit-learn==1.6.1"
python -m streamlit run app.py
```

The model was serialized with scikit-learn 1.6.1. Newer versions can fail to deserialize it.

## Try a prediction

1. Set daily screen time, social media time, gaming time, and sleep in the sidebar.
2. Enter notification and app-open counts, and select weekend status and gender.
3. Select **Generate My Risk Report**. The app computes usage ratios, aligns the feature vector to the saved classifier’s columns, and displays the model score.

A local Streamlit interaction test with the default values produced **0.7%** and the **Low** label. This verifies that the app can load the model and return a prediction for that example.

## Files and data

- `app.py` implements the Streamlit inputs, feature calculation, and prediction display.
- `gbc_model.pkl` is the classifier used by the app. The other saved artifacts are exploratory and are not required to launch it.
- The notebooks document exploratory analysis and model comparisons. The modeling notebook references the [Smartphone Usage and Addiction Analysis dataset](https://www.kaggle.com/datasets/nalisha/smartphone-usage-and-addiction-analysis-dataset).

The app uses fixed cutoffs for its display labels. The interaction test does not establish calibration, generalization, or demographic fairness.
