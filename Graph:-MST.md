## MST: minimum spanning tree
MST: a acyclic subset T belonging to E that connects all the vertices in the graph G and whose total weight is minimized.

Spanning tree: since T is acyclic and connects all of the vertices, it must form a *TREE*, this tree is called spanning tree since it spans the graph G.

## Growing a MST
two MST algorithms used:
- Kruskal's algorithm
- Prim's algorithm

if we use ordinary binary heaps to implement the above two algorithm, the complexity is O(ElgV). by using Fibonacci heaps, Prim's algorithm runs in time O(E+VlgV), which improves when V is much smaller than E.

A greedy strategy is used, which grows the minimum spanning tree one edge at a time. the generic method manages a set of edges A, maintaining the following loop invariant:

prior to each iteration, A is a subset of some minimum spanning tree.

at each step, we determine an edge (u,v) that we can add to A without violating this invariant.


        Generic-MST(G,w)
        A=0    //initialize the MST to 0
        while A does not form a spanning tree  //how to determine this? --> acyclic A does not have all the vertices in G
            find an edge (u,v) that is safe for A
            A= AU(u,v)
        return A

### safe edge ###
some important concepts here:

1. **cut**: a cut (S,V-S) of G is a partition of V into sets {S} and {V-S}
2. **cross**: an edge (u,v) is said crossing a cut (S,V-S) when one of the vertex is in {S} while the other is in {V-S}
3. **a cut respect set A**: if there is NO edge in A crosses cut (S,V-S), then we say that this cut respects a set A
4. **light edge cross a cut**: an edge is a light edge crossing a cut when its weight is the minimum of any cut edge crossing the cut. there can be more than one light edge crossing such a cut.

#### Theorem####
Let A be a subset of E that is included in some minimum spanning tree for G, let (S,V-S) be any cut of G that **respects A**, and let (u,v) be a **light edge** crossing (S,V-S), then edge (u,v) is safe for A.

## Kruskal and Prim's algorithm##
the above two algorithm each use a specific rule to determine a safe edge of Generic-MST.

###Kruskal's Algorithm###
in this algorithm, the set A is a forest whose vertices are those of the given path. the safe edge added to A is always a least-weight edge in the graph that connects two **distinct** components. eventually, once all the vertices are searched, A becomes a tree.

       MST-Kruskal(G,w)
       1    A=0    //initialize the MST to 0
       2    for each vertex v belongs to G.V
            MAKE-SET(v)      //create |V| trees, one contains each vertex
       3    sort the edges of G.E into nondecreasing order by weight w
       4    for each edge (u,v) belonging to G.E, taken in nondecreasing order by weight
                if FIND-SET(u)!=FIND-SET(v)
                    A=AU(u,v)
                    UNION(u,v)
       5 return A
                 


###Prim's Algorithm###
in this algorithm, the set A forms a single tree. the safe edge added to A is always a least-weight edge connecting the tree to a vertex not in the tree.











