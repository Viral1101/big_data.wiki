# Breadth First Search

A tree or graph can be processed as a Map(node->List(node[1]...node[n])).

The map is sent to a function along with the starting node. An internal recursive function is defined to gather levels of nodes together. Nodes that have yet to be visited are identified by accessing the items of the map keyed by the nodes variable. These items are filtered by excluding the nodes already extant in the visited object. Since those identified nodes could be duplicates, the distinct method needs to be called as well.
```scala
def visit(graph:Map[Int,List[Int]], start:Int): List[List[Int]] =
    {
      def visit_1(nodes: List[Int], visited: List[List[Int]]): List[List[Int]]={

        //Gets the connected nodes that have not yet been visited that are attached
        //to the nodes contained in the List[Int] "nodes"
        val notVisited = nodes.flatMap(graph(_)).filterNot(visited.flatten.contains).distinct

        if (notVisited.isEmpty)
          visited
        else
        //Recursively call the same function using the not yet visited nodes, and passing
        //in the not yet visited nodes inside a growing list to store the result.
          visit_1(notVisited, notVisited::visited)
      }

      visit_1(List(start), List(List(start))).reverse
    }
```
The list of nodes that have not yet been visited is added to the list of nodes that have been visited in the recursive call. This growing list is ultimately returned when there are no nodes that have not been visited. Since the list grew by adding items to the from of the list, it needs to be reversed to be in the correct order.

Output is displayed as levels of nodes.

Reference: codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala