# Lab Assignment 1

## Question 6

#### I. Introduction

In this program, we apply the concepts of unsupervised learning on a dataset. K-Means clustering is used on the dataset to cluster data into similar groups. We chose the [AirBnB dataset from Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data) for this purpose. We look at the prices of AirBnB rentals in different neighborhoods of New York by different criteria such as reviews, minimum nights stay, availability etc. Silhouette score is calculated after applying K-Means, PCA scaling is done on the data and then silhouette score is compared to the pre-PCA score. Here we try to cluster similarly priced AirBnB rentals together based on different parameters such as number of reviews, availability and location.

#### II. Objectives

This program aims to collect a dataset, perform data analysis on it, cleans up nulls and then find correlated features, extracts those features and divides it into a number of clusters. The number of clusters is obtained by running the elbow method. Price data is analyzed using scatter plots and heat maps. Dimensionality is reduced by getting rid of uncorrelated columns and also dropping nulls. Feature scaling is done to normalize the data and then PCA analysis is performed on the scaled data. Silhoutte score is calculated both pre and post PCA analysis.

#### III. Approaches/Methods
We took a data set from Kaggle source which shows Air BnB rental data. We tried to do an analysis of rental pricing data compared to different features. First we found correlation of price with other features. The data was found to not have so much correlation with other features but we picked the top features to analyse. Scatter plots of different variables such as minimum nights stay, reviews and availability were plotted. Here are the screenshots.

![HM](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6hm.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price_listings.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_minimum_nights.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price_reviews.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_availability.png)
#### IV. Workflow
An airline flight class is built with parameters as airline_number, origin, destination and date of travel. 
![Question_3a](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3a%20execution.PNG)

Another class with ticket and seat details is defined, here we ask for user input on number of seats on the plane. The default constructor takes inputs ticket_class and ticket_type. Ticket type tells us whether a passenger is an employee or not, ticket_class tells us what class is a passenger trying to book the ticket for, for example Business Class. An employee gets discounted tickets, ticket prices are calculated using method calculate_price and seats are assigned using method assign_seat.
![Question_3b](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3b%20execution.PNG)
![Question_3c](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3c%20execution.PNG)

Finally, the parent class passenger is built that takes airline and ticket classes as children using multiple inheritance. We declare the child classes construct and also pass passenger details to the passenger class such as last_name, first_name. A dictionary is built with all the passenger details such as name, assigned_seat, ticket_price and this information is printed when the passenger class is called and also number of remaining seats on the plane is printed.
![Question_3d](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3d%20execution.PNG)

#### V. Datasets (if applicable)
NA

#### VI. Parameters
Number of seats are input on the plane.
[Source Code for Airline Reservation](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Source%20code/Question_3.py)

#### VII. Evaluation & Discussion
This is still a work in progress in our opinion, we could add features such as airline name, also add a constraint to check on dates of travel so that number of seats gets reset depending on the date. Other features such as airline miles club member could be added. This is a rudimentary attempt at coming up with an airline reservation system. The program works well to assign a reservation as long as user enters same date and airline numbers as we are not checking to see if they entered the right information.

#### VIII. Conclusion
An airline reservation system is designed and tested by passing passenger details and booking a ticket.

Here's the screenshot of the execution.
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6a%20execution.PNG)
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6b%20execution.PNG)
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6c%20execution.PNG)
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6d%20execution.PNG)

![Elbow](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/elbow_curve.png)
I. Introduction
II. Objectives
III. Approaches/Methods
IV. WorkflowV. Datasets (if applicable)
VI. Parameters
VII. Evaluation & Discussion
VIII. Conclusion