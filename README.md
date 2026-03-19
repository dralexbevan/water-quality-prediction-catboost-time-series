**Water Quality Prediction (Machine Learning & Time Series)**
South Africa Water Quality Challenge

Dr Alex Bevan

**Project Overview**
This project develops machine learning and time series models to predict key water quality indicators across South Africa using spatial and temporal data. The goal is both predictive accuracy and interpretability, with a particular focus on identifying environmental and climate drivers of water quality.

**Objectives**

1. Predict three core water quality measures:
Alkalinity – water’s natural buffer against contaminants
Electrical Conductance (EC) – proxy for dissolved solids and overall water “load”
Dissolved Reactive Phosphorus (DRP) – nutrient levels that indicate potential pollution

2. Identify the most important features (≈20 variables), with emphasis on: climate drivers, hydrological conditions, geographic variation

3. Develop a deeper understanding of spatiotemporal dynamics in water systems


**Data Preparation**

The dataset was constructed through a series of:
	•	outer merges across multiple data sources
	•	aggregation by time and station location

This process produced a unified panel dataset capturing:
	•	environmental variables
	•	satellite-derived features
	•	geographic identifiers
	•	time-based observations

**Missingness** was investigated and found to be:
	•	Non-random
	•	Highly correlated with summer months and extreme weather conditions

This supports the conclusion that missing values are driven by cloud coverage affecting satellite measurements. Rather than imputing blindly, this insight informs: targeted imputation strategies and modeling approaches robust to missingness

**Exploratory Data Analysis (EDA)**

Several key diagnostic steps were performed which provided flexibility for: feature selection, dimensionality reduction and model simplification

Extensive Feature Engineering
Examined all variables in their raw (unscaled) form
Then experimented with a substantial number of custom made features including deriving agricultural density and positioning that as one of a series of interaction terms with geographic features like slope and elevation

Correlation Analysis
Weak correlations between individual features and targets
Strong correlations among features (multicollinearity)

Lag Analysis
Identified predictive lags associated with each target
Highlighted slow-moving environmental variables
Incorporated temporal dependencies relevant to hydrological systems

**Modeling Strategy**

Machine Learning Component

Models are trained using:
	•	location
	•	sample date
	•	environmental and climate features

Primary goals:
	•	accurate prediction
	•	interpretable feature importance

Tree-based models (e.g., gradient boosting) are used to:
	•     handle missing data natively
capture nonlinear relationships
	•     harness feature interactions natively
	

Time Series Component

Time-dependent variables are modeled separately to:

better understand the temporal structure before integrating into predictive models

This includes:
	•	investigating seasonality
	•	modeling lag effects
	•	analyzing time–geography interactions

This approach reflects the belief that time is not just another feature, rather it structures all other parts of the dataset.


**Key Takeaways**

Missingness is structural, not random, and tied to environmental conditions

Water quality drivers are powerful in combination where temporal dynamics also play role in prediction. Hydrological systems require both spatial and temporal modeling frameworks

Accurate water quality prediction requires integrating spatial, temporal, and environmental information while accounting for data limitations such as non-random missingness
