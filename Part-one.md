# **Info**
The first part is the implementation of the graph and a set of algorithms.

First the given interfaces are:

* **directed_weighted_graph** - _The graph itself_.
* **dw_graph_algorithms** - _Set of algorithms_.
* **edge_data** - _Contains information about the edges on the graph_.
* **geo_location** - _The geographic location of each node_.
* **node_data** - _The vertices on the graph_

# **Classes**
### NodeData (implements node_data) -
This class represent a node on the graph.

Before we started to implement the graph we decided to work on the nodes.

Every node contains:
* **int key** - Id of the node
* **GeoLocation geoL** - Geographic location
* **double weight** - Weight
* **String info** - Each node store some info
* **int tag** - Help us in the algorithms


------

### **EdgeData** (implements edge_data) -
The EdgeData class represent an edge on a directed weighted graph.

Because the graph is directed, there is a diffrence between the edges in their weight and locations.

Every EdgeData contains:
* **int src** - The key of the source node 
* **int dest** - The key of the destination node 
* **int tag** - tag
* **double weight** - the weight of the edge
* **String info** - info of the node

There are some basic functions like:

`toJson()` - returns a string in Json format of the edge data.

`setDest(int d)` - set the destination of the current edge.

And more functions.

------
### **DWGraph_DS** (implements directed_weighted_graph) -
This class represent a directed weighted graph.

To be able to get all the vertices and edges on the graph we implemented the graph using HashMaps.

Every graph contains:
* **HashMap<Integer, node_data> nodesInGraph** - stores all the nodes that exist in the graph.
* **HashMap<Integer,HashMap<Integer,EdgeData>> edges** - stores all the edges on the graph.
* **HashMap<Integer, Collection<node_data>> neighbors** - stores the collection of neighbors of specific node.
* **HashMap<Integer, Collection<node_data>> pointers** - stores the collection of nodes that pointing at a specific node.
* **int edgeSiz** - count the number of edges.
* **int mcCounter** - count the number of operations of the graph.

The DWGraph_DS contains a lot of functions, include:

`setEdgeSize` - set the number of edges of the graph.  ~  (_Time Complexity_: O(1))

`getNode(int key)` - return the node with the given key (null if there is no node with that key on the graph).  ~  (_Time Complexity_: O(1))

`getPointers(int key)` - return the collection of nodes that point to the given node.  ~   (_Time Complexity_: O(1))

`getEdge(int src, int dest)` - returns the edge between src and dest nodes.  ~   (_Time Complexity_: O(1))

`addNode(node_data n)` - add node with the given key to the graph.  ~   (_Time Complexity_: O(1))

`getEdges()` - returns collection of edge data of the graph.  ~   (_Time Complexity_: O(1))

`connect(int src, int dest, double w)` - connect two vertices with the given weight.  ~   (_Time Complexity_: O(1))

`getV()` - returns a collection that contains all the nodes on the graph.  ~   (_Time Complexity_: O(1))

`getE(int node_id)` - returns a collection of all the edge_data of the neighbors of node_id.  ~   (_Time Complexity_: O(1))

`removeNode(int key)` - remove the node with the given key from the graph and all the edges contains this node.  ~   (_Time Complexity_: O(|E|) , when E is the number of all the edges that contains the removed node.)

`removeEdge(int src, int dest)` -  remove the edge between the two vertices. Time Complexity:  ~   (_Time Complexity_: O(1))

`hasEdge(int src, int dest)` - return true if and only if there is an edge between the src node and the dest node. Time Complexity:  ~  (_Time Complexity_: O(1))

`getNi(int src)` - returns the collection of nodes that are neighbors of the src node. Time Complexity:  ~  (_Time Complexity_: O(1))

`changeDirections()` - change the direction of all the edges on the graph. Time Complexity:  ~   (_Time Complexity_: O(|E|) , when E is the number of all the edges on the graph)

------
### **DWGraph_Algo** (implements dw_graph_algorithms) -
The EdgeDWGraph_Algo class represent a set of algorithms on a directed weighted graph.

Every EdgeData contains:
* **directed_weighted_graph g** - the initial graph.
* **int dijkstraCounter** -  counter for the dijkstra algorithm.
* **long counter1** - store the number of nodes that the bfs algorithm visited.
* **int time** - counter.
* **List<List<Integer>> components** - store a list of components of the graph.
* **int[] lowlink** - int array that contains the time of each node that the dfs algorithm met.
* **Stack<node_data> stack** - stack for the tarjan algorithm.

The main purpose of the class is to be able to preform actions on the initialized graph without any problem.

The functions are:

`init(directed_weighted_graph g)` - initialize graph g to be able to operate on.

`getGraph()` - returns the initialized graph.  ~  (_Time Complexity_: O(1))

`copy()` - preforms a deep copy of the graph.  ~  (_Time Complexity_: O(|V|+|E|)) when V = number of vertices on the graph and E = number of the edges.

`Dijkstra(directed_weighted_graph graph, node_data source)` - implementation of Dijkstra algorithm.  ~  (_Time Complexity_: O(N^2)) when N is the number of vertices on the graph.

    The purpose of using the dijkstra algorithm is to find the most efficient 
    path from a source node the another on the graph.
    

`shortestPathDist(int src, int dest)` - find the weight of the most efficient path from the source node to the destination node. (Using the dijkstra algorithm).  ~  (_Time Complexity_: O(N^2)) when N is the number of vertices on the graph.

`shortestPath(int src, int dest)` - find and return a list of nodes of the most efficient path from the source node to the destination node. (Using the dijkstra algorithm).  ~  (_Time Complexity_: O(N^2)) when N is the number of vertices on the graph.

`save(String file)` - Save the current graph as a text file (in Json format) on the given path.

`load(String file)` - load a graph from a text file with Json format.

`isConnected()` - Check if the graph is strongly connected, by using the bfs algorithm from node x twice.   ~  (_Time Complexity_: O(2(|V|+|E|)+|E|)=O(|V|+|E|))

`bfs(node_data src)` - Implementation of bfs algorithm.  ~  (_Time Complexity_: O(|V|+|E|)) when V = number of vertices on the graph and E = number of the edges.

    In this project we used bfs algorithm to check if the current graph is strongly connected.
`restoreNodes()` - restore the nodes info.

`dfs(node_data u)` - implementation of dfs algorithm.

      An in-depth search algorithm that allows us to go over the graph (and search it).
      Similar to the bfs algorithm we choose a random vertex from which we will start the search, 
      But unlike bfs this algorithm is an in-depth search,
      meaning not going through all the neighbors of the vertex first, But  choose a neighbor we 
      have not visited and recursively continue to search for a neighbor we have not visited Until
      the algorithm is stuck / blocked by a neighbor we have already visited.
      When such a thing collapses we return to a vertex that has a neighbor that we have not yet visited.
      In addition each vertex holds a field that tells when we visited it, and the realization is through a stack.

`tarjan()` - implementation of tarjan algorithm.  ~  (_Time Complexity_: O(|V|*|E|)) when V = number of vertices on the graph and E = number of the edges.

     An algorithm that allows you to find binding components. 
     The realization is done by a stack, and a call to the dfs algorithm. 


`getComp()` - returns a list of components. (use tarjan algo)

`fromJsonToGraph(String json)` - turns a string in Json format to an actual graph.

`oneCallShrtPathD(int src, int dest)` - This purpose of the existnce of this function is to reduce the number of times of calling the dijkstra algorithm.
For example when you want to search different routs from a vertex, so it is pointless to use shortestPathDist again and again because it use the dijkstra
algorithm, then this function is the same as **shortestPathDist** but without the dijkstra algorithm.   ~  (_Time Complexity_: O(1))

`shortCurrPath(int src, int dest)` - Similar to the shortestPath function returns the path itself (Node_data List) of the most efficient / cheapest path from a source vertex to a destination vertex, without reusing the dijkstra algorithm. 

pay attention! To use this function you must first use their algorithm dijkstra with the requested vertex and then you can use this function and search The efficient ways without using dijkstra again..   ~  (_Time Complexity_:O (n) where n is the number of vertices on the graph)
