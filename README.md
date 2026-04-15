# 🏠 House Price Predictions

> A Machine Learning web application that predicts house prices in India using key property features, built with Streamlit and powered by a trained regression model.

---

## 📌 Overview

The **House Price Predictions** app enables users to estimate the market price of a house based on inputs like the number of bedrooms, bathrooms, living area, condition rating, and nearby schools. The model was trained on an Indian housing dataset and deployed as an interactive web application using Streamlit.

This project covers the full ML lifecycle — data ingestion, exploratory analysis, feature engineering, model training, serialization, and deployment.

---

## 🚀 Live Demo

> Run locally using the instructions below.

---

## 🧠 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| ML Framework | Scikit-learn |
| Model Serialization | Joblib (`.pkl`) |
| Web App | Streamlit |
| Data | CSV (Indian Housing Dataset) |
| Notebook | Jupyter Notebook |

---

## 📁 Project Structure

```
House_Price_Predictions/
│
├── Notebook.ipynb          # EDA, feature engineering, model training
├── app.py                  # Streamlit web application
├── model.pkl               # Trained ML model (serialized)
├── House Price India.csv   # Dataset used for training
├── .gitignore
└── README.md
```

---

## 📊 Dataset

- **File:** `House Price India.csv`
- **Source:** Indian residential housing market data
- **Key Features Used:**

| Feature | Description |
|---|---|
| `Number of Bedrooms` | Total bedrooms in the property |
| `Number of Bathrooms` | Total bathrooms in the property |
| `Living Area (sq ft)` | Total living space in square feet |
| `Condition` | Property condition rating (1–5 scale) |
| `Number of Schools Nearby` | Count of schools in the vicinity |

---

## ⚙️ How It Works

1. **Data Analysis** — The `Notebook.ipynb` performs EDA, visualizations, and feature selection on the Indian housing dataset.
2. **Model Training** — A regression model is trained using Scikit-learn and serialized to `model.pkl` using Joblib.
3. **Prediction** — The Streamlit app loads the saved model and accepts user inputs to generate real-time price predictions.

---

## 🖥️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Suresh-Note/House_Price_Predictions-.git
cd House_Price_Predictions-
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install streamlit scikit-learn numpy joblib
```

### 4. Run the Application

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

---

## 🎯 Usage

1. Open the app in your browser.
2. Enter the following property details in the input fields:
   - Number of Bedrooms
   - Number of Bathrooms
   - Living Area (in sq ft)
   - Condition (1 = Poor, 5 = Excellent)
   - Number of Schools Nearby
3. Click the **Predict** button.
4. The estimated house price will be displayed in USD.

---

## 📸 App Preview

```
🏠 House Price Predictions
─────────────────────────────────────
Number of Bedrooms      [ 3        ]
Number of Bathrooms     [ 2        ]
Living Area (sq ft)     [ 1800     ]
Condition (1-5)         [ 4        ]
Schools Nearby          [ 2        ]

           [ Predict ]

💰 Estimated House Price: $245,000.00
```

---

## 📓 Notebook Overview

The `Notebook.ipynb` covers:

- Importing and inspecting the dataset
- Handling missing values and outliers
- Exploratory Data Analysis (EDA) with visualizations
- Feature selection and preprocessing
- Training and evaluating a regression model
- Saving the model using `joblib`

---

## 🔮 Future Improvements

- [ ] Add more features (e.g., location, age of property, parking)
- [ ] Experiment with advanced models (XGBoost, Random Forest, LightGBM)
- [ ] Add model performance metrics (R², RMSE, MAE) to the UI
- [ ] Convert price output to Indian Rupees (₹) with live currency conversion
- [ ] Deploy on Streamlit Cloud or Hugging Face Spaces
- [ ] Add data visualization charts for feature correlations

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Suresh Kanchamreddy**  
B.Tech CSE | Data Science & ML Enthusiast  
📍 Chennai, Tamil Nadu, India  
🔗 [GitHub](https://github.com/Suresh-Note)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If you found this project helpful, give it a star on GitHub!
