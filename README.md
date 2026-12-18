# Smartphone Use Risk Demo

A Streamlit app that uses a saved gradient-boosting classifier to explore how self-reported smartphone usage relates to a dataset label. The app converts sidebar inputs into engineered features and shows the model’s positive-class score and a display category.

## Run locally

Use Python 3.12 and start the app from the repository root so it can find the serialized model.

```bash
git clone https://github.com/nadaYossef/smartphone-use-risk-demo.git
cd smartphone-use-risk-demo
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt "scikit-learn==1.6.1"
python -m streamlit run app.py
```

On Windows, activate the environment with `.venv\Scripts\Activate.ps1`. The app loads `gbc_model.pkl` with Joblib. Use scikit-learn 1.6.1, the version recorded in the saved classifier.

## Try the demo

1. Enter total daily screen time, time spent on social media and gaming, and typical sleep.
2. Enter daily notification and app-open counts, set weekend status, and choose a gender option.
3. Select **Generate My Risk Report** to see the model score.

| Example input | Value |
| --- | --- |
| Daily screen time, social media, gaming | 5 h, 2 h, 0.5 h |
| Sleep | 7 h |
| Notifications and app opens | 50 and 30 |
| Weekend and gender | No, Female |

The app shows the model's score and a Low / Moderate / High category for these inputs. An earlier version of this README quoted a score of 0.7% here; it was not re-checked against the current model file, so it has been removed.

## How it works

The app calculates ratios such as social media time per screen hour, notifications per screen hour, and screen time relative to sleep. It constructs a one-row DataFrame in the order required by the fitted classifier. Feature names absent from the app's input mapping receive zero. The UI displays the classifier's positive-class probability as a percentage, with **Low** below 35%, **Moderate** from 35% to below 70%, and **High** from 70% upward.

### From inputs to score

```mermaid
flowchart TD
  A[Usage and sleep inputs] --> B[Feature ratios]
  B --> C[Gradient-boosting classifier]
  C --> D[Model score and display category]
```

## Repository contents

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit inputs, feature construction, and prediction display |
| `gbc_model.pkl` | Gradient-boosting classifier loaded by the app |
| `requirements.txt` | Python dependencies |
| `model-and-eda.ipynb`, `Untitled2 (2).ipynb` | Exploratory analysis and model experiments |
| `scaler.pkl`, `smartphone_model.pkl` | Additional artifacts from the modeling experiments |

The modeling notebook references the [Smartphone Usage and Addiction Analysis dataset](https://www.kaggle.com/datasets/nalisha/smartphone-usage-and-addiction-analysis-dataset). The demo uses a pre-trained artifact, so launching it requires no dataset download or retraining.

## Interpretation

The score reflects the saved model and its feature assumptions. The labels depend on fixed UI thresholds (35% and 70%) that were not tuned for any cost of a wrong answer. The project has no clinical validation or demonstrated calibration and should be used as a machine-learning demonstration.

Limits worth knowing:

- **The dataset looks generated.** Value ranges are uniform-like, notifications have no relation to the label, and 70.8% of rows are labelled "addicted". Its origin is not documented, so the results do not describe real people. The test AUC of about 0.99 reflects this, not real-world accuracy.
- **Some model inputs are not asked for.** The model was trained with stress level and academic-impact fields; the app does not collect them and sets them to 0. Scores therefore assume the lowest stress and no academic impact.
- "Addicted" is a label in the data file, not a diagnosis.
- `scaler.pkl` and `smartphone_model.pkl` are leftovers from experiments; the app uses only `gbc_model.pkl`. Load pickle files only from sources you trust.
