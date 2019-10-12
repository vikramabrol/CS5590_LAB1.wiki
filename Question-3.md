# Lab Assignment 1

## Question 3


#### I. Introduction

An airline ticket reservation system is designed using python concepts of class inheritance. Airline and passenger details are input to make a reservation. We added an extra step of asking for number of seats on a plane and depending on ticket class and type, features such as seats and ticket prices are assigned.

#### II. Objectives

The goal of this program is to design an airline ticket reservation system. Python concepts such as class inheritance and overloading are used to achieve this. Passenger details, airline and ticket class details are expected as input and depending on ticket class and type seats and ticket prices are calculated and assigned.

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
![Question_3e](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3e%20execution.PNG)

#### IX. References
Class Notes

[For Cartesian Product help](https://stackoverflow.com/questions/11144513/cartesian-product-of-x-and-y-array-points-into-single-array-of-2d-points)