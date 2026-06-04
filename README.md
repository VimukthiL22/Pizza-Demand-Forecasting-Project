Pizza Demand Forecasting Project

🍕Project Overview
This project focuses on predicting daily pizza sales to optimize inventory and operational planning. By leveraging machine learning, we shift from reactive to predictive decision-making. The model forecasts the quantity of each pizza type sold, accounting for seasonality, weekly rhythms, and specific calendar features.

🚀 Key Features
Data Preprocessing & Feature Engineering: Extracted temporal signals from raw timestamp data, including day_of_week, month, is_weekend, and is_payday.

One-Hot Encoding & RobustScaler:One-Hot Encoding Converted categorical variables (pizza_name, pizza_category) into numerical data for machine learning compatibility. RobustScaler used to enode numarical data (Quantity)

Model Comparison: Evaluated five different regression algorithms:
				Linear Regression
				Decision Tree Regression
				Random Forest Regression 
				Gradient Boosting (Best Performer) 
				Artificial Neural Network 

Visualization: Developed detailed charts comparing Actual vs. Forecasted demand,  pizza and daily sales trends.

📊 Results Summary
The Gradient Boosting model outperformed all other tested algorithms, demonstrating high stability and accuracy.

Model		 		MAE		MSE 
Gradient Boosting		0.517		0.410
Random Forest			0.559		0.492
Linear Regression		0.595		0.535
Decision Tree			0.730		0.730
Artificial Neural Network	0.605		0.573

🛠️ Tech StackLanguage

PythonLibraries: Pandas, NumPy, Scikit-Learn, Matplotlib/Seaborn
Techniques:  One-Hot Encoding, RobustScaler, Time-Series Splitting.

📈 Visualizing the Forecast : Actual vs forcast image attached in below and this shows that Gradiant boosting model follow the pattern of daily actual orders

Feature Expansion: Integrating exogenous variables like weather conditions and local event calendars to capture non-cyclical demand spikes.

Model Explainability: Implementing SHAP (SHapley Additive exPlanations) to provide transparency into how specific features influence daily demand forecasts.
