# 🌍 Carbon Footprint Calculator

An interactive web app, built with **Streamlit**, that estimates your **monthly carbon footprint (kg CO₂e)** from everyday habits. It uses a pre-trained machine-learning regression model and shows how much of your footprint comes from travel, energy, waste and diet.

---

## ✨ Features

- **Guided questionnaire** in five tabs:
  - 👴 **Personal**: height and weight (used to work out body type), gender, diet, social activity
  - 🚗 **Travel**: main transport, vehicle fuel type, monthly distance, air travel
  - 🗑️ **Waste**: waste bag size, bags per week, which materials you recycle
  - ⚡ **Energy**: heating source, cooking appliances, energy efficiency, screen and internet hours
  - 💸 **Consumption**: shower frequency, grocery spending, clothes bought each month
- **ML prediction**: a scikit-learn model (with a `StandardScaler`) predicts your monthly emissions
- **Breakdown chart**: a pie chart of your footprint by category (Travel, Energy, Waste, Diet), drawn onto a shareable result card
- **Tree offset estimate**: shows how many trees you'd need to "owe nature" each month (≈ 411.4 kg CO₂e per tree) and links to an offsetting organisation
- **"Did you know?"** pop-up with climate facts, plus a custom-styled UI (CSS, JS, fonts)

---

## 🛠️ Tech Stack

| Layer | Tools |
|------|-------|
| Web UI | Streamlit, custom CSS/JS |
| ML | scikit-learn (regression model + `StandardScaler`), saved with `pickle` |
| Data | pandas, NumPy |
| Visuals | Matplotlib, Pillow |

---

## 📁 Project Structure

```
Carbon_Footprint_Calculator/
├── app.py                 # Streamlit app: UI, inputs, prediction, results
├── functions.py           # Pre-processing, category breakdown, result chart
├── models/
│   ├── model.sav          # Trained regression model
│   └── scale.sav          # Fitted StandardScaler
├── media/                 # Background, icons, favicon, result-card images
├── style/
│   ├── style.css          # Custom styling
│   ├── scripts.js         # Front-end behaviour (tabs, pop-up)
│   ├── main.md            # Home tab content
│   ├── footer.html        # Page footer
│   └── *.ttf              # Fonts used on the result card
└── carbon_footprint.db    # SQLite database (user_data table)
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+

### Installation

```bash
git clone https://github.com/Sharankaranam/Carbon_Footprint_Calculator.git
cd Carbon_Footprint_Calculator

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install streamlit pandas numpy scikit-learn matplotlib pillow
```

> **Note:** the model files were saved with pickle, so use a scikit-learn version close to the one used for training if you see unpickling warnings.

### Run

```bash
streamlit run app.py
```

Then open the local URL Streamlit prints (usually `http://localhost:8501`).

---

## ⚙️ How It Works

1. **Collect inputs:** your answers are gathered into a single-row DataFrame.
2. **Pre-process:** categorical answers are mapped to ordinal values or one-hot encoded (`input_preprocessing` in `functions.py`) and lined up with the model's expected feature set.
3. **Scale & predict:** features are standardised with the saved scaler, and the model predicts on a log scale; the result is turned back with `exp()` to get kg CO₂e per month.
4. **Break down:** the model is run again with only the travel, energy, waste or diet features kept, which gives each category's share for the pie chart.
5. **Visualise:** the chart and your total are drawn onto a result card with Pillow.

---

## 🌱 Ideas for Improvement

- Save user submissions to `carbon_footprint.db` for history and trends
- Add personalised tips for your biggest emission category
- Add a `requirements.txt` and deploy to Streamlit Community Cloud

---

## 🤝 Contributing

Contributions are welcome! Fork the repo, create a feature branch, and open a pull request.

---

## 👤 Author

**Sai Sharan Karanam** · [GitHub](https://github.com/Sharankaranam)

> *Every small action counts. Start reducing your footprint today!* 🌿
