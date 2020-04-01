# Contents
1. [Introduction](https://github.com/Gilgamesh69/Sibyl/wiki/Regression/_edit#what-is-regression)
2. [Types of Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression/_edit#types-of-regression)
3. [Simple Regressions](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#simple-regressions)
4. [Advanced Regressions](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#advanced-types-of-regression)
5. Measuring how good a regression is
6. How to pick a regression
# What is Regression?
* regression is taking a plot of points and making a line or function to best describe the points
* used for forecasting the future or just understanding data available.
* can be used to reduce data. why would u want to reduce data? well if you have a set of ten thousand points that can be pretty much summed up by y = x , then that's better for both execution and memory performance.
* can be used for tons of variables at once, though you wont really be able to visualize it beyond 3. Yeah you can use one line to predict weight based on a linear combination of height, caloric intake, exercise, tv watching, time asleep however many, with ONE single line.
* next point you can make one line to fit a limitless amount of variables. It can be the best fitting line to describe these combos but even if it fits it the best it can doesn't mean it will be good at predicting. 
* there are tons of regressions, straight lines, curved lines, lines with even more curves, circular lines, tons of different lines.
* There are advantages and disadvantages of each regression depending on situation. For our purposes we will be going in detail on how and when to choose a certain type of regression to speed up processing time.
# Types of Regression
**Simple regressions** - these are simple(not so simple) methods to fit a line to a curve
* [Linear Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression/_edit#linear-regression)
* [Logarithmic Regression ](https://github.com/Gilgamesh69/Sibyl/wiki/Regression/_edit#logarithmic-regression)
* [Polynomial Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression/_edit#polynomial-regression)

**Advanced Regression** - fitting a line to a curve with extra steps

* [Quantile Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression/_edit#quantile-regression)
* [Ordinal Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#ordinal-regression)
* [Ridge Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#ridge-regression)
* [Lasso Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#lasso-regression)
* [Elastic Net Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#elastic-net-regression)
* [Principal Component Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#principal-component-regression-pcr)
* [Partial Least Squares Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#partial-least-squares-regression-pls)
* [Support Vector Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#support-vector-regression)
* [Poisson Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#poisson-regression)
* [Quasi Poisson Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#quasi-poisson-regression)
* [Negative Binomial Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#negative-binomial-regression)
* [Cox Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#cox-regression)
* [Tobit Regression](https://github.com/Gilgamesh69/Sibyl/wiki/Regression#tobit-regression)
# Simple Regressions
## Linear Regression
![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Linear_regression.svg/220px-Linear_regression.svg.png)
### Creation Method
Given 2 columns X and Y, Y being the dependent variable (target we're trying to predict)
1. **SP** - sum of products = E (x_i - x_mean) * (y_i - y_mean)
2. **SST** - total sum of squares = E (x_i - x_mean)^2
3. **Slope** - the slope of the line = SP / SST
4. **intercept** - y intercept of the line = y_mean - (slope * x_mean)
5. **f(x)** - the prediction function, given a known value of x, predict a y value.

## Logarithmic Regression
![](https://datascienceplus.com/wp-content/uploads/2016/02/NLS_1.png)
## Polynomial Regression
![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d2/Loess_curve.svg/440px-Loess_curve.svg.png)

**Polynomial regression is hard and looks like this: y = x^3 + x^2 + x + b**
* Is a regression with multiple exponential terms with how many being given as a parameter
* The more terms you add, the time complexity increases exponentially.
* Usually high degree polynomials are not very useful. Even if an 8th degree polynomial fits the scatter plot perfectly,
It will probably be overfitted to the points and not useful to predicting future values.
* can be thought of as a multiple linear regression
### How its done
* Requires linear algebra and calculus
* using matrices to solve systems of equations
A polynomial is pretty much a multi-linear regression, for example a linear regression **y = mx+b** is a polynomial of 1 degree.
So to calculate a polynomial regression of degree 1 , which will be a linear regression,
![](https://latex.codecogs.com/png.latex?\inline&space;y&space;=&space;mx&space;&plus;&space;b\textup{&space;and&space;columns&space;X&space;and&space;Y.}\\*&space;\textup{To&space;start&space;lets&space;say&space;there&space;are&space;only&space;2&space;points.}\\*\\*&space;y_{1}&space;=&space;m(x_{1})&space;&plus;&space;b\\*&space;y_{2}&space;=&space;m(x_{2})&space;&plus;&space;b\\*\\*&space;\textup{Solve&space;these&space;equations}\\*&space;y_{1}&space;-&space;m(x_{1})&space;=&space;b\\*&space;y_{2}&space;=&space;m(x_{2})&space;&plus;&space;[y_{1}&space;-&space;m(x_{1})]&space;\textup{&space;,&space;simplify&space;}\\*&space;y_{2}&space;=&space;m(x_{2}&space;-&space;x_{1})&space;&plus;&space;y_{1}&space;\textup{&space;,&space;solve&space;}\\*&space;y_{2}&space;-&space;y_{1}&space;=&space;m(x_{2}&space;-&space;x_{1})\\*\\*&space;\frac{y_{2}&space;-&space;y_{1}}{x_{2}&space;-&space;x_{1}}&space;=&space;m\\*\\*&space;\textup{With&space;m&space;known&space;you&space;can&space;now&space;solve&space;for&space;}b)

# Advanced types of regression
## Quantile Regression
![](https://miro.medium.com/max/1410/1*r6rNyF8bm6TB68A_kx2IIw.png)
## Ordinal Regression
## Ridge Regression
![](https://qph.fs.quoracdn.net/main-qimg-2a88e2acc009fa4de3edeb51e683ca02.webp)
## Lasso Regression

## Elastic Net Regression
## Principal Component Regression (PCR)
## Partial Least Squares Regression (PLS)
## Support Vector Regression
## Poisson Regression
## Quasi Poisson Regression
## Negative Binomial Regression
## Cox Regression
## Tobit Regression

# Evaluation Methods
![](https://www.explainxkcd.com/wiki/images/2/24/curve_fitting.png)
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

