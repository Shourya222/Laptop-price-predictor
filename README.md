# 💻 Laptop Price Predictor

A clean, beginner‑friendly **machine learning + Streamlit** project that predicts the price of a laptop based on its specifications.

This project is ideal for:
- ML beginners who want to understand an **end‑to‑end ML workflow**
- Students building **resume‑worthy projects**
- Anyone learning **Streamlit + scikit‑learn pipelines**

---

## 🚀 What this project does

You select a laptop configuration (brand, RAM, CPU, storage, display, OS, etc.), and the app predicts the **expected market price** using a trained machine‑learning model.

Behind the scenes, the project:
- Cleans and preprocesses laptop data
- Performs feature engineering (e.g. screen PPI)
- Trains a regression model using an sklearn pipeline
- Serves predictions through a Streamlit web interface

---

## 📂 Project structure

```
laptop-price-predictor/
│
├── app.py                 # Streamlit web application
├── pipe.pkl               # Trained ML pipeline (preprocessing + model)
├── df.pkl                 # Data used to populate dropdowns in the UI
├── laptop_data (1).csv    # Dataset used for training
├── laptop.ipynb           # EDA, feature engineering & model training
└── README.md              # Project documentation
```

---

## 🖥️ Running the app locally

### 1️⃣ Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate      # macOS / Linux
venv\Scripts\activate         # Windows
```

### 2️⃣ Install dependencies

```bash
pip install streamlit pandas numpy scikit-learn
```

### 3️⃣ Start the Streamlit app

```bash
streamlit run app.py
```

The app will open automatically in your browser at:

```
http://localhost:8501
```

---

## 🧠 How the prediction works

1. User selects laptop specifications from the UI
2. Inputs are converted into a feature vector
3. Derived features like **PPI (Pixels Per Inch)** are calculated
4. The feature vector is passed into the trained sklearn pipeline
5. The model predicts the **log price**, which is converted back to a real price

All preprocessing and modeling steps are bundled inside `pipe.pkl`.

---

## 📊 Model training & notebook

The file `laptop.ipynb` contains:
- Exploratory Data Analysis (EDA)
- Data cleaning and feature engineering
- Encoding of categorical variables
- Model selection and training
- Pipeline creation and serialization

If you want to understand *why* the model works — start here.

---

## 🔁 Retraining the model

If you update the dataset or want better accuracy:

1. Open `laptop.ipynb`
2. Run all cells step‑by‑step
3. Train the updated model
4. Save the pipeline again

```python
import joblib
joblib.dump(pipe, 'pipe.pkl')
```

If UI dropdown values change, also update:

```python
df.to_pickle('df.pkl')
```

⚠️ Make sure feature order remains consistent with `app.py`.

---

## ⚠️ Important notes

- **Security**: `.pkl` files can execute code during loading. Never load pickles from unknown sources.
- **Reproducibility**: Different library versions may produce slightly different results. Pin versions if deploying.
- **Dataset**: Verify the dataset source and license before commercial use.

---

## ✨ Suggested improvements

- Add `requirements.txt` with pinned versions
- Improve UI styling and validation in Streamlit
- Add model evaluation metrics to the app
- Replace `pickle` with `joblib` everywhere
- Add unit tests for preprocessing logic
- Deploy on Streamlit Cloud / Render / Hugging Face Spaces

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Open a pull request with a clear description

---

## 📄 License

No license is currently included.
Add one (MIT / Apache‑2.0) if you plan to share or reuse this project publicly.

---

## 🙌 Final note

This project demonstrates **real‑world ML thinking** — data preprocessing, feature engineering, pipelines, and deployment.

If you want, I can also:
- Write a **resume‑ready project description**
- Add **architecture diagrams**
- Prepare a **deployment‑ready version**
