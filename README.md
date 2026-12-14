# 🚢 Conflict Situation Monitoring for Maritime Shipping
**Correlating Satellite Thermal Anomalies with War-Related Events**

## 📌 Project Overview
This project builds an end-to-end data analytics and machine learning pipeline designed for a maritime shipping company to detect and classify conflict-related thermal anomalies across strategic global waterways and energy corridors. By integrating structured satellite thermal detections from **NASA FIRMS** with unstructured war and conflict news articles, the system evaluates whether thermal hotspots are linked to armed conflict activity to support route planning and risk assessment.

### 🎯 Core Research Question
*Can satellite-detected thermal anomalies, when correlated with conflict-related news, serve as reliable indicators of armed conflict activity in regions critical to global shipping and energy markets?*

---

## 🌍 Monitored Strategic Regions
1. **Red Sea and Bab el-Mandeb (`32.0, 11.0, 45.0, 30.0`):** Critical maritime chokepoint connecting Europe and Asia via the Suez Canal; armed clashes directly impact container shipping routes and freight costs.
2. **Persian Gulf and Strait of Hormuz (`47.0, 23.0, 58.0, 31.0`):** Primary global transit corridor for crude oil and liquefied natural gas; military escalations trigger immediate energy supply risks.
3. **Black Sea and Sea of Azov (`27.0, 40.0, 42.0, 48.0`):** Major export artery for global grain, fertilizer, and energy commodities; port strikes and naval threats elevate maritime insurance premiums.

---

## 📁 Project Structure
```text
ödev25 - Maritime Shipping Conflict/
├── dashboard.png            # High-resolution (500 DPI) multi-panel executive summary dashboard
├── Final_Project-2.pdf      # Project requirements and task specification document
├── firms_raw.csv            # Raw NASA FIRMS thermal detection dataset backup
├── LICENSE                  # Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)
├── MaritimeConflict.ipynb   # Main Jupyter Notebook (data ingestion, SQL pipeline, DBSCAN clustering, hypothesis testing, ML models, dashboard, and analysis)
├── README.md                # Project documentation and reproduction guide
└── requirements.txt         # Python library dependencies
```

---

## 🐳 Database Setup with PostgreSQL & Docker
All collected and processed datasets are persisted in a **PostgreSQL 16** database running inside a Docker container.

### 1. Start the PostgreSQL Container
Run the following command in your terminal to create and start the database container:

```bash
docker run --name maritime_conflict -e POSTGRES_USER=maritime_conflict -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=maritime_conflict_db -p 5432:5432 -d postgres:16
```

### 2. Verify Container Status
```bash
docker ps
```

### 3. Database Tables Created
* `firms_detections`: Cleaned NASA FIRMS VIIRS Suomi NPP (`VIIRS_SNPP_SP`) thermal anomaly detections filtered for nominal (`n`) and high (`h`) confidence (`193,064` records out of `217,627` raw observations from `2024-01-01` to `2024-06-30`).
* `news_articles`: Cleaned war and conflict news articles collected via XML parsing from **Google News RSS** and **Bing News RSS** (`1,000+` articles).
* `thermal_events`: Discrete thermal hotspot events generated via space-time DBSCAN clustering (`10 km` spatial radius, `2-day` temporal window, `min_samples = 1`).
* `event_matches`: Matched records linking thermal events with conflict news articles within a `[-1, +5]` day reporting window.

### 4. Verify Tables via Terminal
```bash
docker exec -it maritime_conflict psql -U maritime_conflict -d maritime_conflict_db -c "\dt"
docker exec -it maritime_conflict psql -U maritime_conflict -d maritime_conflict_db -c "SELECT COUNT(*) FROM firms_detections;"
```

---

## ⚙️ How to Reproduce the Analysis
1. **Start Docker:** Ensure Docker Desktop is running and launch the `maritime_conflict` PostgreSQL container using the `docker run` command above.
2. **Install Dependencies:** Install the required Python libraries from `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```
3. **Configure NASA FIRMS API Key:** Register for a free `MAP_KEY` at the NASA FIRMS API portal (`• https://firms.modaps.eosdis.nasa.gov/api/area/`) and enter it into `MaritimeConflict.ipynb`.
4. **Run Notebook:** Open `MaritimeConflict.ipynb` in Jupyter Notebook and select **Kernel -> Restart & Run All** to execute the full pipeline from data ingestion to model evaluation and `dashboard.png` export.

---

## 📊 Methodology & Implemented Pipeline
* **Data Collection & Preprocessing:** Automated 5-day interval API retrieval from NASA FIRMS and RSS XML parsing from Google News and Bing News, stored directly into PostgreSQL tables using SQLAlchemy.
* **Spatial-Temporal Clustering:** Applied space-time DBSCAN (`eps = 10 km`, `temporal_window = 2 days`, `min_samples = 1`) using radian-scaled coordinates to group raw detection pixels into discrete thermal events.
* **Statistical Hypothesis Testing:** Applied the non-parametric **Mann-Whitney U test** (`scipy.stats.mannwhitneyu`) to compare total Fire Radiative Power (`total_frp`) between conflict-associated and non-conflict thermal events.
* **Machine Learning Classification:** Trained and evaluated **Logistic Regression**, **Decision Tree**, and **Support Vector Machine (SVC)** classifiers using stratified `80/20` train-test splits and `StandardScaler` normalization, evaluating Accuracy, Precision, Recall, F1-Score, Confusion Matrices, and Feature Importances.
* **Executive Dashboard:** Built a 3-panel summary figure using `matplotlib.gridspec.GridSpec` saved at `500 DPI` as `dashboard.png`.

---

## 📜 License
This project is licensed under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)**.  
See the [LICENSE](LICENSE) file or view the full legal code at: `https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.en`

---

## 👨‍💻 Author & Connections
**Mustafa Can Seyhan**
* **LinkedIn:** https://www.linkedin.com/in/mustafa-can-s-tech
* **GitHub:** https://github.com/mustafa-can-s-tech
* **Streamlit:** https://share.streamlit.io/user/mustafa-can-s-tech
* **Hugging Face:** https://huggingface.co/mustafa-can-s-tech
* **Medium:** https://medium.com/@seyhanmustafacan16
* **Kaggle:** https://www.kaggle.com/mustafacanseyhan
