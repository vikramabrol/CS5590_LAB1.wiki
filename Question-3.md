# Lab Assignment 1

## Question 3


#### I. Introduction

An airline ticket reservation system is designed using python concepts of class inheritance. Airline and passenger details are input to make a reservation. We added an extra step of asking for number of seats on a plane and depending on ticket class and type, features such as seats and ticket prices are assigned.

#### II. Objectives

The goal of this program is to design an airline ticket reservation system. Python concepts such as class inheritance and overloading are used to achieve this. Passenger details, airline and ticket class details are expected as input and depending on ticket class and type seats and ticket prices are calculated and assigned.

#### III. Approaches/Methods

User provides the airline details such as origin, destination and date of travel in airline class. Number of seats are input, Ticket class and ticket type are provided as input to ticket class and as a result, seat numbers and ticket prices are calculated. We divided the seats into rows and columns with each row having 5 (A, B, C, D, E) seats and number of seats/ 5 columns. We create a cartesian of these to find all possible combinations of seats and assign it to the passenger depending on ticket class. For example, first 3 rows are business class and next 3 rows are first class, everything else is Economy. A seat is deducted from the total number of seats after each reservation until the plane runs out of seats.

#### IV. Workflow
Sort the input list, using sorted. Initiate an output empty dictionary, compare keys and values in this dictionary to the indexed parts of input list; 0 index being the name of the student and 1 index being the course names and grades. Append the unique items to the keys and values of the dictionary.

#### V. Datasets (if applicable)
NA

#### VI. Parameters
List of tuples

```
# input list from Question 
input_list = [('John', ('Physics', 80)),
              ('Daniel', ('Science', 90)),
              ('John', ('Science', 95)),
              ('Mark', ('Maths', 100)),
              ('Daniel', ('History', 75)),
              ('Mark', ('Social', 95))]

# Sort the list items
new_list = sorted(input_list)
print(new_list)

# initiate empty dictionary that we'll add end results to
unique_list = {}

for i in new_list:
    if i[0] in unique_list:
        unique_list[i[0]].append(i[1])
    else:
        unique_list[i[0]] = [i[1]]
print(unique_list)
```

#### VII. Evaluation & Discussion
The sorting of the list initially helps in sorting the names and student courses, grades. After that, it's just about appending the already sorted data to keys and values of the output dictionary.

#### VIII. Conclusion
A sorted dictionary providing combined courses and grades for each student are returned.

Here's the screenshot of the execution.

![Question_3a](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3a%20execution.PNG)
![Question_3b](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3b%20execution.PNG)
![Question_3c](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3c%20execution.PNG)
![Question_3d](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3d%20execution.PNG)
![Question_3e](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_3/Question_3e%20execution.PNG)

I. Introduction
II. Objectives
III. Approaches/Methods
IV. Workflow
V. Datasets (if applicable)
VI. Parameters
VII. Evaluation & Discussion
VIII. Conclusion