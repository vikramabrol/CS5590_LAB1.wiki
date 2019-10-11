# Lab Assignment 1

## Question 4

#### I. Introduction

[UMKC Calendar of Events](https://www.umkc.edu/calendar/) is used for web scraping. The table of events is to be obtained for current month and documented into a spreadsheet that will be stored in the same format.

#### II. Objectives

The goal of this program is to use Beautiful soup python library to web scrape the UMKC calendar of events. The output will be stored in a spreadsheet.

#### III. Approaches/Methods
When we started working on this program initially, all we got back was javascript and none of the calendar events showed up as a result of web scraping. Here's a sample of that output.
![Question_4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/Question_4_js.PNG)
We had to obtain the URL for calendar of events URL from inspect element/ network tab. This gave us the right url to look up calendar events. 
```
#URL
"https://www.trumba.com/s.aspx?calendar=UMKC&widget=main&date=" + time.strftime('%Y%m%d') + "&index=0&srpc.cbid=trumba.spud.4&srpc.get=true"
```
![Question_4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/Question_4a%20execution.PNG)

#### IV. Workflow
Right URL is obtained from the inspect html page, html is part of body. We used regex subscript to obtain the right html
![Question_4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/html_wo_subscript.PNG)
```
# Since html was tagged inside of body of the scraped page, I did a subscript to end up with the right html
body_start = html.text.find('<!DOCTYPE html PUBLIC')
body_end = html.text.find('</html>') + 7
body_part = html.text[body_start:body_end]
body = BeautifulSoup(body_part, "lxml")
```
After this, the find function from beautifulsoup is used to find table class, table rows are scanned from 'tr' tag and data is found in 'td' tag. Some of the information is stored in 'th' tags. Row data and table header data are combined using pandas dataframe logic, data is given column headers based on observation of data. The relevant columns are picked and end result is stored in an excel file.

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
![4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/Question_4a%20execution.PNG)
![4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/Question_4b%20execution.PNG)
![4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/Question_4c%20execution.PNG)
![4](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_4/Question_4d%20execution.PNG)