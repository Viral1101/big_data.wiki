# Spark_ICP6

## Spark Graph Frames

### Triangles
Calculate how many triangles each node is involved in by setting up a GraphFrame with nodes and edges (input,output in here). Rename some of the columns to a format expected by the processor: id, src, and dst.
```scala
    val input = stations.select("station_id", "name")
      .distinct()
      .withColumnRenamed("station_id","id")
    val output = trips.select("Start Terminal", "End Terminal", "Duration")
      .distinct()
      .withColumnRenamed("Start Terminal","src")
      .withColumnRenamed("End Terminal","dst")

    val g = GraphFrame(input,output)

    val results = g.triangleCount.run()
    results.select("id","count").show()
```
Output:
```
+---+-----+
| id|count|
+---+-----+
| 51|  561|
|  7|   81|
| 54|  561|
| 11|   90|
| 29|   33|
| 69|  561|
| 42|  561|
| 73|  561|
| 64|  561|
|  3|   63|
| 30|   10|
| 34|   26|
| 59|  561|
|  8|   61|
| 22|   15|
| 28|   33|
| 16|   73|
| 35|   30|
| 71|  561|
| 47|  561|
+---+-----+
```

### BFS
Find the shortest path between two nodes. In this example we're looking for the shortest path between two nodes with respect a landmark. Not all landmarks have paths between them, so be careful in selecting the nodes. Here we're looking for the shortest path between Palo Alto and Mountain View with a maximum path of 2 (it takes too long to process without this limitation).

```scala
val input = stations.select("station_id", "landmark")
      //.distinct()
      .withColumnRenamed("station_id","id")
    val output = trips.select("Trip ID", "Duration", "Start Terminal", "End Terminal")
      .distinct()
      .withColumnRenamed("Start Terminal","src")
      .withColumnRenamed("End Terminal","dst")

    val g = GraphFrame(input, output)

    val paths = g.bfs.fromExpr("landmark = 'Palo Alto'").toExpr("landmark = 'Mountain View'").maxPathLength(2).run()
    paths.show()
```
Output:
```
+--------------+--------------------+------------------+
|          from|                  e0|                to|
+--------------+--------------------+------------------+
|[35,Palo Alto]| [848480,4150,35,32]|[32,Mountain View]|
|[36,Palo Alto]| [893851,1178,36,29]|[29,Mountain View]|
|[36,Palo Alto]| [903512,1374,36,29]|[29,Mountain View]|
|[38,Palo Alto]| [870958,1168,38,33]|[33,Mountain View]|
|[36,Palo Alto]| [905214,4851,36,28]|[28,Mountain View]|
|[35,Palo Alto]|[855569,16852,35,28]|[28,Mountain View]|
|[35,Palo Alto]| [887517,1447,35,31]|[31,Mountain View]|
|[38,Palo Alto]| [893077,1124,38,31]|[31,Mountain View]|
|[37,Palo Alto]| [911542,2430,37,29]|[29,Mountain View]|
|[38,Palo Alto]| [862521,1302,38,31]|[31,Mountain View]|
|[35,Palo Alto]| [858009,1305,35,31]|[31,Mountain View]|
|[36,Palo Alto]| [847411,2123,36,29]|[29,Mountain View]|
|[36,Palo Alto]| [851596,1045,36,29]|[29,Mountain View]|
|[36,Palo Alto]| [874023,1064,36,29]|[29,Mountain View]|
|[38,Palo Alto]| [863458,1038,38,31]|[31,Mountain View]|
|[34,Palo Alto]| [878678,1895,34,28]|[28,Mountain View]|
|[34,Palo Alto]| [878677,1930,34,28]|[28,Mountain View]|
|[38,Palo Alto]| [864207,2768,38,32]|[32,Mountain View]|
|[36,Palo Alto]| [889477,1500,36,29]|[29,Mountain View]|
|[35,Palo Alto]| [863798,1358,35,31]|[31,Mountain View]|
+--------------+--------------------+------------------+
only showing top 20 rows
```
### PageRank
This calculates the "importance" of each node via how many other nodes are pointing towards it, or in the case of the used data set, how many other nodes travel to it.
```scala
val input = stations.select("station_id", "name")
      .distinct()
      .withColumnRenamed("station_id","id")
    val output = trips.select("Trip ID", "Duration", "Start Terminal", "End Terminal")
      .distinct()
      .withColumnRenamed("Start Terminal","src")
      .withColumnRenamed("End Terminal","dst")

    val g = GraphFrame(input, output)
    val ranks = g.pageRank.resetProbability(0.15).maxIter(1).run()
    ranks.vertices.select("id","pagerank").show()
    ranks.edges.select("src","dst","weight").show()
```