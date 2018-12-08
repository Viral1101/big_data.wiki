# Spark_Lab2
## Goal
Perform word count on live Twitter data.
## Method
A spark streaming context was created and used to instantiate a TwitterUtils stream. Arguments were passed to the stream in order to filter the tweet for desired content, in this case "avengers" was chosen. The stream is composed of individual tweet RDDs, so each tweet, or status in this context, has its .getText flat mapped to a 1. This is subsequently reduced using addition, and is kept track of by using updateStateByKey and a checkpoint file.

```scala
System.setProperty("hadoop.home.dir", "E:\\winutils")
    // Create the context with a 1 second batch size
    val conf = new SparkConf()
      .setMaster("local[2]")
      .setAppName("twitterinformatics2")
    val ssc = new StreamingContext(conf, Seconds(10))
    ssc.checkpoint("E:\\log")


    //accept text filters from the arguments
    val filters = args.take(args.length)

    //get a twitter stream using the text filters, indicated to use the properties file for credentials with None
    val stream = TwitterUtils.createStream(ssc, None, filters)

    //flat map tweets into individual words and count them, keep a running tally with updateStateByKey
    val tweetWordCount = stream.flatMap(status=>status.getText.split(" "))
      .map(word=>(word,1))
      .reduceByKey(_+_)
      .updateStateByKey[Int](updateFunction _)

    tweetWordCount.print()
```

The update function is one I have used previously to check if words are already present, and to add them if they are, keep the old value if they aren't, and add new values to the batch if they don't already exist.

```scala
def updateFunction(newValues: Seq[Int], runningCount: Option[Int]): Option[Int] = {
    var result: Option[(Int)] = null
    if(newValues.isEmpty){ //check if the key is present in new batch if not then return the old values
      result=Some(runningCount.get)
    }
    else{
      newValues.foreach { x => {// if we have keys in new batch ,iterate over them and add it
        if(runningCount.isEmpty){
          result=Some(x)// if no previous value return the new one
        }else{
          result=Some(x+runningCount.get) // update and return the value
        }
      } }
    }
    result
  }
```
### Output
The results are a growing tally of words seen by the processor, here are two iterations:
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab2/result1.PNG)
![](https://github.com/Viral1101/big_data/blob/master/Spark_Lab2/result2.PNG)
## Discussion
Twitter streaming is fairly straightforward, but can be very space intensive depending on the use case. This was a fun project and gave a lot of guidance for how to implement TwitterStreaming for the project.