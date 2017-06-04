# Binary Search Tree (BST) 

## property
each node has three attributes: parent, left, right; if left/right is missing, then its value is NIL; when a parent is missing (NIL), then the tree is empty.

Let *x* be a node in a binary search tree, if *y* is a node in the left subtree of *x*, then *y.key* <= *x.key*, if *y* is a node in the right subtree of *x*, then *y.key* >= *x.key*.

## operations
- inorder-tree-walk
- search
- min, max
- predecessor, successor
- insert
- delete

## INORDER_TREE_WALK
  this will print the key of the root of a subtree between printing the values in its left subtree and printing those in the right subtree.

      INORDER-TREE-WALK(x)
      1  if x != NIL
      2     INORDER-TREE-WALK(x.left)
      3     print x.key
      4     INORDER-TREE-WALK(x.right)  
      // complexity: ø(n)

# Querying a binary search tree

## searching
  given a pointer to the root of the tree and a key k, TREE-SEARCH returns a pointer to a node with a key k if one exists; otherwise, it returns NIL.
  
     TREE-SEARCH(x,k)
     1  if x== NIL or k==x.key
     2      return x
     3  if k<x.key
     4        return TREE-SEARCH(x.left,k)    
     4  else  return TREE-SEARCH(x.right,k) 
     // complexity O(h), where h is the height of the tree
     // to avoid using recursively searching, a "while" loop can be used.
     TREE-SEARCH(x,k)
     1  while x != NIL and k != x.key
     2     if k < x.key
     3          x=x.left
     4     else x=x.right
     5  return x

## Min and Max
this is to find the min and max key values in the tree. due to the property a BST has, the node with min key value is always the most-left one; and the node with max key value is always the most-right one.

     TREE-MIN(x)
     1   while x.left != NIL
     2      x=x.left
     3   return x

     TREE-MAX(x)
     1   while x.right != NIL
     2      x=x.right
     3   return x

## successor and predecessor
successor: given a node x, then x's successor is the node with the smallest key greater than x.key
predecessor: given a node x, then x's predecessor is the node with the largest key smaller than x.key

      TREE-SUCCESSOR(x)
      1   if x.right != NIL             // case 1: x has right child
      2     return TREE-MIN(x.right)    
      3   y = x.p                       
                                       // case 2: x does not have a right child
                                              if x is the left child of its parent: return its parent
                                              if x is the right child of its parent: return its grandparent
      4   while y!=NIL and x==y.right
      5       x=y
      6       y=y.p
      7   return y

     // We can implement the dynamic-set operations SEARCH, MINIMUM, MAXIMUM, SUCCESSOR, and PREDECESSOR 
     // so that each one runs in O(h) time on a binary search tree of height h.

# Insertion and deletion

## insertion
an element insertion is starting from the tree root. the procedure takes a node z for which z.key=v; z.left=NIL; and z.right=NIL, and search down all the way to the leaf node. it modifies T and some of the attributes of z in such a way that it inserts z into an appropriate leaf position in the tree.

     TREE-INSERT(T,z)
     1  y=NIL       // y is a sentinel to hold the last node whose key is larger than z.key; i.e. z will be y's child
     2  x = T.root  // the insertion starts from the root
     3  while x!=NIL
     4     y=x
     5     if z.key < x.key
     6          x=x.left
     7     else x =x.right
     8  z.p=y
     9  if y==NIL   // y is NIL, never be modified, i.e. "while" loop not executed
     10   T.root=z   // tree T is empty
     11 else if z.key < y.key
     12   y.left =z
     13 else y.right = z

## deletion
the deletion is to delete one node from the tree, after the deletion, that position should be replaced by one node from the rest of the nodes in the tree. by studying the tree patterns, the following five cases covers all the cases:
1. if a node x has no child ----> delete the node directly
2. if a node x has only left child ----> delete the node and move the left child into x location
3. if a node x has only right child ----> delete the node and move the right child into x location
4. if a node x has two children, delete the node and find the **successor** to replace it:
    
--- a) if the right child of x has no left child, i.e. the right child is the successor --> use the right child to replace x location.

--- b) if the right child of x has left child, use TREE-MIN() method to find the min key in the right subtree of x, which is the successor of x, and use the successor to replace x location.

to cover the case in 4, we first define a subroutine TRANSPLANT(), which replaces one subtree as a child of its parent with another subtree. when it replaces the subtree rooted at node *u* with the subtree rooted at node *v*, node *u*'s parent become *v*'s parent, and *u*'s parent ends up having *v* as its appropriate child.

        TRANSPLANT(T,u,v)
        1  if u.p==NIL          // if u is the root of the subtree, replace u with v
        2    T.root =v
        3  else if u==u.p.left  // if u is the left child of its parent, replace u with v
        4     u.p.left=v
        5  else u.p.right=v     // if u is the left child of its parent, replace u with v
        6  if v!=NIL            // make v's parent point to u's parent.
        7  v.p=u.p

note: TRANSPLANT() does NOT attempt to update v.left and v.right; doing so or not doing so, is the responsibility of TRANSPLANT() caller, see this in the TREE-DELETION() method.

      TREE-DELETE(T,z)
      1 if z.left == NIL
      2     TRANSPLANT(T,z,z.right)
      3 else if z.right == NIL
      4     TRANSPLANT(T,z,z.left)
      5 else y=TREE-MIN(z.right)
      6     if y.p !=z
      7       TRANSPLANT(T,y,y.right)  //move y.right subtree to y location
      8        y.right = z.right
      9        y.right.p = y              // z's right subtree now is y's right child
      10    TRANSPLANT(T,z,y)             // z now is placed by y; and y's parent is pointed to z's parent
      11    y.left = z.left               // z's left subtree now is y's left child
      12    y.left.p = y
      // complexity: O(h) where h is the tree height.



