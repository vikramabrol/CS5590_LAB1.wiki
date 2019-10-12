# Lab Assignment 1

## Question 5
Reference Link: [Dataset URL](https://www.kaggle.com/rajeevw/ufcdata)

#### I. Introduction

This question is to apply different types of classification on a data set we found, which is UFC fighting championship dataset. This data set is to predict the chance of win in ta fight with the variables provided. We will use K-NN, Naïve Bayes and support vector machine (SVM) to compare which classification model provide the highest value of accuracy for the model prediction.

#### II. Objectives 

This data set is to predict the chance of win in a fight of a player with the variables provided. It is based on a few factors selected through feature selection method to predict the model. 

#### III. Approaches/Methods

In this question, we first clean the dataset because this is a huge data set with 145 variables. Then, we will check the correlation of dependent and independent variables to pick the feature. This will help us to create a better fit model and higher accuracy. Lastly, we will apply 3 different classification methods to compare which will provide a better accuracy. 

#### IV. Workflow

For this project, we pick our data set, which is UFC data, then we clean the data by only choosing relevant data, the dependent variable in this project is R player winning number. With this, we find the correlation of feature and pick the top 9 variables, and then we pick one categorical variable and transform into numerical. Then we check the null and fill the null with mode number. We then look heatmap to see the features we selected. The then we split test and train data in dataset. Once we done, then we apply the train data to train the model for 3 different methods, which are SVM, naïve bayes and K-nn classification methods. And apply the model on test data individually. 

![Heatmap1](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_5/Question_5hm_1.PNG)
![Heatmap2](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_5/Question_5hm_2.PNG)

#### V. Datasets (if applicable)

The data set is pick from Kaggle website (the link is show above), this dataset has 5144 data points and it has 145 variables. However, in this study has only pick 9 variables include dependent variable. The dependent variable is winning number, and the other variables are independent variables, which included total round of fight, longest win streak, win number by unanimous judge decision, win by knock out, win by submission, total title bouts, the stance of the player, and number of lost in fight. The variable is chosen based the correlation value compare with dependent variable. 

#### VI. Parameters

In this data set, we apply correlation to do our feature selection out from 145 features. Then, the parameters we using in this question are K-NN classification, Naïve bayes classification and SVM classification to predict the model for the winning number. For K-NN classifier, we use k=5 to find the accuracy, because it has provide the best accuracy after testing with value of 3, 5, 7, and 9. For svm, we use rbf as the kernel.

#### VII. Evaluation & Discussion

In the accuracy number, naïve bayes has reported with 65.14, SVM has reported with 74.15 and K-nn has reported with 66.31. This study has found that SVM has given the best accuracy for this data set. 

#### VIII. Conclusion

This question has give us a opportunity to predict a model of the chance of winning on R player by using classification modeling. The finding has showed that support vector machine can provide the best accuracy of the model. The potential reason for SVM show a better accuracy because there are many features in this model.

![5](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_5/Question_5a%20execution.PNG)
![5](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_5/Question_5b%20execution.PNG)
![5](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_5/Question_5c%20execution.PNG)
![5](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_5/Question_5d%20execution.PNG)

#### IX. References

Class Notes