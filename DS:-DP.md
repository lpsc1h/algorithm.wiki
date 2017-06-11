# Dynamic Order Statistic (OS)
1. Order Statistic (OS): the *i*th order statistic of a set of n elements, where *i* belongs to {1,2,..,n}, is simply the element in the set with the *i*th smallest key.
2. OS tree T: an RBT with the following properties: parent; left and right child; key; color; and **size**. the **x.size** here means the number of (internal) nodes in the subtree rooted at *x* (including *x* itself), that is, the size of the subtree **[ x.size is not necessary an indicator about the order of x in the tree, it only shows the numbers, including itself, in the subtree rooted in x]**. we also define the sentinel's size to be 0, i.e. T.nil.size==0. so we have:

         x.size = x.left.size + x.right.size +1

OS does not require *keys* in the tree. we remove the ambiguity on the nodes with equal keys for an OS tree by defining the rank of an element as the position at which it would be printed in an inorder walk of the tree.

## retrieving an element with a given rank
### OS-SELECT(x,i)
this operation retrieves an element with a given rank *i*, a pointer to the node containing the *i*th smallest key in the subtree rooted at x is returned.

          OS-Select(x,i)
          1  r=x.left.size+1                //this is the OS of x
          2  if i==r
          3     return r
          4  else if i<r                    // node with pointer value equals to i is at x left subtree
          5     return OS-Select(x.left,i)
          6  else return OS-Select(x.right,i-r) // node with pointer value equals to i is at x left subtree

## determining the rank of an element
## OS-RANK(T,x)
given a pointer to a node x in an OS tree T, the procedure returns the position of x in the linear order determined by an inorder tree walk.

         OS-Rank(T,x)
         1  r=x.left.size+1    //size of x left subtree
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

**deletion**: Deletion from a red-black tree also consists of two phases: the first operates
on the underlying search tree, and the second causes at most three rotations and
otherwise performs no structural changes. (See Section 13.4.) The first phase
either removes one node y from the tree or moves upward it within the tree. To
update the subtree sizes, we simply traverse a simple path from node y (starting
from its original position within the tree) up to the root, decrementing the size 
attribute of each node on the path. Since this path has length O(lgn) in an n-node
red-black tree, the additional time spent maintaining size attributes in the first
phase is O(lgn), the overall run time is O(lgn).

         



