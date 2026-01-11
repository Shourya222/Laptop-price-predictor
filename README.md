# Laptop Price Predictor

**A simple Streamlit app and ML pipeline that predicts the price of a laptop configuration.**

---

## Project summary

This repository contains a machine learning project that predicts laptop prices based on hardware and specification features (brand, type, RAM, CPU, storage, screen resolution, weight, OS, etc.). The web UI is built with **Streamlit** (`app.py`) and the model pipeline is saved as `pipe.pkl`. A small dataset used to build the model is included (`laptop_data (1).csv`).

This README was generated after inspecting the project files and is intended to help contributors and users run the app locally, understand the project structure, and know how to retrain or extend the model.

---

## What you get in this repo

```
laptop-price-predictor/
├─ app.py                 # Streamlit app to predict laptop price
├─ pipe.pkl               # Serialized sklearn pipeline (preprocessor + model)
├─ df.pkl                 # Pickled dataframe used for populating UI options
├─ laptop_data (1).csv    # CSV dataset used to train the model
├─ laptop.ipynb           # Jupyter notebook with EDA and model training steps
└─ README.md              # This file
```

> Note: The repository contains serialized pickled objects (`.pkl`). **Never unpickle files from untrusted sources** — pickles can execute arbitrary code.

---

## Quick demo (local)

1. Create a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate    # on macOS / Linux
.venv\Scripts\activate      # on Windows
```

2. Install the main dependencies (create `requirements.txt` from below if you want):

```bash
pip install streamlit pandas numpy scikit-learn
```

3. Run the Streamlit app:

```bash
streamlit run app.py
```

4. The app will open in your browser (usually at http://localhost:8501). Use the dropdowns and inputs to select a laptop configuration — the app will display the predicted price.

---

## Dependencies (suggested)

If a `requirements.txt` is not present, these are the most likely packages and versions that will run the project:

```
streamlit
pandas
numpy
scikit-learn
matplotlib
seaborn
```

Pin versions in a `requirements.txt` when you prepare the project for distribution.

---

## How the app works (brief)

- `app.py` loads `pipe.pkl` (an sklearn pipeline) and `df.pkl` (a dataframe used to populate UI choices).
- User selects brand, type, RAM, CPU, screen resolution, touchscreen/IPS, weight, storage configuration, and OS.
- The app converts these inputs into a feature vector, computes derived features (for example, PPI — pixels per inch), and passes the vector into the saved pipeline to predict log(price).
- The notebook `laptop.ipynb` contains the data cleaning, feature engineering, model selection and training steps used to build the pipeline.

---

## Retraining the model

If you want to retrain (recommended if you modify the dataset or add features):

1. Open `laptop.ipynb` in Jupyter or VS Code and step through the notebook. It contains EDA and model training steps.
2. Re-run preprocessing, feature engineering and model training cells.
3. Save the trained pipeline similarly to the existing `pipe.pkl` using `pickle` or `joblib`:

```python
import joblib
joblib.dump(pipe, 'pipe.pkl')
```

4. Also save a `df.pkl` (a small dataframe or metadata used by the app) if you change unique values used in the UI:

```python
import pandas as pd
df.to_pickle('df.pkl')
```

> Tip: Use `joblib` for larger sklearn models. When re-saving, ensure the same feature ordering that the app expects.

---

## Important notes and caveats

- **Security**: Loading `pipe.pkl`/`df.pkl` with `pickle.load()` or `joblib.load()` executes object deserialization. Only load pickles you or the project produced.
- **Reproducibility**: The provided pipeline was trained in a particular environment. Re-training in a different environment (different sklearn/numpy versions) can lead to slight differences. Pin package versions if reproducibility matters.
- **Data source**: The CSV `laptop_data (1).csv` is included — please check licensing and provenance before publishing or sharing derived models.

---

## Suggested improvements

- Add a `requirements.txt` and (optionally) a `runtime.txt` or `environment.yml` for reproducibility.
- Replace `pickle` with `joblib` for storing the pipeline, and document exact package versions.
- Improve `app.py` error handling (for missing files, invalid inputs), and add validation for resolution inputs.
- Add unit tests for the preprocessing functions and a small demo script to call the model from the command line.
- Add CI (GitHub Actions) to run tests and a linting step.

---

## Contribution

If you'd like to contribute:

1. Fork the repo
2. Create a feature branch
3. Add tests/docs
4. Open a pull request and describe your changes

---

## License

This project does not contain a license file. Add an appropriate open-source license (MIT, Apache-2.0, etc.) if you plan to publish or allow reuse.

---

## Contact

If you want improvements to this README or help packaging the project (creating `requirements.txt`, Dockerfile, or publishing), tell me exactly which format you prefer and I will prepare it.
