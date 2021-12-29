* ## Shortest Path

This algorithm returns the shortest path from node source to node destination using **Dijkstra's Algorithm**

The algorithm shows the total weight of all the edges we passed, and also returns the transition from the first vertex to the last vertex

* How to implement the algorithm:
Creating a new list, into which we will enter all the vertices we will go through,
first, the src vertex will have a value of 0, so we know from which to start,
the other vertices will have an infinite value and in each iteration, we will check whether the edge value + the vertex value we have is smaller than the current vertex that we are on.
We will use a priority queue so we can pull the smallest value and put it on the list so we can ensure we get the shortest way.



# Algorithm in the graphical interface


* ### Choose src node
![](https://github.com/B-O-Y-group/OOP-Ex3/blob/Oron/wiki/%D7%91%D7%97%D7%99%D7%A8%D7%AA%20src_800x417.jpeg)

* ### Choose dest node
![](https://github.com/B-O-Y-group/OOP-Ex3/blob/Oron/wiki/%D7%91%D7%97%D7%99%D7%A8%D7%AA%20dest_800x418.jpeg)

* ### Final results 
![](https://github.com/B-O-Y-group/OOP-Ex3/blob/Oron/wiki/%D7%AA%D7%95%D7%A6%D7%90%D7%94%20%D7%A1%D7%95%D7%A4%D7%99%D7%AA%20%D7%A9%D7%9C%20shortest_800x417.jpeg)



Running time: 
V = vertex
E = edges
Because the graph is strongly connected (its means we have E => V-1) the running time is O(VlogE).
 

You can see the code we wrote here: [shortest_path](https://github.com/B-O-Y-group/OOP-Ex3/blob/master/src/GraphAlgo.py#L117)


* ## TSP

Given a specific list of vertices that must be passed, we must have the lowest weight.

* How to implement the algorithm:
We will go over each vertex in the list, we will use an auxiliary function to check the shortest path from the same vertex to any other vertex in the list, As we did in shortest_path. So that we get a path that does not include the same vertex.
We will then take the route with the lowest weight of all the routes we received

Running time: O(2^n*n^2)

# Algorithm in the graphical interface:

* ### Start choosing nodes for tsp
![](https://github.com/B-O-Y-group/OOP-Ex3/blob/Oron/wiki/b1888143-11fe-473f-8a9b-2ae164d6788f_784x409.jpeg)


* ### After choosing nodes one by one , click start 
![](https://github.com/B-O-Y-group/OOP-Ex3/blob/Oron/wiki/d38e26f9-5765-484a-a570-f5236b46ee10_784x408.jpeg)


* ### Final results after clicked start
![](https://github.com/B-O-Y-group/OOP-Ex3/blob/Oron/wiki/27e49846-fb74-4c4e-b859-ce931e59ed8e_784x409.jpeg)

You can see the code we wrote here: [TSP](https://github.com/B-O-Y-group/OOP-Ex3/blob/master/src/GraphAlgo.py#L255)

* ## Center Point

This algorithm uses Dijkstra (all_path) and searches for each node the maximum weight from it to any other vertex and then searches for the minimum of each weight from each of the maximum weights.

* How to implement the algorithm:
To find the center we will use all the paths as opposed to the shortest_path algorithm, which is defined for one specific path.
That is, we will examine the weight of paths between each vertex and vertex in the graph.
We will take the path with the largest weight we found from each vertex.
We will then select the path with the minimum weight from among all the routes with the maximum weight using the priority queue. 

The algorithm return id of Node with the minimum from the maximum group of weight, and value (weight)

Running time: O(V*VlogE)

You can see the code we wrote here: [Center_point](https://github.com/B-O-Y-group/OOP-Ex3/blob/master/src/GraphAlgo.py#L186)



