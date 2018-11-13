# Spark_ICP5
### Read CSVs to Dataframes
The trip data sets have a natural connection using the name of the bike station, so these data sets will be read in.
```scala
val stations = spark.read.option("header", "true").csv("C:\\Users\\Dave\\Downloads\\201508_station_data.csv")
val trips = spark.read.option("header", "true").csv("C:\\Users\\Dave\\Downloads\\201508_trip_data.csv")
```
### Rename column headers to use them in the GraphFrame
```scala
    val input = stations.select("name", "lat", "long", "landmark")
      .distinct()
      .withColumnRenamed("name","id")
    val output = trips.select("Start Station", "End Station", "Duration")
      .distinct()
      .withColumnRenamed("Start Station","src")
      .withColumnRenamed("End Station","dst")
```
### Display data
Create the GraphFrame from the two prior data frames and show a few vertices and edges. Using the edges, they can be grouped and counted to tally the number of in-degrees, and out-degrees for each node.
```scala
    val g = GraphFrame(input,output)
    g.vertices.show(10)
    g.edges.show(10)
    g.edges.groupBy("dst").count().show()
    g.edges.groupBy("src").count().show()
```
![](https://github.com/Viral1101/big_data/blob/master/Spark_ICP5/in_vertex.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Spark_ICP5/out_vertex.PNG)