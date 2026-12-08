JPF-GER: JAYA–PSO–FIREFLY WITH GLOBAL ELITE REPLACEMENT
Reproducibility README

1. PROJECT DESCRIPTION

This repository accompanies the research article:

“A cooperative jaya–particle swarm–firefly metaheuristic for numerical
feature-subset optimization”

The project presents JPF-GER, a cooperative wrapper-based feature-selection
method combining three population-based optimizers: Jaya, Particle Swarm
Optimization (PSO), and the Firefly Algorithm (FA). Each optimizer maintains
a separate population. A Global Elite Replacement (GER) mechanism periodically
shares the best solution among the populations.

Continuous candidate solutions are converted into binary feature-selection
vectors. The selected feature subsets are evaluated using a weighted
wrapper-based fitness function that balances classification error and the
number of selected features.

2. DATASET INFORMATION

The article evaluates the proposed method on 13 benchmark classification
datasets obtained from the UCI Machine Learning Repository.

The datasets differ in sample size, number of features, and number of classes.
The lung cancer dataset included in the associated code repository is a
cleaned dataset supplied for the lung cancer experiment. It should not be
treated as the complete collection of 13 benchmark datasets.

Lung cancer dataset file:
    lung cancer clean.csv

The supplied cleaned lung cancer CSV contains 276 observations and 16
variables: 15 predictor variables and one target variable. The target column
is LUNG_CANCER. All columns are stored as integer values. 

UCI Machine Learning Repository:
    https://archive.ics.uci.edu/

3. CODE INFORMATION

The repository contains Python implementations and supporting files for
metaheuristic optimization and feature-selection experiments.

The repository structure shown in the supplied project is:

    .
    |-- FS/
    |   |-- __init__.py
    |   |-- HJa_PSO_DE.py
    |   |-- MSJFP.py
    |   |-- de.py
    |   |-- fa.py
    |   |-- functionHO.py
    |   |-- ja.py
    |   |-- pso.py
    |-- Demo_Jaya.py
    |-- lung cancer clean.csv
    |-- README.txt

The Python files provide optimization implementations and supporting
functions. Inspect the source code to identify the exact function names,
arguments, and execution entry point for each experiment.



4. REQUIREMENTS

The experiments reported in the article were conducted using Python 3.9.12.
The project uses the Python scientific-computing and machine-learning
ecosystem. The following commonly used packages may be required by the
source files:

    numpy
    pandas
    scikit-learn
    matplotlib

Install packages using:

    python -m pip install numpy pandas scikit-learn matplotlib



5. METHODOLOGY

The JPF-GER method follows these main stages:

1. Initialize three independent populations for Jaya, PSO, and Firefly.
2. Represent candidate solutions as continuous vectors.
3. Convert each candidate position into a binary feature-selection vector
   using the threshold specified in the article (0.5).
4. Evaluate each selected feature subset using the weighted wrapper
   fitness function and K-nearest-neighbor classifier.
5. Update each population using its corresponding Jaya, PSO, or Firefly
   search operator.
6. Identify the global elite solution.
7. At the specified replacement intervals, replace the weakest individual
   in each population with the global elite.
8. Repeat the process until the maximum number of iterations is reached.
9. Return the best feature subset and evaluate its classification
   performance.

6. EXPERIMENTAL PROTOCOL

The experimental protocol described in the article is:

- Datasets: 13 UCI benchmark classification datasets.
- Data partition: stratified 70:30 training–test split.
- Random state for the data split: 42.
- Feature selection: performed using the training subset.
- Classifier: K-nearest neighbors (K-NN).
- Independent runs: 10 runs using different random seeds.
- Reported results: arithmetic means across the independent runs.
- Evaluation measures: accuracy, macro-averaged precision,
  macro-averaged recall, macro-averaged F1-score, and number of
  selected features.
- Statistical comparison: Wilcoxon signed-rank test at a 0.05
  significance level.

Dataset-specific cleaning and normalization were performed before model
training. Preprocessing operations estimated from data were applied
consistently to the corresponding training and test subsets. For exact
reproduction, use the parameter values and implementation details reported
in the article and the submitted source code.

7. HOW TO USE THE CODE

Step 1. Install Python 3.9.12 or a compatible Python environment.

Step 2. Clone the repository:

    git clone https://github.com/sumbulazeem04/Hybridmetaheuristic.git

Step 3. Change to the repository directory:

    cd Hybridmetaheuristic

Step 4. Install the required packages:

    python -m pip install -r requirements.txt

If requirements.txt is not provided, install the packages listed in
Section 4.

Step 5. Keep the dataset in the location expected by the experiment script.
For the supplied lung cancer file, retain the filename:

    lung cancer clean.csv

Step 6. Run the demonstration script only after confirming that it is the
entry point for the experiment being reproduced:

    python Demo_Jaya.py



8. REPRODUCIBILITY

For reproducibility, retain the same dataset version, preprocessing
procedure, stratified data partition, classifier configuration, algorithm
parameters, and random seeds. Record the Python and package versions used.
The stochastic optimization algorithms should be run with the seeds and
number of independent repetitions specified in the article.



9. CITATION

Please cite the associated article when using this code:

Naseer, I., Azeem, S., Akhter, S., Jilani, A. K., Pachiyannan, P.,
Khan, M. A., Lee, S.-W., and Khan, M. A.
“A cooperative jaya–particle swarm–firefly metaheuristic for numerical
feature-subset optimization.”

Add the final journal name, publication year, volume, issue, page range,
and DOI when these details are available.

10. LICENSE AND CONTRIBUTIONS

A license file was not visible in the supplied repository screenshots.
Unless a license is added, reuse and redistribution are subject to the
applicable copyright terms. For questions, corrections, or contributions,
contact the corresponding author or repository owner.

11. REPOSITORY

GitHub:
https://github.com/iftikharn/Hybridmetaheuristic


