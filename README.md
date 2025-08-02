# Predictive Maintenance of Industrial Machinery

## 🎯 The Challenge

This project addresses a critical challenge in the mechanical engineering and industrial sectors: **anticipating machine failures before they occur.** The goal is to move from a reactive maintenance model (fixing things after they break) to a proactive one.

**Problem Statement:**
> Develop a predictive maintenance model for a fleet of industrial machines to anticipate failures before they occur. This project will involve analyzing sensor data from machinery to identify patterns that precede a failure. The goal is to create a classification model that can predict the type of failure (e.g., tool wear, heat dissipation, power failure) based on real-time operational data. This will enable proactive maintenance, reducing downtime and operational costs.

By accurately predicting failures, manufacturing and industrial firms can:
* **Minimize Unplanned Downtime:** Schedule maintenance during planned off-hours.
* **Reduce Operational Costs:** Avoid expensive, emergency repairs and extend the lifespan of equipment.
* **Improve Safety:** Prevent catastrophic failures that could endanger personnel.

## 💡 The Solution: AI on the IBM Cloud

To tackle this challenge, we developed a multi-class classification model using machine learning. The entire project was built on **IBM Cloud**, leveraging its powerful AI and data science services to accelerate the development lifecycle.

The core of our solution is **IBM Watson Studio's AutoAI** feature. AutoAI automates the most time-consuming parts of the machine learning process, allowing us to rapidly build and deploy a high-performance model without extensive manual coding.

### Technology Stack
* **Cloud Platform:** IBM Cloud (Lite Account)
* **AI/ML Service:** IBM Watson Studio
* **Automated ML Tool:** IBM AutoAI
* **Deployment:** Watson Machine Learning
* **Dataset:** [Predictive Maintenance Dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/machine-predictive-maintenance-classification)

## ⚙️ The Process: From Raw Data to Actionable Insights

The project followed a streamlined workflow within the IBM Cloud ecosystem.

### 1. AutoAI Experiment Setup
We initiated an AutoAI experiment in Watson Studio, pointing it to our dataset. The goal was to predict the `Failure Type` column. AutoAI automatically handled the data splitting, reserving 90% for training and 10% for holdout validation.

<img width="1851" height="965" alt="screenshot-1754144051380" src="https://github.com/user-attachments/assets/34e3c841-59e0-46ba-9557-8c63df867643" />

> *Figure 1: AutoAI configured to use 90% of the data for training.*

### 2. Automated Pipeline Generation
AutoAI then took over, generating multiple candidate pipelines. Each pipeline represents a unique combination of data preprocessing, feature engineering, algorithm selection, and hyperparameter optimization. In just **8 minutes**, AutoAI constructed and evaluated **9 distinct pipelines**.

<img width="1851" height="965" alt="screenshot-1754144350352" src="https://github.com/user-attachments/assets/f7261d2a-c96a-4857-8b04-71f785a87cf1" />

> *Figure 2: The relationship map visualizing the automated creation of 9 model pipelines.*

### 3. Model Selection and Performance
The pipelines were ranked on a leaderboard based on their F1-weighted score. **Pipeline 9**, which uses a **Snap Decision Tree Classifier**, was identified as the top performer with an outstanding **F1 Score of 0.978**. This high score indicates exceptional accuracy and reliability in predicting failure types.

<img width="1851" height="965" alt="screenshot-1754144375373" src="https://github.com/user-attachments/assets/677db7f0-b386-4998-a78c-679b756e4286" />

> *Figure 3: Pipeline 9 ranked as the top-performing model.*

## 📈 Results and Business Application

The final model is capable of accurately classifying five distinct outcomes: **No Failure, Power Failure, Tool Wear Failure, Overstrain Failure, and Random Failures.**

The true value of this model lies in its real-world application. By integrating this model into a monitoring system, a factory floor manager can get advance warnings of potential issues.

<img width="1851" height="965" alt="screenshot-1754144900086" src="https://github.com/user-attachments/assets/01854b9e-b1da-4f27-9290-3bf69f44c77c" />

> *Figure 4: Sample prediction results from the deployed model, correctly identifying potential failures.*

**Example Scenario:**
An alert is triggered for Machine #7, predicting an "Overstrain Failure" with high probability. Instead of waiting for the machine to break down and halt a production line, the maintenance team can:
1. Inspect Machine #7 during the next scheduled maintenance window.
2. Order any necessary replacement parts in advance.
3. Perform a targeted repair, preventing a costly, unexpected shutdown.

This proactive approach is the cornerstone of modern, efficient industrial operations.

## 📂 Repository Contents
* `Predictive Maintenance - AutoAI.ipynb`: The primary notebook for interacting with the AutoAI experiment via the `ibm-watsonx-ai` SDK.
* `_P9 - Snap Decision Tree Classifier_ Predictive....ipynb`: An auto-generated notebook containing the complete, production-ready scikit-learn code for the winning pipeline. **This is the key asset for deployment and integration.**
* `Predictive Maintenance of Industrial Machinery_test_result.json`: A JSON file containing sample prediction outputs from the model on the test dataset.
* `/screenshots`: A directory containing screenshots from the IBM Cloud Pak for Data UI, documenting the experiment's setup and results.

## 🛠️ How to Use This Model

The auto-generated notebook for Pipeline 9 contains all the code needed to retrain or deploy the model.

**1. Install Dependencies:**
` pip install ibm-watsonx-ai autoai-libs scikit-learn==1.3.* snapml==1.14.* `

**2. Configure Credentials:**
The notebook requires an API key and project ID to connect to your `watsonx.ai` instance.

**3. Run the Notebook:**
Execute the cells in the `_P9 - Snap Decision Tree Classifier_ Predictive....ipynb` notebook to load the data, retrain the pipeline, and make predictions on new data.
