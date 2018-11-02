# Spark Lab 1
## Objectives:
Using spark, process the Facebook friends problem, and use spark DataFrames to process input and answer intuitive questions.

## Dataframes
Using the WorldCups dataset, create a dataframe by using a schema defined by a `StructType`, ask 10 intuitive questions of the data, ask 5 of them using RDDs instead of Dataframes and note the differences.

## Data
The data set is read as a text file and split at the end of the line into separate lines. The first line contains headers so it can be dropped as the schema will add it's own headers later. Each line of this rdd can be split by the comma delimiter and each item can then be mapped into a Row object with proper type correction for each insertion.
```scala
 //Get the data in the csv, and separate the lines based on the end of line character.
    //  Also, drop the first row since the headers aren't necessary.
    val input1 = sc.textFile("E:\\School\\Hadoop Class\\Spark\\DF2\\SparkDataframe\\res\\WorldCups.csv").flatMap(x=>x.split("\n"))
        .mapPartitionsWithIndex{ (i, iter) => if (i==0) iter.drop(1) else iter }

    //From the input rdd, split the csv into separate values by the comma, and insert those values into a Row with type corrections.
    // The attendance numbers need to have the punctuation removed in order to process.
    val rowRdd = input1.map(_.split(","))
      .map(x=>Row(x(0).toInt,x(1),x(2),x(3),x(4),x(5),x(6).toInt,x(7).toInt,x(8).toInt,x(9).replaceAll("\\.","").toLong))
```

A schema is prepared as a `StructType` composed of a sequence of `StructField`s. The fields are appropriately labeled and typed according to the data that will be held in each column. The `rowRdd` can then be converted into a dataframe with schema.
```scala
//Create a schema to fit the data in WorldCups.csv
    val schema = StructType{
      Seq(
        StructField("Year", IntegerType, true),
        StructField("Country", StringType, true),
        StructField("Winner", StringType, true),
        StructField("Second", StringType, true),
        StructField("Third", StringType, true),
        StructField("Fourth", StringType, true),
        StructField("Goals", IntegerType, true),
        StructField("Teams", IntegerType, true),
        StructField("Matches", IntegerType, true),
        StructField("Attendance", LongType, true)
      )
    }

    //Apply the schema to the rowRdd
    val df = spark.createDataFrame(rowRdd,schema)
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/data.PNG)
***
## Questions
### How many times has each country that has won the World Cup done so?
The winners need to be gathered and counted by their occurrence. This is done by using `groupBy` and `count` in a dataframe. It takes a few more steps with an RDD; each winner needs to be mapped to a 1, and then `reduceByKey` to add up the ones.
```scala
    //How many times has each country that has won the World Cup, won?
    df.groupBy("Winner").count().orderBy(desc("count")).show
    println(rowRdd.map(x=>(x(2),1))
      .reduceByKey(_+_)
      .sortBy(x=>x._2,false)
      .collect()
      .mkString("\n"))
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/winners.PNG)

### Which host countries have won while hosting the World Cup?
Using dataframes, this can be done similarly to SQL in that the entry of the column can be selected if it matches the entry in another column. To do the same with an RDD, the host country needs to be mapped with a unique row identifier, in this case the year, to a 1, and then unioned to another RDD where the winning country is mapped with the unique row identifier to a 1. Counting, then, is done with `reduceByKey`.
```scala
    df.select("Country").where("Country = Winner").show
    println(rowRdd.map(x=>((x(1),x(0)),1))
      .union(rowRdd.map(x=>((x(2),x(0)),1)))
      .reduceByKey(_+_)
      .filter(x=>x._2>1)
      .map(x=>(x._1._1,x._1._2))
      .collect()
      .mkString("\n"))
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/host_winners.PNG)

### Is there a correlation between goals scored and attendance numbers?
Dataframes have built in stat functions, which makes performing various math problems simple. (See next question for result)
```scala
    //Is there a correlation between goals scored and attendance numbers?
    println(df.stat.corr("Goals","Attendance"))
```

### Is there also a correlation of attendance to time?
There is a stronger correlation of attendance to the advancement of time than to goals scored. Since there are also more matches being played, the correlation of goals with attendance numbers may be incidental.
```scala
    //Is there also a correlation of attendance to time?
    println(df.stat.corr("Year","Attendance"))
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/corrs.PNG)

### How many times has the host country placed?
Using dataframes, this can be accomplished by selecting the Host country where it is also the winner for each placement category, unioning the results together and counting. With RDDs, the process is similar, but it needs to go through a few `reduceByKey` steps. The first reduce step increments the counters when the host country/year pair matches the placement/year pair. Any value greater than 1 indicates a host/placement match, so 1's are filtered out. Each can then be remapped as a (1,1) pair and `reducedByKey` again to count (the code takes an intermediate step to count the occurences by country).
```scala
//How many times has the host country placed?
    val hostPlaces: Long = df.select("Country").where("Country = Winner")
      .union(df.select("Country").where("Country = Second"))
      .union(df.select("Country").where("Country = Third"))
      .union(df.select("Country").where("Country = Fourth"))
      .count()
    println(hostPlaces)
    println(rowRdd.map(x=>((x(1),x(0)),1))
      .union(rowRdd.map(x=>((x(2),x(0)),1)))
      .union(rowRdd.map(x=>((x(3),x(0)),1)))
      .union(rowRdd.map(x=>((x(4),x(0)),1)))
      .union(rowRdd.map(x=>((x(5),x(0)),1)))
      .reduceByKey(_+_)
      .filter(x=>x._2>1)
      .map(x=>(x._1._1,1))
      .reduceByKey(_+_)
      .map(x=>(1,x._2))
      .reduceByKey(_+_)
      .map(x=>x._2)
      .flatMap(x=>List(x))
      .collect()
      .mkString("\n"))
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/nums.PNG)

### What percentage of World Cups has a host country placed?
This is similar to the previous question but adds in a totaling step. The denominator for the RDD is obtained by mapping (1,1) for each item and reducing. (See previous question for results)
```scala
    val totalCups: Long = df.select("Year").count()
    val percent: Double = hostPlaces.toDouble/totalCups.toDouble
    println(percent)
    val numerator = rowRdd.map(x=>((x(1),x(0)),1))
      .union(rowRdd.map(x=>((x(2),x(0)),1)))
      .union(rowRdd.map(x=>((x(3),x(0)),1)))
      .union(rowRdd.map(x=>((x(4),x(0)),1)))
      .union(rowRdd.map(x=>((x(5),x(0)),1)))
      .reduceByKey(_+_)
      .filter(x=>x._2>1)
      .map(x=>(x._1._1,1))
      .reduceByKey(_+_)
      .map(x=>(1,x._2))
      .reduceByKey(_+_)
      .map(x=>x._2)
      .flatMap(x=>List(x))
      .collect()
      .mkString("").toDouble
    val denominator = rowRdd.map(x=>(1,1))
        .reduceByKey(_+_)
        .map(x=>x._2)
        .flatMap(x=>List(x))
        .collect()
      .mkString("").toDouble
    println(numerator/denominator)
```

### What is the average number of goals per match per year?
The differences in this step aren't too bad. The dataframes version is easier to read as it doesn't require a slightly more complicated closure.
```scala
    df.select("Year", "Goals", "Matches").withColumn("Average",$"Goals"/$"Matches").show()
    println(rowRdd.map { case (x) =>
      val divide = x(6).toString.toDouble / x(8).toString.toDouble
      (x(0), divide)
    }
      .collect()
      .mkString("\n"))
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/averages.PNG)

### How many times has each country, that has placed done so?
The placement columns are unioned together, `groupedBy` and counted.
```scala
    //How many times has each country, that has placed done so?
    df.select("Winner")
      .union(df.select("Second"))
      .union(df.select("Third"))
      .union(df.select("Fourth"))
      .groupBy("Winner")
      .count()
      .orderBy(desc("count"))
      .show()
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/placements.PNG)

### How many World Cups had the correct number of teams for a proper tournament structure? ie. a power of 2
In order for a tournament to end up with only 2 participants in the final, the number of participants must be a power of 2. Using dataframes math functions, take the log base 2 of the number of teams. Use `endsWith` to determine if the result is a whole number, and then count only the results where that is true, and, therefore, is a power of 2.
```scala
    //How many World Cups had the correct number of teams for a proper tournament structure? ie. a power of 2
    println(df.select("Teams")
      .withColumn("log",log(2,"Teams").endsWith(".0"))
      .where("log=true")
      .count())
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab1/Documentation/years.PNG)

### How many years has it been since the men's USA team has placed?
The dataset most likely represents Men's World Cup data, as the Women's USA team won in 2016 and they switch every two years between sexes. So, how long has it been since the Men's USA team has placed, at all? This needs to find the max year in which USA placed and subtract that from the current year. (See previous question for results)
```scala
    df.select("Year", "Winner", "Second", "Third", "Fourth")
      .where("Winner like 'USA' OR Second like 'USA' OR Third like 'USA' OR Fourth like 'USA'")
      .drop("Winner","Second","Third","Fourth")
      .withColumn("Year",year(current_date())-max("Year"))
      .show()
```