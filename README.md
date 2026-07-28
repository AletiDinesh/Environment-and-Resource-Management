# 🌍 Environment & Resource Management Dashboard

A machine learning powered environmental monitoring dashboard built using **Streamlit**, **Pandas**, and **Scikit-learn**. The application generates synthetic environmental data, allows users to download datasets, and trains multiple machine learning models to analyze and predict carbon emissions.

## 🚀 Features

* Generate realistic environmental and resource management datasets.
* Preview generated data directly in the dashboard.
* Download generated datasets as CSV files.
* Train multiple machine learning models with a single click.
* Compare model performance using evaluation metrics.
* Interactive web interface powered by Streamlit.

## 📊 Dataset Attributes

The generated dataset contains the following environmental parameters:

* Timestamp
* Temperature (°C)
* Humidity (%)
* Air Quality Index (AQI)
* Water Consumption (Liters)
* Energy Usage (kWh)
* Carbon Emissions (kg)
* Waste Generation (kg)

## 🤖 Machine Learning Models Used

The application trains and evaluates the following models:

1. Linear Regression
2. Random Forest Regressor
3. Support Vector Regressor (SVR)

## 📈 Evaluation Metrics

Each model is evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

## 🛠️ Technologies Used

* Python
* Streamlit
* Pandas
* NumPy
* Scikit-learn

## 🔗 Links

* **GitHub Repository:** [https://github.com/AletiDinesh/Environment-and-Resource-Management.git](https://github.com/AletiDinesh/Environment-and-Resource-Management.git)

## 📂 Project Structure

```text
Environment-and-Resource-Management/
│
├── main.py
├── requirements.txt
├── runtime.txt
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/AletiDinesh/Environment-and-Resource-Management.git
cd Environment-and-Resource-Management
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Running the Application

Start the Streamlit server:

```bash
streamlit run main.py
```

The application will open automatically in your browser at:

```text
http://localhost:8501
```

## 📦 Requirements

Create a `requirements.txt` file containing:

```text
streamlit
pandas
numpy
scikit-learn
```

Or generate it automatically:

```bash
pip freeze > requirements.txt
```

## 🔄 Workflow

1. Generate synthetic environmental data.
2. Preview the generated dataset.
3. Download the dataset as a CSV file.
4. Train machine learning models.
5. Compare model performance metrics.

## 🌱 Potential Applications

* Smart city environmental monitoring
* Industrial sustainability tracking
* Carbon emission prediction
* Resource utilization analysis
* Environmental research and education
* Green computing initiatives

## 🔮 Future Enhancements

* Real-time IoT sensor integration
* Interactive visualizations and charts
* Data upload functionality
* Additional machine learning models
* Time-series forecasting
* Cloud deployment support
* Automated report generation
