E-Commerce Customer Analytics
An end-to-end data science and machine learning project that explores e-commerce customer and session activity, predicts customer spending and purchase probability, recommends similar products, and segments customers by purchasing behavior.
Project type: Data Science & Machine Learning
Author: Srikrishna Samanta
Work: Individual project

Project overview
E-commerce platforms collect information about customer sessions, products, prices, discounts, browsing activity, purchases, ratings, and revenue. This project uses exploratory data analysis (EDA) and machine learning to turn this data into customer and product insights.
Objectives
- Explore customer activity, purchase patterns, revenue, product categories, devices, and marketing channels.
- Predict customer-level total spending using Linear Regression.
- Estimate whether a session will result in a purchase using Logistic Regression.
- Find similar products using K-Nearest Neighbors (KNN).
- Group customers by behavior using K-Means clustering.
- Export model predictions and customer segments as CSV files.
Project workflow
1. Load and inspect the e-commerce dataset.
2. Clean and prepare fields for analysis.
3. Perform exploratory data analysis and visualization.
4. Aggregate session-level records into customer-level features.
5. Train and evaluate the regression and classification models.
6. Build a nearest-neighbor product similarity model.
7. Cluster customers and assign descriptive segment names.
8. Export prediction and segmentation results.
Techniques and libraries
Area	Methods / libraries
Data handling	Pandas, NumPy
Visualization	Matplotlib, Seaborn
Spending prediction	Linear Regression
Purchase prediction	Logistic Regression
Product similarity	KNN / NearestNeighbors
Customer segmentation	K-Means
Evaluation	MAE, MSE, RMSE, R², accuracy, ROC-AUC, classification report, cross-validation, silhouette score
Preprocessing	StandardScaler, one-hot encoding


Repository structure
ecommerce-customer-analytics/
├── data/
│   └── README.md
├── notebooks/
│   └── E_Commerce_customer_Analytics.ipynb
├── outputs/
│   └── .gitkeep
├── .gitignore
├── README.md
└── requirements.txt
Dataset
The notebook expects a CSV file named Ecommerce.csv.
1. Obtain the dataset you used for this project.
2. Put it in the data/ directory:
   data/Ecommerce.csv
3. Check that you are permitted to redistribute the dataset before committing it to a public GitHub repository. If its license does not allow redistribution, keep the CSV out of Git and document the original dataset source in data/README.md.
The notebook describes the dataset as containing 25,000 records and 29 columns. The dataset itself is not included in this repository package.
Run locally
1. Clone the repository
git clone https://github.com/<your-username>/ecommerce-customer-analytics.git
cd ecommerce-customer-analytics
2. Create and activate a virtual environment
Windows (PowerShell):
python -m venv .venv
.venv\Scripts\Activate.ps1
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
4. Add the dataset
Place Ecommerce.csv inside the data/ folder. The notebook reads it using the relative path ../data/Ecommerce.csv.
5. Launch Jupyter
jupyter notebook
Open notebooks/E_Commerce_customer_Analytics.ipynb and run the cells from top to bottom.
Outputs
When the notebook completes, it creates these CSV files in the notebook's working directory:
- predicted_customer_spending.csv — actual and predicted customer spending.
- purchase_probability.csv — actual purchase labels, predicted labels, and predicted purchase probabilities.
- customer_segments.csv — customer-level spending and assigned segment.
Move these files into outputs/ if you want to version or share them. Review them for personal or confidential data before publishing.
Results recorded in the notebook
The notebook's conclusion reports the following results for its run:
Component	Reported result
Purchase sessions	22.464%
Linear Regression R²	0.622
Logistic Regression accuracy	1.00
Logistic Regression ROC-AUC	1.00
Products in KNN dataset	899
K-Means clusters	3
K-Means silhouette score	0.172


These are the values recorded in the notebook, not independently reproduced benchmark results. Results can change with the dataset, preprocessing, split, and library versions. In particular, the perfect Logistic Regression scores should be investigated before being treated as evidence of production-ready performance. Check for target leakage, features that are only known after a purchase decision, and an evaluation split that reflects the intended real-world use case.
Important notes
- The original dataset is not bundled; add your authorized Ecommerce.csv file before running the notebook.
- Run all notebook cells in order because later sections depend on variables created earlier.
- The current notebook is an exploratory project, not a deployed application or production recommendation service.
- Do not upload private customer information, API keys, credentials, or datasets whose license prohibits redistribution.
Future improvements
- Use a scikit-learn Pipeline and ColumnTransformer to keep preprocessing inside cross-validation.
- Evaluate purchase prediction with a time-based or customer-grouped split where appropriate.
- Investigate potential target leakage and report precision, recall, F1-score, ROC-AUC, and a confusion matrix.
- Compare regression models and inspect residuals.
- Tune KNN and K-Means hyperparameters systematically.
- Add reproducible scripts and automated tests.
- Build an interactive dashboard or web application for business users.
Author
Srikrishna Samanta