# Seismic Inter-Arrival Times Modeling 

Mathematical modeling and statistical analysis of seismic inter-arrival times using the EMSC earthquake catalog for the Aegean region between 2010-2024.

This repository contains the code and report for a mathematical modeling project focused on the statistical analysis of seismic events in the Aegean and Eastern Mediterranean region.

##  Project 
The goal of this project is to model the statistical properties of seismic events, estimate underlying process parameters, and assess the predictability of seismic hazards. The analysis is based on the EMSC Earthquake Catalog for the period 2010–2024 (Magnitude ≥ 2.5).

# The project involves 11 main tasks, covering a variety of statistical and machine learning methods:
1.  **Data Acquisition & Cleaning:** Fetching data via the FDSN-event web service and performing descriptive analysis.
2.  **Maximum Likelihood Estimation (MLE):** Estimating parameters for the exponential distribution of inter-arrival times.
3.  **Bayesian Inference:** Conjugate Gamma-Exponential modeling for the earthquake rate ($\lambda$).
4.  **Gutenberg–Richter Law:** Estimating the $b$-value using Linear Regression.
5.  **Short-term Prediction Classifier:** Implementing a Logistic Regression model to predict the probability of an earthquake occurring within the next day.
6.  **Classifier Evaluation:** ROC curve analysis, AUC, and determining the optimal probability threshold using a cost matrix.
7.  **Poisson Regression:** Model selection using AIC/BIC to model daily earthquake counts.
8.  **Gaussian Mixture Model (GMM):** Clustering events in the Magnitude vs. log(Depth) space.
9.  **Monte Carlo Simulation:** Estimating the probability of experiencing zero earthquakes over a 7-day period.
10. **Time Series Analysis:** Using ARIMA models on monthly earthquake counts.
11. **Aftershock Clustering Analysis:** Investigating the violation of the independence assumption in Poisson processes due to aftershocks.


# Structure
* `notebooks/Earthquakes_Project.ipynb`: The main Jupyter Notebook containing all the code, analysis, and visualizations.
* `docs/Earthquakes_Report.pdf`: The detailed final report with interpretations and mathematical derivations (in Greek).
* `docs/Earthquakes_project.pdf`: The original project instructions and requirements.

# How to Run
1. Clone this repository.
2. Ensure you have the required libraries installed (`pandas`, `numpy`, `matplotlib`, `requests`, `scikit-learn`, `statsmodels`).
3. Run the Jupyter Notebook. The notebook includes a script to fetch the required dataset directly from the EMSC API.

**Course:** Mathematical Modelling II - M.sc. Applied Mathematics & Machine Learning - University of Thessaly
#
Charilaos Toutountzakis

