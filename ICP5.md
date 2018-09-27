# ICP5
## Statistics

The stock market data set consists of 4 separate datasets: NASDAQ/AAPL, NASDAQ/INTC, NYSE/GE, NYSE/IBM. Each is set up in the same way, so a table with a standard schema needs to be created to accept the CSV data. The data is already partitioned by market type and ticker symbol, so include this partitioning in the table.
```SQL
CREATE TABLE IF NOT EXISTS stocks (
  date      STRING,
  open      FLOAT, 
  high      FLOAT,
  low       FLOAT,
  close     FLOAT,
  volume    INT,
  adj_close FLOAT
)
PARTITIONED BY (market STRING, symbol STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';

LOAD DATA LOCAL INPATH '/home/cloudera/Desktop/thinkbig-hive-tutorial/data/stocks/input/plain-text/NYSE/GE' 
OVERWRITE INTO  TABLE stocks PARTITION (market='NYSE',symbol='GE');

LOAD DATA LOCAL INPATH '/home/cloudera/Desktop/thinkbig-hive-tutorial/data/stocks/input/plain-text/NYSE/IBM' 
OVERWRITE INTO  TABLE stocks PARTITION (market='NYSE',symbol='IBM');

LOAD DATA LOCAL INPATH '/home/cloudera/Desktop/thinkbig-hive-tutorial/data/stocks/input/plain-text/NASDAQ/AAPL' 
OVERWRITE INTO  TABLE stocks PARTITION (market='NASDAQ',symbol='AAPL');

LOAD DATA LOCAL INPATH '/home/cloudera/Desktop/thinkbig-hive-tutorial/data/stocks/input/plain-text/NASDAQ/INTC'
OVERWRITE INTO  TABLE stocks PARTITION (market='NASDAQ',symbol='INTC');
```

Determine the average open, high, low, close, and adjusted closing prices as well as the average market volume for each ticker symbol.
```SQL
SELECT market, symbol, avg(open), avg(high), avg(low), avg(close), avg(volume), avg(adj_close)
FROM stocks
GROUP BY market, symbol;
```
![](https://github.com/Viral1101/big_data/blob/master/ICP5/statistics.PNG)
***
## WordCount
Using the shakespeare dataset, set up a basic table to accept each line of the dataset and load the data.
```SQL
CREATE TABLE IF NOT EXISTS shakespeare(words STRING);

LOAD DATA LOCAL INPATH "/home/cloudera/Desktop/thinkbig-hive-tutorial/data/shakespeare/input/" INTO TABLE shakespeare;
```
To count each word, the lines need to be split into individual words. This is accomplished with regular expressions \w+, keeping in mind to escape the backslash with a leading backslash. These split words then need to be exploded so that they each occupy their own cell so that they can be counted and are saved to an alias which signals the end of the sub-query. That data is then ordered by descending counts and limited to the top 20.
```SQL
SELECT word,count(word) as count
FROM (SELECT explode(split(words, '\\W+')) as word FROM shakespeare) w
GROUP BY word
ORDER BY count desc
LIMIT 20;
```
![](https://github.com/Viral1101/big_data/blob/master/ICP5/WordCount.PNG)
***
## Pattern
Using the same stocks table from before, look for the same averages when the opening price is at least 20% lower than the closing price.
```SQL
SELECT market,symbol,avg(open),avg(high),avg(low),avg(close),avg(volume),avg(adj_close)
FROM stocks
WHERE open>close*1.2
GROUP BY market,symbol;
```
![](https://github.com/Viral1101/big_data/blob/master/ICP5/pattern.PNG)
***
## Sqoop Export
In order to export a table from Hive into MySQL, a table needs to be prepared sharing the same schema.

The Hive schema:
```SQL
CREATE TABLE IF NOT EXISTS stocks (
  date      STRING,
  open      FLOAT, 
  high      FLOAT,
  low       FLOAT,
  close     FLOAT,
  volume    INT,
  adj_close FLOAT
)
PARTITIONED BY (market STRING, symbol STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
```

The partitions are not stored in the table itself, but rather as a directory structure containing tables with associated data. Therefore, these columns can be ignored for a basic export.

```SQL
CREATE TABLE stockTbl(
  stockDate      varchar(100),
  openPrice      float,
  highPrice      float,
  lowPrice       float,
  closePrice     float,
  volume         int,
  adj_closePrice float
);
```

Using the jdbc connector, connect to the MySQL database and target the new table. Export the file located at the end of the partition directories.
`sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table stockTbl --export-dir /user/hive/warehouse/stocks/market=NASDAQ/symbol=AAPL  -m 1
`
![](https://github.com/Viral1101/big_data/blob/master/ICP5/export.PNG)
![](https://github.com/Viral1101/big_data/blob/master/ICP5/export2.PNG)