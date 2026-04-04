<h1 align="center">Hi, I'm Om Naik 👋</h1>

<p align="center">
  <b>Data Analyst · ML Engineer · Business Intelligence</b><br>
  Bengaluru, Karnataka, India
</p>

<p align="center">
  <a href="/cdn-cgi/l/email-protection#83eceeeef6e8f6efede2eae8c3e4eee2eaefade0ecee"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://linkedin.com/in/omnaik21"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://github.com/omnaik21"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

---

## 🧑‍💻 About Me

I build data systems that drive decisions — predictive ML models, analytics pipelines, and BI dashboards on large-scale, real-world datasets.

What sets me apart: I've analyzed real production data on factory floors at **Elecon Engineering** and **Jinal Engineering** — surfaced process inefficiencies that caused **12–15% excess cycle time** and presented findings to engineering teams. That operational grounding gives me the domain context to separate insight from noise.

**Recent highlights:**
- 🏏 XGBoost classifier on **278K+ IPL records** → **77% accuracy, AUC-ROC 0.83** — deployed as a live Streamlit win-probability dashboard with full ETL → feature engineering → tuning → deployment pipeline
- 🫀 CDC mortality risk predictor on **433K+ Americans** → **AUC-ROC 0.8256, 85% Recall** — Streamlit app with Groq-powered AI clinical assistant (LLaMA 3.3 70B)
- 📊 End-to-end SaaS analytics pipeline → identified **3 churn drivers**, computed MRR, CAC, LTV & churn rate via SQL cohort analysis, delivered multi-view Tableau dashboard

🎓 Currently: **Data Science & Generative AI** — Great Lakes Institute of Management *(ML · Deep Learning · NLP · LLMs)*

💼 Open to: **Data Analyst · ML Engineer · BI Analyst · Data Scientist** — Bengaluru or Remote

---

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**ML & AI**

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-AA0000?style=flat-square&logo=xgboost&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-Explainability-blueviolet?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-LLaMA_3.3_70B-orange?style=flat-square)

**Visualization & BI**

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Databases & Tools**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## 🚀 Featured Projects

### 🏏 [IPL Live Win Probability Predictor](https://github.com/omnaik21/ipl-win-probability)
> `Python` · `XGBoost` · `Scikit-Learn` · `Streamlit` · `Pandas`

- Trained an XGBoost model on **278,000+ ball-by-ball records** across 10 IPL seasons
- Engineered 6 predictive features: dynamic run rate, wickets-in-hand, required run rate, pressure index, match phase, and venue factor
- Achieved **77% accuracy** and **AUC-ROC of 0.83**, beating logistic regression baseline by 11 points
- Deployed a **real-time Streamlit dashboard** for live win-probability simulation

---

### 📈 [SaaS Business Intelligence & Analytics Pipeline](https://github.com/omnaik21/-saas-churn-analytics)
> `Python` · `SQL` · `Tableau` · `Pandas` · `Seaborn`

- Built an enterprise-scale SaaS dataset (5,000+ records) modeled on real CRM, billing & usage-log structures
- Surfaced **3 primary churn drivers** through EDA — revealing revenue-risk signals previously undetected
- Computed **MRR, Churn Rate, CAC & LTV** using SQL cohort analysis
- Designed a multi-view **Tableau dashboard** for Sales, Product & Customer Success teams

---

### 🫀 [CDC Mortality Risk Predictor](https://github.com/omnaik21/cdc-mortality-risk-predictor)
> `Python` · `XGBoost` · `Streamlit` · `Groq / LLaMA 3.3 70B` · `Plotly` · `SHAP` · `Scikit-Learn`



- Built a binary classification system trained on **433,000+ Americans** from the CDC BRFSS 2023 survey to identify individuals at HIGH mortality risk using only self-reported behavioral & demographic data — no lab tests required
- Engineered 4 domain-driven features (`comorbidity_count`, `age_risk_tier`, `health_burden`, `ses_score`) following strict **zero data-leakage** discipline — caught and fixed a 98.88% phantom-accuracy bug caused by target column leakage
- Achieved **AUC-ROC: 0.8256** and **85% Recall at threshold 0.40** with a tuned XGBoost model (RandomizedSearchCV, 50 iterations × 3 folds); outperformed Logistic Regression, Random Forest, LightGBM & Neural Network baselines
- Deployed a **full-stack Streamlit app** featuring local auth (SHA-256), risk gauge dial, SHAP explainability charts, radar/bar factor charts, and a **Groq-powered AI clinical assistant (LLaMA 3.3 70B)** for plain-language prediction explanations
- Applied **CRISP-DM** across 12 documented steps with 7-strategy logical imputation on 433K rows and SHAP TreeExplainer for model transparency

---

## 💼 Experience

| Role | Company | Period |
|------|---------|--------|
| Data & Process Analyst Intern | Elecon Engineering Co. Ltd | Dec 2023 – Mar 2024 |
| Manufacturing Data Intern | Jinal Engineering | May 2023 – Jun 2023 |

---

## 🎓 Education & Certifications

- 🏫 **B.E. Mechanical Engineering** — GCET, Anand, Gujarat *(2021–2024)*
- 🏫 **Diploma in Mechanical Engineering** — N.G. Patel Polytechnic *(2018–2021)*
- 📜 **Data Science & Generative AI Program** — Great Lakes Institute of Management *(Oct 2025 – Present)*
  - Machine Learning · Deep Learning · NLP · Generative AI & LLMs · Statistical Modeling

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=omnaik21&show_icons=true&theme=tokyonight" height="160"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=omnaik21&layout=compact&theme=tokyonight" height="160"/>
</p>

---

<p align="center">
  <i>Open to Data Analyst, ML E
