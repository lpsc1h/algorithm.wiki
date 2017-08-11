## Mergeable Heaps
A mergeable heap is any data structure that supports the following five operations, in which each element has a **key**:
- MAKE-HEAP(): create and return a new heap containing no elements
- INSERT(H,x): insert element *x*, whose *key* has already been filled in, into heap H
- MINIMUM(H): return a pointer to the element in the heap H whose key is minimum
- EXTRACT-MIN(H): delete the element from heap H whose key is minimum, return a pointer to that element
- UNION(H1,H2): create and return a new heap that contains all the elements of heaps H1 and H2. H1 and H2 are destroyed by this operation

Fibonacci heaps have mergeable-heap operations, and besides this, it also support the following two operation:
- DECREASE-KEY(H,x,k): assign to element *x* within heap H the new key value *k*, which we assume to be no greater than its current key value
- DELETE(H,x): delete element *x* from heap *H*

Both binary heaps and Fibonacci heaps are inefficient in how they support the operation SEARCH; it can take awhile to find an element with a given key. For this reason, operations such as DECREASE-KEY and DELETE that refer to a given element require a pointer to that element as part of their input.

## Structure of Fibonacci heaps
- rooted trees
- min-heap ordered: key of a node is greater than or equal to the key of its parent
- each node *x* contains a pointer *x.p* to its parent; a pointer *x.child* to ANY ONE of its children
- the children of *x* are doubly linked circular linked list--> called **child list** of *x*. doubly linked list allows insertion and removal a node in O(1) time; easy to concatenate two such lists into one circular, doubly linked list in O(1) time
- each child *y* in the child list has a pointer *y.left* and *y.right* that point to y's left and right siblings; if y is the only child, then y.left=y.right=y. siblings may appear in a child list in any order
- each node has property: *x.degree*, which stores the number of children in the child list of node *x*
- each node has property: *x.mark*, which indicates whether node *x* has lost a child since the last time *x* was made the child of another node
- we rely on another attribute for Fib heap *H: H.n*, the number of nodes currently in *H*

we access a given Fib heap *H* by a pointer *H.min* to the root of a tree containing the min key (min node of Fib heap); if more than one root has a key with min value, then any such root may serve as the min node; when it's empty, H.min is NIL.

the root of all the trees in a Fib heap are linked together using their *left* and *right* pointers into a circular, doubly linked list called **root list** of Fib heap. the pointer *H.min* thus points to the node in the root list whose key is min, trees may appear in any order within a root list.

### Potential function
*t(H)*: the number of trees in the root list of H
*m(H)*: the number of marked nodes in H

the potential ø(H) is defined as:

            ø(H)=t(H)+2m(H)

### Max degree
the max degree *D(n)* is: O(lgn)

## Mergeable-heap operations

### Creating a new Fibonacci heap
to make an empty Fibonacci heap, the MAKE-FIB-HEAP procedure allocates and returns the Fib heap object H, where H.n=0 and H.min=NIL, there are no trees in H. since t(H)=0 and m(H)=0, so the potential is also 0; the amortized cost of MAKE-FIB-HEAP is thus equal to its O(1) actual cost.

### Insert a node
we insert a node by adding it to the root list, which takes constant time. assuming the node to be inserted, x, has already been allocated and the x.key has already been filled in:

      FIB-HEAP-INSERT(H,x)
      1    x.degree=0        // step 1-4: initialize (some of) x structural parameters
      2    x.p=NIL
      3    x.child=NIL
      4    x.mark=false
      5    if H.min==NIL     // the heap is empty
      6       create a root list for H containing just x
      7       H.min=x
      8    else insert x into H's root list    //insert the node into root list
      9       if x.key<H.min.key
      10          H.min = x
      11   H.n=H.n+1

### Finding the min node
the min node in a Fib heap H is given by the pointer H.min, so we can find the min node in O(1) time. because the potential of H does not change, the amortized cost of this operation is equal to its O(1) actual cost.

### Uniting two Fib heaps
H1 and H2 will be destroyed after being united. 

the uniting simply concatenates the root lists of H1 and h2 and then determines the new min node; afterwards, the objects representing H1 and H2 will never be used again.

      FIB-HEAP-UNION(H1,H2)      // how H1 is concatenated into H???? --> H.min=H1.min?
      1   H=MAKE-FIB-HEAP()
      2   H.min=H1.min
      3   concatenate the root list of H2 with the root list of H  //doubly linked list operations here
      4   if (H1.min=NIL)|(H2.min!=NIL & H1.min.key>H2.min.key)
      5       H.min=H2.min
      6   H.n=H1.n+H2.n
      7   return H

the potential difference between H and H1+H2 is 0, so the amortized cost of FIB-HEAP-UNION is equal to its O(1) actual cost.

## Extracting the min node
this is a more complicated operation. the code here assumes for convenience that when a node is removed from a linked list, pointers remaining in the list are updated, but pointers in the extracted node are left unchanged. it also calls the auxiliary procedure CONSOLIDATE:

      FIB-HEAP-EXTRACT-MIN(H)
      1    z=H.min
      2    if z!=NIL
      3       for each child x of z
      4            add x to the root list of H
      5            x.p=NIL
      6       remove z from the root list of H
      7       if z==z.right
      8          H.min=NIL
      9       else H.min=z.right
      10         CONSOLIDATE(H)
      11      H.n=H.n-1
      12    return z

FIB-HEAP-EXTRACT-MIN first makes a root out of each of the min node's children and removing the min node from the root list; it then consolidates the root list by linking roots of equal degree until at most one root remains of each degree.

Consolidating the root list consists of repeatedly executing the following steps until every root in the root list has a distinct degree value:
- find two roots x and y in the root list with the same degree, without loss of generality, let x.key<=y.key
- Link y to x: remove y from the root list, and make y a child of x by calling the FIB-HEAP-LINK procedure (because Fib heap is essentially a min-heap ordered), which increments the attributes x.degree and clears the mark on y.

the procedure CONSOLIDATE uses an aux array A[0...D(H.n)] to keep track of roots according to their degrees. the up bound of the degree D[] is O(lgn). if A[i]=y, then y is currently a root with y.degree=i.

          CONSOLIDATE(H)
          1  let A[0..D(H.n)] be a new array    // A[i] keeps track of root based on their degrees
          2  for i=0 to D(H.n)
          3       A[i]=NIL       //A[] is a node
          4  for each node w in the root list of H
          5      x=w
          6      d=x.degree      //note: this will be used to make comparison with i in array A
          7      while A[d]!=NIL // this means there is another node with the same degree as x (already found before x)
          8         y=A[d]
          9         if x.key > y.key
          10            exchange x with y
          11        FIB-HEAP-LINK(H,y,x)
          12        A[d]=NIL    // note: now y is child of x, and x's degree is increased by 1, so A[d] is no longer valid
          13        d=d+1       // check the next node next to w
          14      A[d]=x        // y is now child of x, so x's degree is increased by 1
          15  H.min=NIL
          16  for i=0 to D(H.n)
          17    if A[i]!=NIL
          18       if H.min=NIL
          19           create a root list for H containing just A[i]
          20           H.min=A[i]
          21       else insert A[i] into H's root list
          22           if A[i].key < H.min.key
          23               H.min=A[i]

          FIB-HEAP-LINK(H,y,x)
          1   remove y from the root list of H  // since y.key > x.key
          2   make y a child of x, incrementing x.degree
          3   y.mark=FALSE

the potential shows the amortized cost is O(D(n)), which is in O(lgn).

## Decreasing a key and deleting a node
decreasing the key: O(1)

delete the node: O(D(n))--> O(lgn)

### Decreasing a key
we assume removing a node from a linked list does not change any of the structural attributes in the removed node.

          FIB-HEAP-DECREASE-KEY(H,x,k) //note: the node index is given 
          1   if k>x.key
          2      error: new key is greater than current key
          3   x.key=k
          4   y=x.p
          5   if y!=NIL and x.key<y.key  //x has a parent
          6       CUT(H,x,y)
          7       CASCADING-CUT(H,y)
          8   if x.key<H.min.key
          9   H.min=x

          line 5-9: if x is root or if x.key>=y.key, where y is x's parent, then no structural changes needed occur, since min-heap order has not been violated. if the above attribute has been violated, many changes may occur: CUT procedure 'cuts' the link between x and its parent y, making x a root.

          CUT(H,x,y)
          1  remove x from the child list of y, decrementing y.degree
          2  add x to the root list of H
          3  x.p=NIL
          4  x.mark=FALSE

          CASCADING-CUT(H,y)
          1   z=y.p
          2   if z!=NIL
          3      if y.mark==FALSE
          4          y.mark=TRUE
          5      else CUT(H,y,z)
          6           CASCADING-CUT(H,z)

we use the *mark* attribute to obtain the desired time bounds. they record a little piece of history of each node. suppose the following events have happened to node x:
- at some time, x was a root
- then x was linked to (made the child of) another node
- then two children of x were removed by cuts

As soon as the second child has been lost, we cut x from its parent, making it a new root. the attribute x.mark is TRUE if steps 1 and 2 have occurred and one child of x has been cut. the CUT procedure clears x.mark in line 4, since it performs step 1.

because x might be the second child cut from its parent y since the time that y was linked to another node. therefore, line 7 of FIB-HEAP-DECREASE-KEY attempt to perform a cascading-cut operation on y. If y is a
root, then the test in line 2 of CASCADING-CUT causes the procedure to just return. If y is unmarked, the procedure marks it in line 4, since its first child has just been cut, and returns. If y is marked, however, it has just lost its second child; y is cut in line 5, and CASCADING-CUT calls itself recursively in line 6 on y’s parent z. The CASCADING-CUT procedure recurses its way up the tree until it finds either a root or an unmarked node.

Once all the cascading cuts have occurred, lines 8–9 of FIB-HEAP-DECREASEKEY finish up by updating H.min if necessary. The only node whose key changed was the node x whose key decreased. Thus, the new minimum node is either the original minimum node or node x.

### Deleting a node
taking O(D(n)) time.

        FIB-HEAP-DELETE(H,x)
        1   FIB-HEAP-DECREASE-KEY(H,x,-INF)
        2   FIB-HEAP-EXTRACT-MIN(H)







