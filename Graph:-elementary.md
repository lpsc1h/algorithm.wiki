## Graph algorithm application
Lots of problems formulated and solved in terms of graphs:
- Shortest path problems
- Network flow problems
- Matching problems
- 2-SAT problem
- Graph coloring problem
- Traveling Salesman Problem (TSP): still unsolved!
- and many more...

## Storing Graphs
A graph G(V,E) need to store both the set of nodes V and set of edges E; when we characterize a graph, we usually measure the input size in terms of number of vertices V and the number of edges E, total two parameters, not only one:
- V can be stored in an array; it's represented by G.V
- E must be stored in some other way --> use either adjacency matrix or adjacency list to store edges; it's represented by G.E
- if it is a weighted graph, the weights can be stored into a weight function *w*. 

A graph is called a *sparse* graph if the edges E is much less than the vertices |V|^2; (imagine in the matrix representation, a lot of the elements are zeros); this apply both to directed and undirected graphs. most of the graphs we see will be sparse graph, and will be represented by adjacency list.

want to support operations:
- retrieving all edges incident to a particular node
- testing if given two nodes are directly connected

## Representing the graphs: adjacency matrix or adjacency list
### Adjacency Matrix
- an easy way to store connectivity information: checking if two nodes are directly connected in O(1) time
- make an n x n matrix A: aij=1 if there is an edge from i to j; =0 otherwise
- will take O(n^2) memory: only used when n is less than a few thousands and when the graph is dense

### Adjacency List
- each node has a list of outgoing edges from it: easy to iterate over edges incident to a certain node; the lists will have variable length; space usage: ø(E+V), the adjacency list representation of a graph G=(V,E) consists of an array Adj of |V|, one for each vertex in V; for each *u* belonging to V, the adjacency list Adj[u] constain all the vertices *v* that has an edge to *u*.

the potential disadvantage of the adjacency list is it provides no quicker way to determine whether a given edge is present in the graph than to search for *v* in the adjacency list Adj[u].

- to implement the adjacency list:

        solution 1: using linked list: too much memory/time overhead; using dynamic allocated memory or pointers is bad.
        solution 2: using an array of vectors: easier to code, no bad memory issues; but very slow.
        solution 3: using arrays: assuming the total number of edges is know; very fast and memory efficient.

 #### representing attributes
- vertices: v.d  --> vertex has an attribute called *d*
- edges: (u.v).f --> edge has an attribute called *f*

## BFS
  the path from S-->V found by BFS is a shortest path! (greedy algorithm results in an optimal result)

  the key concept here is: build a Queue to store all the elements encountered; the Queue is a FIFO.

      BFS(Q,s)
      1. initialize all the elements {v} except s (which is the root here) in graph G:
        v.color=white
        v.d=INF
        v.pi=NIL
      2. initialize s:
        s.color=gray
        s.d=0
        s.pi=NIL
      3. place s into a Queue
        Q=0
        ENQUEUE(Q,s)
      4. starting BFS
        while Q!=0
           u=DEQUEUE(Q)
           for all v belongs to adj(u)  //note: we use LinkedList representation here
               v.color=GRAY
               v.d=u.d+1
               v.pi=u
               ENQUEUE(Q,v)        //the Queue here is an FIFO
            u.color=BLACK

## DFS
   one key here is: use STACK to store the vertex found along the searching, then we can do backward search by popping the elements form the STACK.
   
   another key here is, we will timestamp each node with two values; the first timestamp value time-stamps the first time this vertex is found; the second timestamp time-stamps when all its adjacency are found.
 
      DFS(G)
      1. initialize all the vertex:
         u.color=white
         u.pi=NIL
      2. initialize the timestamp:
         time=0
      3. for each vertex u belongs G.V
             if u.color == white
                DFS-visit(G,u)

      DFS-visit(G,u)
      1. start changing the timestamp:
         time=time+1
         u.d=time
         u.color=gray
      2. start DFS:
         for each v belongs to adj(u)
            if v.color==white
                  v.pi=u
                  DFS-visit(G,v)
      3. finishing the search on vertex u
         u.color=black
         time=time+1
         u.f=time

