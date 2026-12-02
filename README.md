# Maani Beigy, MD, MPH

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maani-beigy-69454438/) [![ORCID](https://img.shields.io/badge/ORCID-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0003-2963-3533)

**Doctoral Candidate in AI for Health | Machine Learning Researcher | Data Scientist**  
Eindhoven, Netherlands  
📧 [manibeygi@gmail.com](mailto:manibeygi@gmail.com) | [m.b.beigy@tue.nl](mailto:m.b.beigy@tue.nl)

## Profile

I am a PhD Candidate in Information Systems at Eindhoven University of Technology (TU/e) and a physician-scientist (MD, MPH) with over four years of industry experience as a Data Scientist. I am building a digital twin system for personalized and timely behavior change interventions by combining behavioral event logs, wearable sensor data, stochastic simulation, expert knowledge, and AI. My work within the Horizon Europe **iBeChange** consortium helps people build healthier habits and supports primary cancer prevention in line with Europe’s Beating Cancer Plan. My research bridges optimization, reinforcement learning, probabilistic multiscale modeling and simulation, neurosymbolic AI and multi-agent LLM+GraphRAG systems.

## Education

**PhD Candidate, Industrial Engineering & Innovation Sciences (Information Systems)**

*Eindhoven University of Technology (TU/e) & Eindhoven Artificial Intelligence Systems Institute (EAISI)* | Jun 2024 – Present

* Research Focus: Multiscale probabilistic modeling of non-stationary behavioral/wearable event logs, constrained conservative reinforcement learning for JITAIs, neurosymbolic multi-agent LLM systems, and ontology-grounded GraphRAG benchmarks for digital health twins (Horizon Europe iBeChange, Grant No. 101136840).

**Doctor of Medicine (MD) & Master of Public Health (MPH)**

*Tehran University of Medical Sciences (TUMS)* | Feb 2019

* **Thesis:** *Developing Generalized Resemblance Models for Precision/Personalized Medicine*

* **GPA:** 17.03 / 20 (Grade: A)

## Research & Professional Experience

**Doctoral Candidate** | *Eindhoven University of Technology (TU/e), Eindhoven, Netherlands* | Jun 2024 – Present

* **Neurosymbolic Multi-Agent System (GWAIHIR):** Developed a four-agent LLM conversational coach under a deterministic LangGraph orchestrator combining Allen's interval algebra and formal constraint validation for personalized health scheduling, deployed in the GameBus mHealth platform ([CHIRA 2026](https://www.insticc.org/node/TechnicalProgram/chira/2026/presentationDetails/155087)).

* **Knowledge-Grounded Benchmarking (CalendarBench):** Built a modular benchmark framework coupling Neo4j ontology knowledge graphs (GraphRAG), Z3 SMT-solver behavioral simulation, and multi-objective human-centric evaluation metrics for comparing LLM, RL, and heuristic planners ([CoopIS 2026](https://www.insticc.org/node/TechnicalProgram/coopis/2026/presentationDetails/153757)).

* **Constrained Conservative Reinforcement Learning (OMI / ConCDDQN):** Formulated Just-in-Time Adaptive Intervention (JITAI) notification timing as a semi-Markov decision process with elapsed-time discounting and queue-safe action masking. Benchmarked 13 RL, bandit, and rollout policies on a pilot-calibrated DBN behavioral simulator (integrating Oura wearable context and 4 behavioral clusters), where Constrained Conservative Double DQN (ConCDDQN) improved opportune-window delivery (47.5% vs. 39.2% baseline) (manuscript in preparation).

* **Clinical RL Deployment & Pilot Evaluation (iBeChange):** Deployed per-participant DQN agents in a 3-country European clinical pilot (N=107, Spain/Italy/Romania), analyzing non-stationary engagement trajectories, DQN value overestimation, and wearable-context associations; engineered the RCT-ready ConCDDQN FastAPI/PostgreSQL microservice (`ibechange-omi-fastapi`) with shared offline pretraining, auditable propensity logging, and durable checkpointing (manuscript in preparation).

* **Multiscale Probabilistic Modeling ($N^2DBN$):** Formulated and developed Nested Non-Stationary Dynamic Bayesian Networks ($N^2DBN$) with variational Structural EM to jointly model event starts and durations across nested temporal resolutions, ensuring exact cross-scale coherence by construction on wearable (LifeSnaps) and behavioral benchmarks (accepted at WSDM '27 ).

* **Context-Aware Wearable Sensing & Geo-Nudging (Experiencer / HealthyW8 Pilot):** Extended the open-source **Experiencer** smartwatch application (Tizen/JavaScript, integrated with GameBus) with an on-device **R-tree spatial index (RBush)** for real-time geofence matching, edge-side A/B intervention assignment, and battery-optimized collection of raw **PPG, heart rate, accelerometer, pedometer, GPS, and ESM self-report** streams; evaluated in a 2-week ecological momentary intervention pilot (N~40), demonstrating significantly higher engagement for location-contingent over random nudges (interaction index 0.72 vs. 0.42, p < 0.001) alongside diurnal seasonality in activity and response dynamics.

**Data Scientist (Full-time)** | *Peekage (Product Sampling Platform), Toronto, Canada (Remote)* | Mar 2022 – May 2024

* Led a data team of two engineers (data scientist and data analyst), mentoring junior engineers and delivering projects on time and within budget.

* Built Peekage’s cloud data warehouse (Apache Airflow, Azure ADF, Google BigQuery), saving \$50,000/year, and automated ETL/reverse-ETL pipelines cutting manual data entry by 70%.

* Built production NLP models (CNNs, spaCy) for automated emotion labeling of user-generated text, increasing market research product sales by 10%.

* Developed stratified sampling and inverse probability weighting pipelines (Gradient Boosting) to generalize survey results to the North American population, reducing fieldwork costs by 40%.

* Developed user segmentation (K-means, XGBoost), statistical consumer research pipelines (statsmodels, SciPy), smart SQL index maintenance (saving 85% runtime costs), and self-service BI (PowerBI, Metabase).

**Data Scientist (Full-time)** | *Iran University of Medical Sciences (IUMS), Tehran, Iran* | Jan 2021 – Mar 2022

* Developed an ML-powered FastAPI data-cleaning service to extract standardized codes from raw EHR text records of medications and medical equipment, reducing manual coding time by 95%.

* Built spatio-temporal forecasting models for COVID-19 hospital admissions combining IoT cellular mobility data and clinical admission events using QGIS, Apache Spark, and ClickHouse.

* Built real-time OLAP cubes (Apache Kylin, Spark, PostgreSQL) and executive KPI dashboards (Python Dash/Flask), reducing ad-hoc data requests by 70%.

**Data Scientist (Full-time)** | *Digikala, Tehran, Iran* | Oct 2019 – Jan 2021

* Built Generalized Additive Models (GAMs) for time-series forecasting of customer behavior, market dynamics, and macroeconomic shifts, driving record Black Friday 2021 sales and customer acquisition.

* Delivered ML-based churn and acquisition attribution reports supporting 106% NMV growth and 68% new-customer growth across a 75K-partner marketplace.

## Technical Skills

* **AI, ML & Probabilistic Modeling:** PyTorch, TensorFlow, Keras, Scikit-learn, Reinforcement Learning (DQN, Double DQN, CQL, Contextual Bandits, Semi-MDPs), Dynamic Bayesian Networks, Variational Inference / Structural EM, Transformers, LLMs, Multi-Agent Systems (LangGraph), GraphRAG, Constraint-based solvers (Z3 SMT, CP-SAT), Time-Series & Spatial Modeling, Causal/Structure Learning.

* **Programming & Software Engineering:** Python (NumPy, Pandas, SciPy, FastAPI, Flask), SQL, R (tidyverse, shiny), Rust, JavaScript (React, Angular ionic), Git, Docker, Linux.

* **Data & Cloud Infrastructure:** Azure (ADF), AWS, GCP (BigQuery), Neo4j (Knowledge Graphs), ChromaDB, Apache Airflow, Spark, Kafka, ClickHouse, PostgreSQL, Elasticsearch.

## Publications

### AI for Health, Machine Learning & Neurosymbolic Systems *(Accepted / In Process & Published)*

1. **M. Beigy**, L. Genga, and P. Van Gorp. *"N2DBN: Nested Non-Stationary Dynamic Bayesian Networks."* **Proceedings of the 20th ACM International Conference on Web Search and Data Mining (WSDM '27)**, Hong Kong, Feb 2027. *(Accepted / In Process)* — [DOI: 10.1145/3862322.3863893](https://doi.org/10.1145/3862322.3863893) | [Code](https://github.com/MaaniBeigy/n2dbn)

2. **M. Beigy**, R. van den Munckhof, L. Genga, and P. Van Gorp. *"GWAIHIR: Generating Weekly Action plans by Intelligent agents collecting Habits, Interests and Routines."* **CHIRA 2026**. *(Accepted / In Process)* — [Presentation](https://www.insticc.org/node/TechnicalProgram/chira/2026/presentationDetails/155087) | [Code](https://github.com/MaaniBeigy/gwaihir)

3. **M. Beigy**, R. van den Munckhof, L. Genga, and P. Van Gorp. *"CalendarBench: Benchmark Framework for Personal Scheduling in the Wild."* **CoopIS 2026**. *(Accepted / In Process)* — [Presentation](https://www.insticc.org/node/TechnicalProgram/coopis/2026/presentationDetails/153757) | [Code](https://github.com/MaaniBeigy/calendar-bench)

4. D. Maas, **M. Beigy**, L. Genga, and P. Van Gorp. *"Generating synthetic behavioral health data: A multi-agent LLM system."* **Proceedings of the 19th International Joint Conference on Biomedical Engineering Systems and Technologies (HEALTHINF 2026)**, Vol. 4, pp. 322–329, 2026. [DOI: 10.5220/0014320800004070](https://doi.org/10.5220/0014320800004070)

5. **M. Beigy**. *"cvcqv: Coefficient of Variation (CV) with Confidence Intervals (CI)."* **CRAN R Package**, v1.0.0, 2019.

6. **M. Beigy**. *"Generalized Resemblance Theory of Evidence: a Proposal for Precision/Personalized Evidence-Based Medicine."* **arXiv preprint** arXiv:1512.03825, 2015.

### Medical, Clinical & Molecular Biology Research *(Selected Peer-Reviewed)*

*Google Scholar: 412+ citations, h-index = 13 | Scopus: 259+ citations, h-index = 11*

* **Immunogenetics & Oncology:**

  * S. Harsini, **M. Beigy**, M. Akhavan-Sabbagh, and N. Rezaei. *"Toll-like receptors in lymphoid malignancies: double-edged sword."* **Critical Reviews in Oncology/Hematology**, 89(2):262–283, 2014.

  * H. Mohammad-Ebrahim, ..., **M. Beigy**, et al. *"Association of killer cell immunoglobulin-like receptor (KIR) genes and their HLA ligands with susceptibility to Behçet’s disease."* **Scand. J. Rheumatol.**, 47(2):155–163, 2018.

  * M. Nazari, ..., **M. Beigy**, et al. *"Association of killer cell immunoglobulin-like receptor genes in Iranian patients with rheumatoid arthritis."* **PLoS One**, 10(12):e0143757, 2015.

  * P. Momenzadeh, ..., **M. Beigy**, et al. *"Determination of IL1R2, ANTXR2, CARD9, and SNAPC4 single nucleotide polymorphisms in Iranian patients with ankylosing spondylitis."* **Rheumatol. Int.**, 36(3):429, 2016.

* **Molecular Pathways & Experimental Metabolism:**

  * M. Shanaki, ..., **M. Beigy**, et al. *"Effects of resveratrol on crosstalk between canonical $\beta$-catenin/Wnt and FOXO pathways in coronary artery disease patients with metabolic syndrome."* **Iran. J. Pharm. Res.**, 15(3):547, 2016.

  * S. Vakili, ..., **M. Beigy**, et al. *"Hydrodynamic-based delivery of PTP1B shRNA reduces plasma glucose levels in diabetic mice."* **Molecular Medicine Reports**, 7(1):211–216, 2013.

  * **M. Beigy**, S. Vakili, S. Berijani, M. Aminizade, M. Ahmadi-Dastgerdi, and R. Meshkani. *"Alternate-day fasting diet improves fructose-induced insulin resistance in mice."* **J. Anim. Physiol. Anim. Nutr.**, 97(6):1125–1131, 2013.

  * S. Emamgholipour, ..., **M. Beigy**, et al. *"The association of circulating levels of complement-C1q TNF-related protein 5 (CTRP5) with nonalcoholic fatty liver disease and type 2 diabetes."* **Diabetol. Metab. Syndr.**, 7(1):108, 2015.

  * P. Shabani, ..., **M. Beigy**, et al. *"Circulating Level of CTRP1 in Patients with Nonalcoholic Fatty Liver Disease (NAFLD): Is It through Insulin Resistance?"* **PLoS One**, 10(3):e0118650, 2015.

* **Longitudinal Clinical Epidemiology:**

  * A. Amouzegar, ..., **M. Beigy**, et al. *"Natural course of euthyroidism and clues for early diagnosis of thyroid dysfunction: Tehran Thyroid Study."* **Thyroid**, 27(5):616–625, 2017.

  * A. Amouzegar, **M. Beigy**, S. Gharibzadeh, and F. Azizi. *"Underestimation of thyroid dysfunction risk due to regression dilution bias in a long-term follow-up: Tehran Thyroid Study (TTS)."* **Horm. Metab. Res.**, 46(6):440–444, 2014.

  * M. Keyhanian, ..., **M. Beigy**, et al. *"Long-Term variations of antithyroperoxidase antibodies and its clinical significance."* **Horm. Metab. Res.**, 51(6):347–352, 2019.

  * M. Mazaherioun, ..., **M. Beigy**, et al. *"Beneficial effects of n-3 fatty acids on cardiometabolic and inflammatory markers in type 2 diabetes mellitus: a clinical trial."* **Med. Princ. Pract.**, 26(6):535–541, 2018.

## Honors & Awards

* **National Medical School Full Scholarship (2009–2018):** Ranked 267th out of >400,000 participants in the Iranian National University Entrance Exam (Concours).

* **Chancellor's Award (2017):** Tehran University of Medical Sciences (TUMS), for 5 years of continuous leadership in student scientific research.

* **Young Teacher of the Year Award (2014)** & **Winner of Elite Educational Project (2014):** National 7th Educational Festival for *Students' Medical Ethics Rounds (SMER)*.

## Languages

English (C1), German (B1), Persian (Native)
