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

The rows also need to be quantified in order to calculate the number of rows