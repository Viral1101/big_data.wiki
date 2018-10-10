# Lab 2
***
# HIVE
## Objectives
Process Seinfeld episode data into a HIVE table, utilizing a complex data type, and perform queries on the data.

## Workflow
Responsibility for this section was split, with each partner designing 5 queries for the data. The partners imported data differently, both methods are demonstrated.

## Data import
### Dave:
The Seinfeld dataset contains fields for unique ID, season number, episode number (of that season), the episode title, the original date the episode aired, the writers of the episode, the director, and the season/episode identifier. Both the air date and the writers fields contain commas as a part of their contents. This causes an import problem since the fields are delimited by commas. To resolve this issue, all commas were replaced with pipes, and those pipes occurring with a space afterwards were returned to being commas. Similarly, all "and"s and "\ Story By "s were replaced with commas. The lone non-breaking space character was also removed.

To get the data into hive, first a table was created to store the base information. Then the data was loaded in from the csv.
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-create1.PNG)

This table was then duplicated using a select statement to split the writers string into an Array<String>.
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-create2.PNG)

### Vinay:

## Querries:
### Dave:

What percentage of the total run of the show does each season account for?

![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld-q1.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld1.PNG)

How many episodes aired in 1997?

![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld-q2.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld2.PNG)

How many episodes did each director direct?

![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld-q3.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld3.PNG)

How many episodes per season were written, at least in part, by Larry David?

![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld-q4.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld4.PNG)

What percent of episodes per season were written, at least in part, by Jerry Seinfeld?

![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld-q5.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Lab%202/Documentation/dave-seinfeld5.PNG)

### Vinay:

***
## Solr
### Objectives: 

### Workflow:
Solr processing was completed by Vinay.




***
## Cassandra
### Objectives:

### Workflow:
Cassandra processing was completed by Dave.