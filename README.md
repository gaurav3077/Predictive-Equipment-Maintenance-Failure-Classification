# Predictive Equipment Maintenance & Failure Classification

**Machine Learning Project | Project 07 | Smart Manufacturing & Industrial IoT**

## 📌 Project Overview

Predictive Equipment Maintenance is a Machine Learning-based project designed to detect potential machine failures before they cause unexpected breakdowns.

The system uses four industrial sensor measurements:

- **Vibration (mm/s)**
- **Temperature (°C)**
- **RPM (rev/min)**
- **Torque (Nm)**

Based on these sensor readings, the system predicts whether a machine is operating normally or is likely to fail. If a failure is detected, it also identifies the possible fault category:

- Bearing Fault
- Thermal Fault
- Power Fault

The project demonstrates how machine learning can support early fault detection, maintenance planning, and reduced unplanned downtime.

## 🎯 Project Objectives

- Generate synthetic industrial machine sensor data.
- Detect whether a machine is in Normal or Failure condition.
- Classify machine faults into Bearing, Thermal, and Power categories.
- Train and compare multiple machine learning algorithms.
- Optimize SVM hyperparameters using Bayesian Optimization.
- Evaluate model performance using standard classification metrics.
- Demonstrate predictions through an interactive dashboard.

## 🧠 Machine Learning Algorithms

The project implements and compares:

| Algorithm | Purpose |
|---|---|
| RBF-SVM | Learns non-linear patterns for fault classification |
| AdaBoost | Combines weak learners to improve predictions |
| Gradient Boosting | Builds sequential decision trees to improve classification |

**Hyperparameter Optimization:** Bayesian Optimization with cross-validation is used to tune the RBF-SVM parameters `C` and `gamma`.

## ⚙️ Project Workflow

1. **Data Generation:** Generate synthetic machine sensor readings.
2. **Data Preprocessing:** Prepare features and target labels.
3. **Exploratory Data Analysis:** Visualize sensor distributions and correlations.
4. **Model Training:** Train RBF-SVM, AdaBoost, and Gradient Boosting.
5. **Optimization:** Tune SVM hyperparameters using Bayesian Optimization.
6. **Model Evaluation:** Compare accuracy, precision, recall, F1-score, and confusion matrices.
7. **Prediction:** Predict machine failure status and likely fault category.
8. **Visualization:** Display predictions and model results through an interactive dashboard.

## 📊 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Feature Importance

The project uses a two-stage prediction approach:

1. **Binary Classification:** Normal vs Failure.
2. **Multi-Class Classification:** Normal, Bearing, Thermal, or Power.

## 🖥️ Interactive Dashboard

The project includes an interactive HTML dashboard that allows users to:

- Adjust vibration, temperature, RPM, and torque values using sliders.
- Generate live machine failure predictions.
- Identify the predicted fault category.
- Compare the performance of different ML models.
- View confusion matrices and classification results.
- Explore feature importance visualizations.
- Switch between light and dark themes.

The dashboard runs directly in a modern web browser.

## 📁 Repository Structure

```text
Predictive-Equipment-Maintenance/
│
├── Project_7_Predictive_Equipment_Maintenance.ipynb
│
├── Predictive Equipment Maintenance – ML Showcase.html
│
├── Predictive_Equipment_Maintenance_5_Slides.pptx
│
└── README.md
```

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Scikit-Optimize
- HTML
- CSS
- JavaScript
- Jupyter Notebook

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scikit-optimize
```

### 3. Run the Jupyter Notebook

Open the notebook using Jupyter Notebook, JupyterLab, or Google Colab and execute the cells in order.

### 4. Open the Interactive Dashboard

Open the HTML file in any modern web browser to explore the live prediction interface.

## 🏭 Real-Life Applications

This project can be adapted for:

- Manufacturing plants
- Industrial motors and rotating equipment
- Smart factories
- Industrial IoT monitoring systems
- Predictive maintenance departments

In a real-world implementation, IoT sensors can continuously collect machine readings and send them to a prediction system. The system can generate early warnings so technicians can inspect equipment before unexpected breakdowns occur.

## ⚠️ Limitations

- The current project uses simulated sensor data.
- Model performance has not been validated on real industrial machinery.
- Real factory sensor logs are required for practical deployment.
- Additional time-series and frequency-domain features may improve future predictions.

**Important:** Model scores from simulated data are for academic demonstration only and should not be interpreted as real-world industrial performance.

## 🔮 Future Improvements

- Integrate real-time IoT sensor data.
- Add time-series and vibration frequency features.
- Deploy the trained model through a web application.
- Add automated maintenance alerts.
- Validate performance across different machines and operating conditions.
- Implement model drift monitoring and periodic retraining.

## 👨‍💻 Project Domain

**Smart Manufacturing | Industrial IoT | Machine Learning | Predictive Maintenance**

---

**Conclusion:** This project demonstrates how machine learning algorithms can convert industrial sensor measurements into useful early-warning information, helping maintenance teams identify possible machine failures and plan inspections more effectively.
