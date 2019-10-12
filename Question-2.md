# Lab Assignment 1

## Question 2


#### I. Introduction

This program utilizes list, dictionary and tuple features. An input list of tuples is provided and the program is required to sort the list alphabetically as well as combine common items, the output is a dictionary. The list consists of student names, the courses they are taking and the grades in those courses respectively. If a student is taking more than one course, the output dictionary shall combine those subjects and also sort them alphabetically.

#### II. Objectives

The goal of this program is to take a list of tuples that consists of student names, the courses they are taking and the grades in those courses respectively. The output should be a dictionary of the combined student, course names and the grades in those courses with keys as student names and values as courses and the grades. The output should be sorted by course names and student names.

#### III. Approaches/Methods

The input list to sort is provided as part of the question. We'll sort that list first and then initiate an empty output string. The different part of the lists are accessed through index 0 and 1 and comparison is made to the output list. As a result of this comparison, data is appended to the keys and values of the output dictionary.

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

![Question_2](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_2/Question_2%20execution.PNG)

#### IX. References

Class Notes