# Can key environmental conditions predict disease incidence in plants?
Certain environmental variables have been linked to plant disease incidence, including temperature, soil pH, humidity, and rainfall. This code develops a K Nearest Neighbors (KNN) model that uses these features to predict disease incidence in plants with up to 85% accuracy. 

## Specifics about the dataset and variables
This dataset includes 10,000 simulated datapoints designed to represent possible environmental conditions on farmlands. Variables include `temperature` (°C), `rainfall` (mm), `humidity` (%), `soil_pH`, and `disease_present` (binary, where 0=healthy and 1=diseased).

## Expected outputs
* Descriptive Statistics
* Exploratory Plots: histograms, color-coded boxplots, color-coded pairplots, pairwise correlation matrices
* Model Accuracy Calculations for KNN model
* Confusion Matrix

## Instructions to run
This code can be run using Python in a Google Colab notebook. Required libraries include: `pandas`, `seaborn`, `numpy`, `kagglehub`, `matplotlib`, and `sklearn`.

Open the notebook in your browser using the following link: https://colab.research.google.com/github/gillyd123/SWBio_Teaching/blob/main/swbio_plantdisease_modeling.ipynb

## Author
Gillian Deirdre

## Acknowledgments
This dataset was obtained from Kaggle, credited to Egor Rubekin
