# Player Market Value Prediction

Machine learning project comparing four regression models to predict a football player's market value (Year 3, TU Dublin). Builds on my [Football Player Stats Analysis](https://github.com/AhmedTMHassan/football-player-stats-analysis).

## What I did
- Cleaned the player dataset (missing values, IQR outlier removal, one-hot encoding)
- Created a simulated market value target based on goals + assists
- Split the data into training, validation and test sets and scaled the features
- Trained and compared four models: Linear Regression, Decision Tree, K-Nearest Neighbours and a TensorFlow neural network
- Evaluated each model with R², RMSE and MAE

## Results (test set)
| Model | R² |
|---|---|
| Linear Regression | 0.92 |
| Decision Tree | 0.87 |
| Neural Network | 0.64 |
| K-Nearest Neighbours | 0.16 |

Linear Regression performed best, which makes sense because the simulated target was built from a linear formula.

## Tools
Python · pandas · NumPy · scikit-learn · TensorFlow / Keras · Matplotlib · seaborn
