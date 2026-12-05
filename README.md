# Tiki – Personalized Product Recommendation System
## 1. Project Overview

This academic project focuses on optimizing product recommendations to enhance personalization for Tiki, a Vietnamese e-commerce platform.
The project combines data analytics, machine learning, data warehouse design, and financial feasibility analysis to develop a data-driven recommendation solution.
A Hybrid Recommendation System combining Collaborative Filtering and Content-Based Filtering was developed to generate personalized product recommendations based on customer preferences and product characteristics.
- **University:** Hanoi University of Industry
- **Major:** Business Data Analytics
- **Project type:** Academic Group Project
- **Completion date:** June 2026

## 2. Business Problem

Traditional recommendation methods based on product popularity or predefined rules may not fully reflect individual customer preferences.
This project addresses the following business challenges:

- Limited personalization in product recommendations.
- Difficulty identifying relevant products from large product catalogs.
- Data sparsity in user-product interactions.
- Cold-start challenges for new products and users.
- Limited opportunities for cross-selling and customer engagement.

## 3. Project Objectives

- Develop a personalized product recommendation system.
- Analyze customer preferences and product characteristics.
- Design an ETL pipeline and data warehouse architecture.
- Compare multiple recommendation algorithms.
- Generate personalized Top-N product recommendations.
- Define business KPIs and assess financial feasibility.

## 4. Dataset

**Data Source:** Amazon Review Data 2018 – Jianmo Ni, University of California San Diego (UCSD).

Amazon review data was used as a proxy dataset to develop and evaluate a proposed recommendation solution for Tiki.

### Product Categories

- Cell Phones & Accessories
- Electronics
- Video Games

### Dataset Overview

| Metric | Raw Data | Processed Data |
|---|---:|---:|
| Reviews / Interactions | 450,000 | 79,471 |
| Unique Users | 201,062 | 9,666 |
| Unique Products | 17,583 | 3,476 |
| Product Categories | 3 | 3 |

### Data Preprocessing

- Selected the 5,000 most frequently reviewed products.
- Aggregated duplicate user-product ratings.
- Applied 5-core filtering to reduce data sparsity.
- Matched customer reviews with product metadata.
- Cleaned and standardized product attributes.

## 5. Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, Scikit-surprise |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Google Colab |
| Data Architecture | ETL, ERD, Data Warehouse |
| Financial Analysis | Microsoft Excel |
| Project Management | Agile/Scrum |

## 6. Project Workflow

```mermaid
flowchart TD
    A[Amazon Review Data 2018] --> B[Data Collection]
    B --> C[Data Cleaning and Preprocessing]
    C --> D[Exploratory Data Analysis]
    D --> E[Feature Engineering]
    E --> F[Content-Based Filtering]
    E --> G[Collaborative Filtering]
    G --> H[Model Evaluation]
    H --> I[Best CF Model Selection]
    F --> J[Hybrid Recommendation]
    I --> J
    J --> K[Top-N Recommendations]
    K --> L[Model Comparison and Evaluation]
```

## 7. Data Warehouse Design

The proposed data warehouse architecture integrates customer reviews and product metadata to support data analysis and recommendation model development.

### Main Tables

- DimUser
- DimProduct
- DimCategory
- DimBrand
- FactReview
- FactRecommendation
- BridgeProductCategory
- ProductRelation

The proposed ETL process includes data extraction, cleaning, transformation, integration, and storage.

## 8. Exploratory Data Analysis

EDA was conducted to understand customer behavior, product characteristics, and rating patterns.

### Key Findings

- 80.4% of ratings were positive (4–5 stars).
- 8.8% of ratings were negative (1–2 stars).
- Users interacted with approximately 8.2 products on average.
- 29.5% of users interacted with products across at least two categories.
- The processed user-item interaction matrix remained highly sparse at 99.76%.

These findings supported feature engineering and the selection of recommendation approaches.

## 9. Recommendation Models

### Content-Based Filtering

Product features were transformed into numerical vectors using TF-IDF.

Cosine Similarity was used to identify relevant products based on customer profiles and product characteristics.

Features included:

- Product title
- Brand
- Product category
- Product description
- Product features
- Price segment
- Rating segment

### Collaborative Filtering

Five recommendation algorithms were evaluated using 5-fold cross-validation.

| Model | RMSE |
|---|---:|
| NormalPredictor | 1.3971 |
| BaselineOnly | 0.9924 |
| KNNBasic | 1.1435 |
| KNNBaseline | 1.0547 |
| **SVD** | **0.9842** |

SVD was selected as the best Collaborative Filtering model based on its lowest cross-validation RMSE.

### Hybrid Recommendation System

The final recommendation approach combines Content-Based Filtering and SVD.

```text
Hybrid Score = α × CBF Score + (1 − α) × SVD Score
```

Both component scores are normalized before combination.

The demonstration uses α = 0.5 to balance content-based similarity and collaborative filtering predictions.

## 10. Model Performance

### SVD Evaluation

| Evaluation Method | RMSE | MAE |
|---|---:|---:|
| 5-Fold Cross-Validation | 0.9842 | 0.7269 |
| 20% Holdout Test | 0.9932 | 0.7339 |

The notebook also includes an exploratory Top-10 comparison of Content-Based Filtering, SVD, and Hybrid Recommendation.

The ranking evaluation requires further validation using a leakage-free train-test split and corrected ranking metric calculations before its results can be treated as reliable performance estimates.

## 11. Final Recommendation System

The prototype accepts a customer ID and generates personalized Top-N product recommendations.

The system provides:

- Customer interaction history.
- Customer rating information.
- Personalized product recommendations.
- Product names, brands, and categories.
- Hybrid recommendation scores.
- Comparison of recommendation approaches.

A Recommendation API and website/mobile application integration are proposed as future deployment components.

## 12. Business KPIs

The following KPIs were proposed to evaluate business performance after deployment.

| KPI | Business Objective |
|---|---|
| Click-Through Rate (CTR) | Improve customer engagement |
| Conversion Rate | Increase purchase conversion |
| Add-to-Cart Rate | Encourage purchase intention |

## 13. Financial Feasibility Analysis

An Excel-based financial model was developed to evaluate the potential economic feasibility of the proposed recommendation system.

| Financial Indicator | Projected Result |
|---|---:|
| Net Present Value (NPV) | VND 3,118,175,528 |
| Internal Rate of Return (IRR) | 54.73% |
| Return on Investment (ROI) | 59.19% |
| Payback Period | 3 years |
| Discount Rate | 12% |

These results are based on projected revenue, investment costs, and operating expenses. They represent estimated financial outcomes rather than realized business performance.

## 14. Repository Contents

| File | Description |
|---|---|
| RCM SYSTEM V5.json | Recommendation system notebook and experimental outputs |
| 1.2.BÁO_CÁO.pdf | Full academic project report |
| 2.BangtinhROI_hoanchinh.xlsx | Financial feasibility and investment analysis |
| README.md | Project documentation |

## 15. How to Run

1. Download the recommendation system notebook.
2. Rename the `.json` extension to `.ipynb`.
3. Open the notebook using Google Colab.
4. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scikit-surprise gdown
```

5. Obtain the required Amazon Review Data 2018 files.
6. Configure the dataset paths or download links in the notebook.
7. Execute the notebook cells sequentially.
8. Enter a customer ID to generate personalized recommendations.

## 16. Future Improvements

- Implement leakage-free recommendation evaluation.
- Optimize hybrid model weights.
- Improve cold-start recommendation strategies.
- Integrate real-time customer interaction data.
- Develop a Recommendation API.
- Implement automated model retraining.
- Conduct A/B testing using actual business data.

## 17. Contributor

**Do Minh Trung**

Business Data Analytics – Hanoi University of Industry

Academic group project in Business Data Analytics.

## Disclaimer

This project was developed for academic and portfolio purposes. It is not an official project commissioned by Tiki and has not been deployed in Tiki's production environment.
