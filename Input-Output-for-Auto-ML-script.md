# Input/Output for Auto ML script

## Required Input

### Data File
Currently, our program requires data in CSV format (with column names and
prediction label in far-right column), but we could build out our program to
accommodate alternate file types.

### Regressors
The user should be able to specify which of the available 43 regressors they would
like to have included in their run. We should include some specific warnings
about the time requirements of some of the regressors, and we should include
an "all regressors" and "all suggested regressors" option.

The available regressors are as follows:

ARDRegression, AdaBoostRegressor, BaggingRegressor, BayesianRidge, CCA,
DecisionTreeRegressor, DummyRegressor, ElasticNet, ExtraTreeRegressor, Ex-
traTreesRegressor, GammaRegressor, GaussianProcessRegressor, GradientBoost-
ingRegressor, HistGradientBoostingRegressor, HuberRegressor, IsotonicRegres-
sion, KNeighborsRegressor, KernelRidge, Lars, Lasso, LassoLars, LassoLar-
sIC, LinearRegression, LinearSVR, MLPRegressor, MultiTaskElasticNet, Mul-
tiTaskLasso, NuSVR, OrthogonalMatchingPursuit, PLSCanonical, PLSRegres-
sion, PassiveAggressiveRegressor, PoissonRegressor, QuantileRegressor, RANSACRe-
gressor, RadiusNeighborsRegressor, RandomForestRegressor, Ridge, SGDRegres-
sor, SVR, TheilSenRegressor, TransformedTargetRegressor, and TweedieRe-
gressor

## Optional Input

### Metrics to be Visualized
The user should have the freedom to pick metrics on which their models are
scored and later visualized. Default: RMSE, MSE, MAE, R2

### Metric Score Method
This metric will be the score on which the best model from each algorithm’s
CV run will be selected. Default: RMSE

### Test Set Size
The proportion of the data reserved for testing the models. There should be
text that recommends a range of 0.1 to 0.4. Default: 0.2

### Number of CV folds
There should be text that recommends a range of 4 to 15 and warns of increased
runtimes with more CV folds. Default: 10

## Graphing Input
These parameters will be optional input if we decide to handle visualization on
the backend of the service. If visualization will be handled by the frontend of
the website, we will remove the visualization module of our AutoML program.

### Top ‘n’ regressors visualized
The user should be able to determine how many of the regressors they want to
include in their visualizations. Default: 20

### Top ’n’ models reported in table
The user should be able to determine how many of the models they want to
include in the table that displays the test scores of the best-performing models.
Default: 10

### Style Dictionary
This container would store the style preferences of the user for their boxplot
visualizations. The dictionary would require the following inputs:
* Box style - line style, line width, color
* Flier style - marker, marker face color, marker size, line style
* Median line style - line style, line width, color
* Whisker style - line style, line width, color
* Cap style - line width, color
* Box fill color
* Show grid T/F
* Dots per Inch

## Output
### Raw Data
We can deliver the data from our cross-validation runs and test predictions back
to the user in either CSV or JSON format.

### Boxplots
Using matplotlib, we currently construct boxplots for the performance of each
regressor over the CV runs. We return a boxplot for every metric the user
chooses. Example below.

![figure_1](https://user-images.githubusercontent.com/118085316/216100932-dca9543a-2a17-4791-93d5-9040d29f1083.png)


### Model Test Performance Table
After each algorithm has been trained using CV, we select the best-performing
model of each algorithm to predict the instances of the test set. The performance
on this prediction task is cataloged in a table and returned. Example below.

![figure_0](https://user-images.githubusercontent.com/118085316/216100984-162bcd31-70b9-46fd-b22e-38e18f4f6435.png)
