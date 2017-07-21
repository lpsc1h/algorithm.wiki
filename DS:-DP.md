### textbook data structure:

doubly linked list; a hash table; a binary search tree.

Augmented data structure is usually just storing additional information in the textbook data structure.

# Dynamic Order Statistic (OS)
1. Order Statistic (OS): the *i*th order statistic of a set of n elements, where *i* belongs to {1,2,..,n}, is simply the element in the set with the *i*th smallest key.
2. OS tree T: an OS tree is simply a red-black tree with additional information stored in each node: *x.size*. so it is an RBT with the following properties: *x.parent; x.left and x.right child; x.key; x.color; and **x.size***. the **x.size** here means the number of (internal) nodes in the subtree rooted at *x* (including *x* itself), that is, the size of the subtree **[ x.size is not necessary an indicator about the order of x in the tree, it only shows the numbers, including itself, in the subtree rooted in x]**. we also define the sentinel's size to be 0, i.e. T.nil.size==0. so we have:

         x.size = x.left.size + x.right.size +1

OS does not require *keys* in the tree. we remove the ambiguity on the nodes with equal keys for an OS tree by defining the rank of an element as the position at which it would be printed in an inorder walk of the tree.

## retrieving an element with a given rank
### OS-SELECT(x,i)
this operation retrieves an element with a given rank *i*, a pointer to the node containing the *i*th smallest key in the subtree rooted at x is returned.

          OS-Select(x,i)
          1  r=x.left.size+1                //this is the OS of x
          2  if i==r
          3     return r
          4  else if i<r                    // node with pointer value equals to i is within x left subtree
          5     return OS-Select(x.left,i)
          6  else return OS-Select(x.right,i-r) // node with pointer value equals to i is within x left subtree

## determining the rank of an element
### OS-RANK(T,x)
given a pointer to a node x in an OS tree T, the procedure returns the position of x in the linear order determined by an inorder tree walk.

         OS-Rank(T,x)
         1  r=x.left.size+1    //size of x left subtree PLUS itself
         2  y=x
         3  while y!= T.root
         4      if y==y.p.right
         5           r = r+(y.p.left.size+1)
         6       y=y.p
         7  return r
we can think of the node x rank as the number of the nodes preceding x in an inorder tree walk, plus 1 for x itself.

given the *size* attribute in each node, OS-Select() and OS-Rank() can quickly compute OS information.

**insertion**: We noted in RBT that insertion into a red-black tree consists of two
phases. The first phase goes down the tree from the root, inserting the new node
as a child of an existing node. The second phase goes up the tree, changing colors
and performing rotations to maintain the red-black properties.

To maintain the subtree sizes in the first phase, we simply increment x.size for
each node x on the simple path traversed from the root down toward the leaves. The
new node added gets a size of 1. Since there are O(lgn) nodes on the traversed
path, the additional cost of maintaining the size attributes is O(lgn).

In the second phase, the only structural changes to the underlying red-black tree
are caused by rotations, of which there are at most two. Moreover, a rotation is
a local operation: only two nodes have their size attributes invalidated. The link
around which the rotation is performed is incident on these two nodes. Referring
to the code for LEFT-ROTATE(T,x), we add the following lines:

      13   y.size=x.size    // y now is the "root", so its size will be the same as x.size, x was the root
      14   x.size=x.left.size + x.right.size +1 //calculation of x's size
      // the change to the RIGHT-ROTATION is symmetric

there are **at most two** rotations are performed during insertion into a RBT, so we spend only O(1) additional time updating *size* attributes in this augmented data structure. thus the total time for insertion into an *n*-node OS tree is O(lgn).

**deletion**: Deletion from a red-black tree also consists of two phases: the first operates
on the underlying search tree, and the second causes **at most three** rotations and otherwise performs no structural changes. (See Section 13.4.) The first phase either removes one node y from the tree or moves upward it within the tree. To update the subtree sizes, we simply traverse a simple path from node y (starting from its original position within the tree) up to the root, decrementing the size  attribute of each node on the path. Since this path has length O(lgn) in an n-node red-black tree, the additional time spent maintaining size attributes in the first phase is O(lgn), the overall run time is O(lgn).

## how to augment a data structure
the general processes are:
1. choose an underlying data structure
2. determine additional information to maintain in the underlying data structure
3. verify that we can maintain the additional information for the basic modifying operations on the underlying data structure
4. develop new operations

### augmenting RBT
theorem: Let *f* be an attribute that augments a RBT *T* of n nodes, and suppose that the value of *f* for each node x depends on only the information in the nodes x, x.left, and x.right, possibly including x.left.f and x.right.f. (for example, f=size here), then, we can maintain the values of f in all nodes of T during insertion and deletion without asymptotically affecting the O(lgn) performance of these operations.

# Interval trees
intervals are convenient for representing events that each occupy a continuous period of time. we can represent an interval [t1,t2] as an object *i*, with attributes *i.low=t1* (the low endpoint) and *i.high=t2* (the high endpoint). we say i and i' overlap if: !(i.high<i'.low OR i.low>i'.high)--> if i.low<=i'.high AND i'.low<=i.high.

**interval tree**: an interval tree is a RBT that maintains a dynamic set of elements, with each element x containing an interval x.int. so a node in an interval tree has the following attributes:
- x.color
- x.left
- x.right
- x.parent
- x.int
- x.max

interval trees support the following operations:
1. interval-insert(T,x): add the element x, whose int attribute is assumed to contain an interval, to the interval tree *T*.
2. interval-delete(T,x): remove the element x from the interval tree *T*.
3. interval-search(T,i): returns a pointer to an element x in the interval tree T such that x.int overlaps interval i, or pointer to the sentinel T.nil if no such elements is in the set.

### steps to augment the RBT:
1. underlying data structure: choose RBT in which each node x contains an interval x.int, and the key of x is the low endpoint, x.int.low, of the interval. thus, an inorder tree walk of the data structure lists the intervals in sorted order by the low endpoint.
2. additional information: add a value *x.max*, which is the max value of any interval endpoint stored in the subtree rooted at x.
3. maintaining the information: we must verify insertion and deletion take O(lgn) time on an interval tree of *n* nodes, we can determine *x.max* given interval *x.int* and the *max* values of node x's children:

              x.max=max{x.int.high, x.left.max, x.right.max}

thus, the insertion and deletion run in O(lgn) time. actually we can update the *max* attributes after a rotation in O(1) time.
4. developing new operations: design a new operation INTERVAL-SEARCH(T,i), which finds a node in tree T whose interval overlaps interval *i*.

      INTERVAL-SEARCH(T,i)
      1  x=T.root
      2  while x!=T.nil and i does not overlap x.int
      3       if x.left!=T.nil and x.left.max>=i.low
      4             x=x.left
      5       else  x=x.right
      6  return x
Any execution of INTERVAL-SERACH() method either returns a node whose interval overlaps i, or it returns T.nil and the tree T contains no node whose interval overlaps i.

