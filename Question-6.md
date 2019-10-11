# Lab Assignment 1

## Question 6

#### I. Introduction

In this program, we apply the concepts of unsupervised learning on a dataset. K-Means clustering is used on the dataset to cluster data into similar groups. We chose the [AirBnB dataset from Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data) for this purpose. Silhoutte score is calculated after applying K-Means, PCA scaling is done on the data and then silhoutte score is compared to the pre-PCA score. Here we try to cluster similarly priced AirBnB rentals together based on different parameters such as number of reviews, availability and location.

#### II. Objectives

This program aims to collect a dataset, perform data analysis on it, cleans up nulls and then find correlated features, extracts those features and divides it into a number of clusters. The number of clusters is obtained by running the elbow method. Price data is analyzed using scatter plots and heat maps. Data scaling is done to normalize the data and then PCA analysis is performed on the scaled data. Silhoutte score is calculated both pre and post PCA analysis.

#### III. Approaches/Methods

User provides the airline details such as origin, destination and date of travel in airline class. Number of seats are input, Ticket class and ticket type are provided as input to ticket class and as a result, seat numbers and ticket prices are calculated. We divided the seats into rows and columns with each row having 5 (A, B, C, D, E) seats and number of seats/ 5 columns. We create a cartesian array of these to find all possible combinations of seats and assign it to the passenger depending on ticket class. For example, first 3 rows are business class and next 3 rows are first class, everything else is Economy. We also added a feature ticket type that checks if the passenger is an employee with the airline. If they are an employee, they get discounted ticket prices for all ticket classes. A seat is deducted from the total number of seats after each reservation until the plane runs out of seats.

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
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price_minimum_nights.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price_reviews.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_availability.png)
![Elbow](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/elbow_curve.png)
I. Introduction
II. Objectives
III. Approaches/Methods
IV. WorkflowV. Datasets (if applicable)
VI. Parameters
VII. Evaluation & Discussion
VIII. Conclusion