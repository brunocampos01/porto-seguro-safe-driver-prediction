# Porto Seguro Safe's Driver Prediction 
![Python 3](https://img.shields.io/badge/Python-3-blue.svg)
![License](https://img.shields.io/badge/Code%20License-MIT-blue.svg)

<img src="references/porto-seguro-vector-logo.png" align="right" height=auto width=30%/>

## Project Description
Nothing ruins the thrill of buying a brand new car more quickly than seeing your new insurance bill. The sting’s even more painful when you know you’re a good driver. It doesn’t seem fair that you have to pay so much if you’ve been cautious on the road for years.

Porto Seguro, one of Brazil’s largest auto and homeowner insurance companies, completely agrees. Inaccuracies in car insurance company’s claim predictions raise the cost of insurance for good drivers and reduce the price for bad ones.

In this competition, you’re challenged to build a model that predicts the probability that a driver will initiate an auto insurance claim in the next year. While Porto Seguro has used machine learning for the past 20 years, they’re looking to Kaggle’s machine learning community to explore new, more powerful methods. A more accurate prediction will allow them to further tailor their prices, and hopefully make auto insurance coverage more accessible to more drivers.

## Objectives
Use supervised learning to predict the probability that a driver will file an auto insurance claim in the next year.
Submissions are evaluated with the normalized Gini coefficient (`2 * AUC - 1`).

## Data Source
Kaggle competition: [Porto Seguro Safe Driver Prediction](https://www.kaggle.com/c/porto-seguro-safe-driver-prediction)

## Algorithms
- Random Forest
- XGBoost

## Quickstart
1. Install the libraries (see [Requirements](#requirements)).
2. Unzip the competition data into `data/raw/`:
   ```
   unzip data/raw/datasets.zip -d data/raw/
   ```
3. Open the notebook [porto_seguro_safe_driver.ipynb](notebooks/porto_seguro_safe_driver.ipynb) (data exploration, data cleansing, feature selection, modeling and evaluation). It writes the submission file to `data/kaggle_submission.csv`.

## Requirements
This project is tested with:

| Requisite      | Version  |
|----------------|----------|
| Python         | 3.8      |
| Pip            | 21.2.4   |

`requirements.txt` pins the original Python 3.8 environment. The notebook was last executed with Python 3.13 and current releases of pandas, scikit-learn and xgboost.

I recommend using Python [venv](https://github.com/brunocampos01/becoming-a-expert-python#virtual-environment).


#### Install Libraries
```
pip install --require-hashes -r requirements.txt
```

---

<p  align="left">
    <br/>
	<a href="mailto:brunocampos01@gmail.com" target="_blank"><img src="https://raw.githubusercontent.com/brunocampos01/brunocampos01/main/images/email.png" width="30">
	</a>
	<a href="https://stackoverflow.com/users/8329698/bruno-campos" target="_blank"><img src="https://raw.githubusercontent.com/brunocampos01/brunocampos01/main/images/stackoverflow.png" width="30">
	</a>
	<a href="https://www.linkedin.com/in/brunocampos01" target="_blank"><img src="https://raw.githubusercontent.com/brunocampos01/brunocampos01/main/images/linkedin.png" width="30">
	</a>
	<a href="https://github.com/brunocampos01" target="_blank"><img src="https://raw.githubusercontent.com/brunocampos01/brunocampos01/main/images/github.png" width="30"></a>
	<a href="https://medium.com/@brunocampos01" target="_blank"><img src="https://raw.githubusercontent.com/brunocampos01/brunocampos01/main/images/medium.png" alt="Medium" width="30">
	</a>
    <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png",  align="right" />
    </a>
    <br/>
</p>
