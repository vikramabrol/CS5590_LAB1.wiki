# Lab Assignment 1

## Question 1

#### I. Introduction

This program utilizes string and list manipulation. A user input is provided and the program works on the input to provide unique set of characters without repeat.

#### II. Objectives

The goal of this program is to find the longest sub-string from a given string input. No characters shall repeat in the output.

#### III. Approaches/Methods

In this program, input string is converted to a list. An output list is initiated, we run a for loop through the input list and we check for common elements in the initiated output list. If there's no match, the element is appended to the output list. We join the output list into a string using the ```.join() method```.

#### IV. Workflow
Input string is converted to a list. An empty output list is initiated. Run a for loop through the input list to compare against elements in the output list, in case of no match append to the output. Use the join method to display a unique string.

#### V. Datasets (if applicable)
NA

#### VI. Parameters
Input string
```# Program to find the longest substring without repeating characters
string_input = input("Enter a string containing the word python: ")
list_string = list(string_input)

# print(list_string)

# initiate an empty list that will be used to get unique list
unique_string_list = []
for i in list_string:
    if i not in unique_string_list:
        unique_string_list.append(i)
print(''.join(unique_string_list))
```

#### VII. Evaluation & Discussion
This could have been achieved by using string manipulation but this method seems to get the job done as well.

#### VIII. Conclusion
Unique set of characters are returned from an input string.

Here's the screenshot of the execution.
![Question_1](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_1/Question_1%20execution.PNG)

#### IX. References

Class Notes
