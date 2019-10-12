# Lab Assignment 1

## Question 7

#### I. Introduction

This program will apply the natural language toolkit and natural language processing libraries in python for text analysis. We'll read the data from an input file, tokenize the text into words and apply lemmatization on top. Further analysis using trigrams and trigram frequency is performed.

#### II. Objectives

The goal of this program is to perform some text analysis on an input file. NLTK and NLP libraries are used to find most repeated patterns in the input text file. Word and sentence tokenization is performed, trigram analysis is done, 10 most common trigrams are found after punctuation and white space have been removed. After that, sentences with those most common trigrams are found and joined into a string and printed.

#### III. Approaches/Methods

We use the NLTK and NLP libraries to perform this task. Word and sentence tokenization are used to separate out the words and sentences. Ngrams of 3 are formed on words. Counter from collections library is used to find the count of individual trigrams. Most common trigrams are found and compared against the sentences.The sentences with 10 most common trigrams are concatenated into one big output. Here's the achieved output
![7c](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_7/Question_7c%20execution.PNG)

#### IV. Workflow

We use word tokenization and sentence tokenization to perform this task. NLTK utility ngrams is used to find trigrams. First lemmatization is performed on the input file, punctuation are removed along with linefeeds and white spaces from the lemmatized results. Trigrams are formed on the word tokens without the punctuation, 10 most common are found. These 10 trigrams are compared against the sentences from the text file and the lines containing the 10 most common trigrams are found and concatenated to form one big string.

#### V. Datasets (if applicable)
NA

#### VI. Parameters
input text file.

#### VII. Evaluation & Discussion
This is a simple text analysis where we use inbuilt python libraries to evaluate words and sentence frequency. We use NLTK utility ngrams to figure out the trigrams and then use simple list analysis to find out which sentences have the most common trigrams.

#### VIII. Conclusion
The text file is analyzed for words and sentences. 10 most common trigrams are obtained and sentences with these trigrams are found and concatenated into one big string. Here are the screenshots of the execution.
![7a](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_7/Question_7a%20execution.PNG)
![7b](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_7/Question_7b%20execution.PNG)
![7c](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_7/Question_7c%20execution.PNG)

#### IX. References

Class Notes