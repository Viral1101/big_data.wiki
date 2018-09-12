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
_Mapper_
1. Take the first line of the input file and split it into user and friend list using "->" as a delimiter.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper-1.PNG)
1. Store the full friends list to be used for output later.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper-2.PNG)
1. Split the friends list into a String array.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper-3.PNG)
1. Combine the user with each individual friend in their friends list and ensure it is recorded in alphabetical order.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper-4.PNG)
1. Map the user/friend combination to the full friends list.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper-5.PNG)

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsMapper.PNG)

_Reducer_
1. Instantiate an empty string, a counter, and two empty List<String> objects to store the two friends lists passed in by the Mapper.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsReducer-1.PNG)
1. Parse each friends list using the comma delimiter, and store in a List<String> object.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsReducer-2.PNG)
1. Ensure that both lists have at least one element, and iterate through both friends lists to identify common friends. Save any common friends to the previously instantiated String.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsReducer-3.PNG)
1. Format the results and write the output.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsReducer-4.PNG)

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/FriendsReducer.PNG)