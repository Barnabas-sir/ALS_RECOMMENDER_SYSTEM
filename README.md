# ALS_RECOMMENDER_SYSTEM(Uni_Salford)

# 🎮 Steam Game Recommender System (ALS – PySpark)

## 📌 Overview

This project develops a scalable recommender system using **Apache Spark MLlib** to predict user preferences for video games based on implicit behavioural data. The system leverages user interactions such as **playtime and purchase activity** to generate personalised game recommendations.

Unlike traditional rating-based systems, this approach uses **implicit feedback**, where user preferences are inferred from observed behaviour rather than explicit ratings.

---

## 📊 Dataset

The dataset contains user–game interactions with the following features:

* `user_id` – Unique identifier for users
* `game` – Game title
* `behaviour` – Interaction type (`play` or `purchase`)
* `value` – Playtime (hours) or purchase indicator

---

## ⚙️ Data Preprocessing

* Converted raw interaction data into a **user–item matrix**
* Constructed a **hybrid implicit rating**:

  * Playtime as primary signal
  * Purchase as a secondary weighted signal
* Applied **log transformation** to reduce skewness in playtime
* Handled missing values by assigning zero
* Generated **unique game IDs** for ALS compatibility

---

## 📈 Exploratory Data Analysis

Key insights include:

* **Highly skewed playtime distribution**, with few users showing extremely high engagement
* **Sparsity** in user–item interactions
* **Popularity bias**, where a small number of games dominate interactions
* Purchase events are frequent but weaker indicators of preference

---

## 🤖 Model: ALS (Alternating Least Squares)

The recommender system is built using **ALS**, a collaborative filtering algorithm suitable for large-scale implicit datasets.

### Configuration:

* `implicitPrefs = True`
* User and item IDs indexed as integers
* Data split into training and testing sets

---

## 🔧 Hyperparameter Tuning (MLflow)

Model tuning was conducted using:

* Rank (latent factors)
* Regularisation parameter
* Number of iterations

**MLflow** was used to track experiments, logging:

* Parameters
* RMSE performance

### Best Model:

* Rank: 15
* RegParam: 0.01
* Iterations: 10
* RMSE ≈ 1.79

---

## 📊 Model Evaluation

Model performance was evaluated using **RMSE**.
Due to the implicit nature of the dataset, RMSE is used **comparatively** rather than as an absolute performance metric.

---

## 🎯 Recommendations

The model generates top-N personalised recommendations per user.

### Observations:

* Strong **popularity bias** (popular games frequently recommended)
* Limited diversity in recommendations
* Effective capture of user–item interaction patterns

---

## ⚠️ Limitations

* Implicit feedback does not directly reflect user satisfaction
* Popularity bias reduces recommendation diversity
* RMSE is not ideal for ranking-based evaluation

---

## 🚀 Future Improvements

* Incorporate **ranking metrics** (Precision@K, Recall@K)
* Apply **diversity and novelty optimisation**
* Explore **hybrid models** (content + collaborative filtering)

---

## 🛠️ Technologies Used

* PySpark (MLlib)
* Databricks
* MLflow
* Pandas / Seaborn / Matplotlib

---

## 📌 Key Takeaways

* Successfully built an end-to-end recommender system pipeline
* Demonstrated handling of **large-scale, sparse, and skewed data**
* Applied **industry-relevant tools** (Spark + MLflow)

---

## 👤 Author

**BARNABAS OGODO**

MSC University of salford, Second trimester Project

Data Science | Machine Learning | Recommender Systems

<img width="1134" height="681" alt="Screenshot 2026-04-30 235415" src="https://github.com/user-attachments/assets/10f0ba09-8267-4b50-98ea-a5c09b6fc142" />

<img width="930" height="687" alt="Screenshot 2026-04-30 235454" src="https://github.com/user-attachments/assets/6950694b-05f5-43e7-b3b6-d0ce2b32c94d" />

