# Lab 1
***
## Introduction:
MapReduce is a framework for processing large amounts of data by using large clusters of commodity hardware(1). Data is mapped into <**key**, **value**> pairs, shuffled across nodes to collect like **keys** and gather the **values** into a new Iterable datatype and creates a new <**key**, **value**> pair. These new pairs are sent to the Reducer for final processing to output data.
***
## Objectives:
### Facebook Friends
Determine the friends a list of users have in common.

### Average Response Time
Determine the average response time for a variety of Child Protective Services offices.
***
## Approach:
### Facebook Friends
1. Using an input file with a specific format, separate the user from their friends list using the arrow delimiter.
1. Create a key grouping the user to each friend, ensure the key is created in alphabetical order.
1. Map this key to the full friends list.
1. After shuffling, compare the two friends lists to identify the common elements.
1. Build the output, concatenate the output to provide formatting, and write the output file.

### Average Response Time
1. Read data from a modified CSV from data.gov (https://data.ct.gov/api/views/t2tz-trh5/rows.csv?accessType=DOWNLOAD).
1. Create a key grouping the Region and Office and mapping it to the Response time in hours.
1. If the response time is missing, use a 0.
1. After shuffling, add up all the response times and, accounting for missing data points, take the average.
1. Map the existing keys to the newly calculated response times and output the data.
***
## Workflow:
### Facebook Friends
1. Take the first line of the input file and split it into user and friend list using "->" as a delimiter
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper-1.PNG)
1. 