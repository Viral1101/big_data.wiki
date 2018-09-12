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

### Average Response Time
_Process image_
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/Untitled%20Diagram.png)

_Mapper_
1. Parse a line of CSV data and save the Region information, located in the 3rd column, and the Office information, located in the 4th column, together as a key.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseMapper-1.PNG)
1. Save the Response time (in hours), located in the 5th column, to be the mapped value.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseMapper-2.PNG)
1. Write the Mapper output as <(Region: Office), (Response Time)>
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseMapper-3.PNG)

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseMapper.PNG)

_Reducer_
1. Initialize a variable to count the values (except 0's as these are missing data), and to save the sum of each of the response times for each Region/Office combination.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseReducer-1.PNG)
1. Calculate the average response time and write the Region/Office key with the Average value as output.
![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseReducer-2.PNG)

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/ResponseReducer.PNG)
***
## Datasets
### Facebook Friends
_Input_

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/friends_input.PNG)
[input.txt](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/input/input.txt)

### Average Response Time
_Input_

![Selection of the input csv](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/response_input.PNG)

[input.csv](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/input/Child_Protective_Service_Reports_Accepted_by_State_Fiscal_Year__Response_Time_and_Type.csv)
***
## Limitations
### Facebook Friends
The input must be formatted in the style: {user}->{user,user,user}.

### Average Response Time
The input must have key information in the 3rd and 4th columns to create a unique identifier from other locations. The input must also have response time recorded as a number in the 5th column. Column headers need to be removed, and, compared to the original data, response times need to be reformatted into numbers including recoding missing data into 0's.
***
## Discussion
### Facebook Friends
Using the provided input, the algorithm matches the common elements in each user's friends list. The output comports with the lists obtained manually.
_Output_

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Facebook%20Friends/Documents/Screenshots/friends_output.PNG)

### Average Response Time
Using the provided input, average response times over various offices and regions over several years are calculated and comport with manual calculations.

_Output_

![](https://github.com/Viral1101/big_data/blob/master/Lab%201/Response%20Time/Documents/Screenshots/response_output.PNG)
***
## References
1. [https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html#Overview](https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html#Overview)