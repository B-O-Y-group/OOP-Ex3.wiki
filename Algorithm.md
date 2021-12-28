* ## Shortest Path

This algorithm returns the shortest path from node source to node destination using **Dijkstra's Algorithm**

The algorithm shows the total weight of all the edges we passed, and also returns the transition from the first vertex to the last vertex

example : // > > > todo add image of graph and see how much it cost from node 1 to node 2, also show the movement 



Running time: 
V = vertex
E = edges
Because the graph is strongly connected (its means we have E => V-1) the running time is O(VlogE).
 

You can see the code we wrote here: [shortest_path](https://github.com/B-O-Y-group/OOP-Ex3/blob/master/src/GraphAlgo.py#L93)


* ## TSP




* ## Center Point

This algorithm uses Dijkstra (all_path) and searches for each node the maximum weight from it to any other vertex and then searches for the minimum of each weight from each of the maximum weights.

The algorithm return id of Node with the minimum from the maximum group of weight, and value (weight)

Running time: O(V*VlogE)

You can see the code we wrote here: [Center_point](https://github.com/B-O-Y-group/OOP-Ex3/blob/master/src/GraphAlgo.py#L184)



