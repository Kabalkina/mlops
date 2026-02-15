MLFlow
* Python package, can be installed with pip
* used to track each run of the ML experirent and collect data incl. 
    * model parameters (e.g. mlflow.log_param("param_name", param_value)), 
    * performance metrics (e.g.  mlflow.log_metric()), 
    * metadata (e.g. mlflow.set_tag()), 
    * arfifacts, 
    * models

Common comands: mlflow UI
use need backend like postgres to run an exsperiment

SEtup
1. create a conda env: conda create -n mlops //mlops in the name of the env
2. activate the env: conda activate mlops
3. install dependencies: pip install -r requieremnts.txt

To store all experiments in SQLite: 
mlflow ui --backend-store-uri sqlite:///mlflow.db
this command need to run they you're in 02-experient tracking folder level

Model version = git commit

GXBoost
A powerful tree-based machine learning algorithm that builds many small decision trees sequentially and combines them to make strong predictions.

Type	Parameters
Tree complexity	max_depth
Learning speed	learning_rate
Overfitting control	reg_alpha, reg_lambda
Split strictness	min_child_weight