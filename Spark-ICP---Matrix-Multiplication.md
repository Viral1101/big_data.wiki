## Objective
Using Scala/Spark create a program to multiply to matrices.

## MatrixMultiply

After creating Spark Configuration and Context, the data needs to be gathered into the program.

```scala
// Get the input files defining the two matrices
    val input1 = sc.textFile("matrix1.txt")
    val input2 = sc.textFile("matrix2.txt")
```
Matrix 1
```
0 1
1 0
```
Matrix 2
```
2 3 4
5 6 7
```

Each element of the matrix needs to be split out by " " into individual elements to count the total number of elements in the matrix.
```scala
// Split the lines into each separate number to get the total amount of numbers
    val test = input1.flatMap(line => line.split(" "))
    val test2 = input2.flatMap(line => line.split(" "))
```

The rows also need to be quantified in order to calculate the number of rows.
```scala
// Organize the matrices into lists mapped to the corresponding rows
    val lines1 = input1.zipWithIndex().map{case (line,i) => (i,line.split(" ").toList)}
    val lines2_1 = input2.zipWithIndex().map{case (line,i) => (i,line.split(" ").toList)}

    // Calculate the rows and columns in each matrix
    val rows1 = lines1.count().toInt
    val cols1 = test.count().toInt/rows1

    val rows2 = lines2_1.count().toInt
    val cols2 = test2.count().toInt/rows2
```

The first matrix needs to be organized row-wise as ((row,col),number), and then strictly by row to allow for grouping the numbers by the row key.
```scala
val matrix1 = input1.zipWithIndex().flatMap{case (line,i) => line.split(" ").toList}.zipWithIndex().map{case (x,i)=>
      var listRow = ListBuffer[(Int,Int)]()
      for (i<-0 to rows1-1){
        for (j<-0 to cols1-1){
          listRow.append((i,j))
        }
      }

      (listRow(i.toInt),x)}
      //Reorganize the matrix into (row,(col,number)) to allow for grouping by the row key
      .map(x => (x._1._1,(x._1._2,x._2.toInt)))
      .groupByKey()
```
```
(0,CompactBuffer((0,0), (1,1), (2,0))),(1,CompactBuffer((0,1), (1,0), (2,1)))
```

The second matrix needs to be organized column-wise as ((col,row),number), and then strictly by column to allow for grouping the numbers by the column key.
```scala
// Organize the matrix into ((col,row),number) at first
    val matrix2 = input2.zipWithIndex().flatMap{case (line,i) => line.split(" ").toList}.zipWithIndex().map{case (x,i)=>
      var listRow = ListBuffer[(Int,Int)]()
      for (i<-0 to rows2-1){
        for (j<-0 to cols2-1){
          listRow.append((j,i))
        }
      }

      (listRow(i.toInt),x.toInt)}

      //Reorganize the matrix into (col,(row,number)) to allow for grouping by the col key
      .map(x => (x._1._1,(x._1._2,x._2.toInt)))
      .groupByKey()
```
```
(0,CompactBuffer((0,2), (1,5), (2,8))),(2,CompactBuffer((0,4), (1,7), (2,10))),(1,CompactBuffer((0,3), (1,6), (2,9)))
```

Since the two matrices are organized row and column-wise, each row needs to be grouped with each column. This can be accomplished using a cartesian join. Since each element carries the row number (from Matrix 1) and the column number (from Matrix2) as the first element in each item (._1._1 and ._2._1), the resulting output can be assigned the correct output position (row,col) despite the shuffling that occurs in spark. The second element of each part of the RDD(._1._2 and ._2._2) contains two elements, the second of which is the number of interest. These need to be stored in a list so that they can be easily accessed to process the matrix multiplication function.
```scala
// Process the matrix multiplication
    val matrix3 = matrix2
      //Match each row in matrix 1 with each column in matrix 2
      // using a cartesion join
      .cartesian(matrix1)
      .map{case (x,y)=>
          //Store the matrix multiplication output to a mutable variable
          var out=0

          //Create list buffers to store each number
          val l1 = ListBuffer[Int]()
            x._2.foreach(f=> l1.append(f._2.toInt))
          val l2 = ListBuffer[Int]()
            y._2.foreach(f=>l2.append(f._2.toInt))

          //Iterate over each number in the listbuffers and multiply them
          // then add up the result for matrix multiplcation
          for(i<-0 to l2.size - 1){
            out += l1(i) * l2(i)
          }

        //Output the results as
        // ((row from matrix 1, col from matrix 2),result)
        ((y._1,x._1),out)
      }
```

Continuing with the previous matrix3, the resulting output needs to be reorganized to be row-wise and grouped by they row key. This can then be translated into output similar to the input.
```scala
//Reorganize the data as (row,(col,result)) to group the output by the row key
      .map(x=> (x._1._1,(x._1._2,x._2)))
      .groupByKey()
      //Reorganize the output as a matrix similar to the input
      .map{case (x) =>

        var list = ListBuffer[Int]()

        for(i<-0 to x._2.size-1){
          list.append(-1)
        }

        val nums = x._2.toArray

        for(j<-0 to x._2.size-1){
          list.update(nums(j)._1,nums(j)._2)
        }
          list.mkString(""," ","\n")
      }
```

```
5 6 7
10 12 14
```