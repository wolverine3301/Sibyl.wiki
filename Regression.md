# Linear Regression
## Creation Method
Given 2 columns X and Y, Y being the dependent variable (target we're trying to predict)
1. **SP** - sum of products = E (x_i - x_mean) * (y_i - y_mean)
2. **SST** - total sum of squares = E (x_i - x_mean)^2
3. **Slope** - the slope of the line = SP / SST
4. **intercept** - y intercept of the line = y_mean - (slope * x_mean)
5. **f(x)** - the prediction function, given a known value of x, predict a y value.
## Evaluation Methods
These are methods used to measure how well a regression works.
### R
* same thing as persons correlation coefficient
* Between -1 and 1, the closer to 0 , the weaker the strength.
* explains the strength of the relationship between an independent and dependent variable

### R Squared
* expansion of the R value
* represents the proportion of the variance for a dependent variable that's explained by an independent variable or variables in a regression model. 
* explains to what extent the variance of one variable explains the variance of the second variable.
* So, if the R^2 of a model is 0.50, then approximately half of the observed variation can be explained by the model's inputs.
### Standard Error (SE)
* The standard error of the model, denoted by **SE** , is our estimate of the standard deviation of the noise in Y (the variation in it that is considered unexplainable)
* Smaller is better
* we want the model to explain as much of the variation as possible. In the mean model, the standard error of the model is just is the sample standard deviation of Y
### Mean Absolute Error
*  is a common measure of forecast error in time series analysis
* **MAE** is the average vertical distance between each point and the regression line.
* **Equation** => 1/n * [ E | predicted_y - y_i | ] , n = number of points.
### Mean Squared Error also known as Mean Squared Deviation
* a measure of the quality of an estimator—it is always non-negative, and values closer to zero are better.
* they're the same thing so MSE = MSD.
* It measures the average of the squares of the errors—that is, the average squared difference between the estimated values and the actual value.
* **Equation** => 1/n * [E (y_i - predicted_y)^2 ]
### Root Mean Squared Deviation
* RMSD is a measure of accuracy, to compare forecasting errors of different models for a particular dataset and not between datasets
* **Equation** => sqrt(MSE)
### Mean Absolute Scaled Error
* is a measure of the accuracy of forecasts 
* The mean absolute scaled error is independent of the scale of the data, so can be used to compare forecasts across data sets with different scales.

