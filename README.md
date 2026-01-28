# T20 World Cup 2026 Winner Predictor

A machine learning system to predict **match winners and tournament outcomes** for the **T20 World Cup 2026**, using historical performance, team strength, venue conditions, and toss impact.

---

## Project Overview

Cricket matches—especially in T20 format—are heavily influenced by multiple dynamic factors such as team form, rankings, venue conditions, pitch type, and toss decisions.  
This project leverages **Random Forest classification** to model these complex interactions and predict match outcomes with high reliability.

The system is designed to be:
- **Explainable**
- **Hackathon-ready**
- **Extendable to full tournament simulation**

---

## 📊 Features Used

### 🧠 Team Strength & Form
- Team Rankings & Ranking Difference
- Recent Form & Form Difference
- Technical Strength Index
- Head-to-Head Win Difference

### 🏟 Venue & Pitch Intelligence
- Venue
- Pitch Type
- Average T20 Score at Venue
- Home Advantage Indicators
- High-Scoring Venue Flag

### 🎲 Toss Impact
- Toss Winner
- Toss Decision (Bat / Bowl)
- Team Bat First Indicators

### 🔥 Match Importance
- Match Stage (Group / Semi / Final)
- Knockout Match Indicator

---

## 🧾 Dataset Columns
Venue, Team_A, Team_B, Stage,
Team_A_Ranking, Team_B_Ranking,
Team_A_Form, Team_B_Form,
HeadToHead_A_Wins, HeadToHead_B_Wins,
Venue_HomeAdvantage_A, Venue_HomeAdvantage_B,
Pitch_Type, Avg_T20_Score_Venue,
Toss_Winner, Toss_Decision,
Team_A_Tech_Index, Team_B_Tech_Index,
Ranking_diff, Form_diff, H2H_diff,
Tech_diff, Home_adv_diff,
High_Scoring_Venue, Is_Knockout

---


🎯 **Target Variable**  
- `Winner` → `1` if **Team A wins**, `0` if **Team B wins**

---

## 🧠 Model Architecture

- **Algorithm**: Random Forest Classifier  
- **Reason**:
  - Handles non-linear relationships
  - Robust to noisy sports data
  - Provides feature importance for explainability

---

## ⚙️ Training Pipeline

1. Data preprocessing & feature engineering
2. Encoding categorical features
3. Train-test split
4. Model training using Random Forest
5. Performance evaluation
6. Feature importance analysis

---

## 📈 Model Performance

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1 Score

> The model captures key cricket dynamics such as toss impact, venue advantage, and form-based momentum.

---

## 🔍 Explainability

Random Forest feature importance is used to identify:
- Impact of toss decisions
- Importance of venue & pitch
- Influence of team form vs rankings

This makes the model **transparent and interpretable**.

---

## 🛠 Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## 🧪 How to Run

```bash
git clone https://github.com/DeepTensor-3070/T20-World-Cup-2026-Winner-Predictor.git
cd t20-2026-winner-predictor
pip install -r requirements.txt
python train_model.py


