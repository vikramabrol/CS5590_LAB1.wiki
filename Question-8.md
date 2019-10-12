# Lab Assignment 1

## Question 8


#### I. Introduction

This question is to analyze a multiple regression model. It is using multiple control variables and one output variable. The data set we using in this question is from Department of Transportation (DOT). It is about the airfare and the number of passengers for domestics flight in 4th quarter of 2002. This study will show the regression model based on few factors.

#### II. Objectives

Is to find out multiple regression model for the airfares. It use to predict the air fares by looking into different variables. This model will showed the airfares predicted by few variables, included the low-cost airline price, high end airline price, distance, average passenger per week, market share from major airline and market share from low-cost airline. The R-square and RMSE will be reported, and the coefficient will be reported as well.

#### III. Approaches/Methods

First, will clean the dataset to reduce the number of errors and look for the correlation of the dependent variable (average airfares) and independent variable. Airfares are usually depends on Then with the dataset, we are running multiple regression model and look at the coefficient of independent variables. There is 10 columns with 1000 rows of data. We will provide details below.

#### IV. Workflow

First, the dataset is read into python. Then perform descriptive stats on the data by choosing average airfare as our dependent variable. The output is showed in the screenshot. Then, we only choose the numeric variables to continue the data arrangement. We try to check the correlation of the variables to make sure there is no high collinearity. Meanwhile, we also check on the null number, and drop the null if there is any. We drop 2 variables, which are market share from high end airline and market share of low cost airline. After all the data is clean, then perform the train-test data split on data set to train the model with the train data and test the model on the test data. We will show the R-square and RMSE score at the result. In addition, we also show the coefficient of of the model. 

![skewness](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_8/question_8_skewness.png)
![heatmap](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_8/question_8_heatmap.png)

#### V. Datasets (if applicable)

The dataset was pick from http://users.stat.ufl.edu/~winner/data/airq402.txt, which has 1000 data points with 10 variables. This data set is predicting the airfare with all different variables, the data is collected in 4th quarter of 2002. Average airfares is our output variable and the independent variables have included, Departure City, Arrival city, distance between two cities, number of passenger per week, leading airline, leading airline market share (%), average price from leading airline, low-fare airline, low-fare airline market share (%), average price from low-fare airline. The data has run to see some descriptive stats as shown below:

```
airfare = pd.read_csv("airq402.csv")
#show descriptive stats and skewness with average airfare as output variables
print(airfare.avrg_fare.describe())
print("skewness:", airfare.avrg_fare.skew())
plt.hist(airfare.avrg_fare)
plt.show()
```

#### VI. Parameters

We use sklearn to get the linear regression model to run the train and test data.

```
##Build a linear model
data = airfare.select_dtypes(include=[np.number])
y = airfare.avrg_fare
X = data.drop(['avrg_fare'], axis=1)
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
                                    X, y, random_state=42, test_size=.33)

#build multiple regression model
from sklearn import linear_model
mlr= linear_model.LinearRegression()
model= mlr.fit(X_train,y_train)

##Evaluate the performance and visualize results
print ("R^2 is: \n", model.score(X_test, y_test))
predictions = model.predict(X_test)
from sklearn.metrics import mean_squared_error
print ('RMSE is: \n', mean_squared_error(y_test, predictions))
print('coefficients: \n', mlr.coef_)

actual_values = y_test
plt.scatter(predictions, actual_values, alpha=.75,
            color='b')
plt.xlabel('Predicted')
plt.ylabel('Y_test')
plt.show() 
```


#### VII. Evaluation & Discussion
The output has show the comparison between before EDA and after EDA, which we drop 2 least correlated variables in numerical features. 

R-square:0.9097327327564151

RMSE: 0.012258271895175218

Coefficient:[ 0.00303024 -0.00076379  0.07859248  0.71687111 -0.05945111  0.2122003 ]

The result has showed after EDA has provide a better fit model. 

![Question_8](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_8/Slide1.PNG)
![Question_8](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_8/Slide2.PNG)
![reg model](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_8/question_8_reg.model.png)

#### VIII. Conclusion

This model is strong fit model with the variables. R-square show a high value, which explain this is a great model fit. On the other hand, RMSE show a high value, which explain it might not be a great fit for the model. Hence, this study should be further research to find out the variable would potentially get a better significant level. 

#### IX. References

Class Notes