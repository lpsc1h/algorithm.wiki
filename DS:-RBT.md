binary search tree has the run time in O(h) based on the assumption that the height is small. if the height is too large (for example, a very bad designed tree), the operations in BST may run no faster than with a linked list.

RBT are of many search-trees schemes that are "balanced" in order to guarantee that basic dynamic-set operations take O(lgn) time in the worst case.

# properties of RBT

RBT is a BST with an extra property: color (red or black)

by constraining the node colors on any simple path from the root to a leaf, the RBT ensures that no such path is more than twice as long as other, so that the tree is approximately balanced!! (this is why RBT is created---> balanced tree!).

**attributes: key, left, right, p, color**. 

if the child or parent of a node does not exist, then the corresponding pointer attribute of the node contains the value NIL. we shall regard these NIL as being pointers to leaves (external nodes) of the BST and the normal, key-bearing nodes as being internal nodes of the tree.

A sentinel is used to represent the NIL to deal with the boundary conditions. for a RBT T, the sentinel T.nil is an object with the same attributes as an ordinary node in the tree. its *color* attribute is *BLACK*, and its other attributes can take on arbitrary values. so now a NIL child of a node x is treated as an ordinary node whose parent is x. here one sentinel T.nil is used to represent all the NILs: all the leaves and the root's parent. the values of the attributes *p, left, right, key* of the sentinel are immaterial, although we may set them during the course of a procedure for the convenience.

**black-height bh(x)**: the number of the black nodes on any simple path from, but not including, a node x down to the leaf ---> the black-height of a RBT is then the same as the BH(x), where x is the root.

properties:
1. every node is either red or black
2. the root is always **BLACK**
3. every leaf (NIL) is **BLACK**
4. if a node is red, then both its children has to be **BLACK** (this infers that at least half of the nodes on that simple path (excluding the node itself) to the leaf are BLACK)
5. for each node, all simple path from the node to descendent leaves contain the same number of **BLACK** nodes.

**A red-black tree with n internal nodes has height at most 2lg(n+1).** this can be verified by the above property 4.

the longest path from a node x in a red-black tree to a descendant leaf has length at most twice that of the shortest simple path from node x to a descendant leaf.

# Rotation
the search-tree operations TREE-INSERT and TREE-DELETE, when run on a RBT with n keys, take O(lgn) time. because they modify the tree, the result may violate the RBT properties. to restore these properties, we must change the colors of some of the nodes in the tree and also change the pointer structure.

**rotation** is a local operation in a search tree that preserves the BST property. when we do a left rotation on a node x, we assume that its right child y is not T.nil; x may be any node in the tree whose right child is not T.nil (i.e. x can be three cases: x is at the root; x is left child of x.p; x is right child of x.p; in all the above three cases, x.right is NOT nil), the left notation "pivots" around the link from x to y, it makes y the new root of the subtree, with x as y's left child and y's left child as x's right child.

        the steps for the left-rotation:
        step 1. define x.right to be y
        step 2. turn y's left child into x's right subtree
        step 3. link x's parent to y (i.e. y.p <= x.p)
        step 4. put x on to y's left child

        LEFT-ROTATION(T,x)
        1   y=x.right             // step 1

        2   x.right = y.left      // step 2
        3   if y.left != T.nil    // if y.left is not empty, make x as its new parent
        4       y.left.p=x

        5   y.p = x.p             // step 3
        6   if x.p==T.nil
        7      T.root = y
        8   else if x==x.p.left
        9           x.p.left=y
        10  else x.p.right=y

        11  y.left=x              // step 4
        12  x.p=y

# Insertion
the insertion is based on the BST TREE-INSERT() method: an element insertion is starting from the tree root. the procedure takes a node z for which z.key=v; z.left=NIL; and z.right=NIL, and search down all the way to the leaf node, the color of z is set to be **red**. to guarantee the RBT property, a method called RB-INSERT-FIXUP() is called to recolor the nodes and performs rotations.

we shall determine what violations of the RB properties are introduced in RB-INSERT() when node z is inserted and colored red (check the properties above, the only properties that might be violated are property 2 and 4; they requires the root to be black and the red node cannot have red child.

property 2 is violated if z is the root, i.e. the original tree is empty.
property 4 is violated if z's parent is red.

## fixup()
the basic solution is: we should try re-coloring first, and if the re-coloring does not work, then we will have to deal with two main cases depending on the color of the uncle node. If the uncle is red (i.e. the same as the inserted node color), we do recoloring. If uncle is black, we do rotations and/or recoloring. for the case "uncle is red", since node is changed to red, we should use the "while loop" to search upwards until there is no more violation.

               RBT-INSERT-FIXUP(T,z)
               1  while z.p.color==red
                  {                                // detect there is violation!

               2     if z.p==z.p.p.left{           // let's first check when z's parent is left child of its grandparent.

               3          y=z.p.p.right            // this is z's uncle
               4          if y.color==red          // CASE 1
                          {                        // when z and z's uncle have the same color: red
               5                z.p.p.color=red
               6                z.p.color =black
               7                y.color=black
               8                z=z.p.p
                          }                        // move z to z's grandparent, since there may be violation over there.
               9          else                     // CASE 2
                          {
               10               if z==z.p.right    // CASE 2 (1): when there is zig-zag
                                {
               11                     z=z.p
               12                     LEFT-ROTATION(T,z)  // after this procedure, the tree is straight! which turn into CASE 2 (2).
                                }
               13               z.p.color=black    // CASE 2 (2): when the tree is straight
               14               z.p.p.color=red
               13               RIGHT-ROTATION(T,z.p)
                           }
               14    else                           // now let's check when z's parent is right child of its grandparent.
                     {  ....                        // the procedure will be the same as above, but swap left/right
                     }
               15  }
               16  T.root.color=black               // if the original tree is empty; if the original tree has only one or two level.

## insert()

       RBT-INSERT(T,z)
       1  y=T.NIL       // y is a sentinel to hold the last node whose key is larger than z.key; i.e. z will be y's child
       2  x = T.root  // the insertion starts from the root
       3  while x!=T.NIL
       4     y=x
       5     if z.key < x.key
       6          x=x.left
       7     else x =x.right
       8  z.p=y
       9  if y==T.NIL   // y is NIL, never be modified, i.e. "while" loop not executed
       10   T.root=z   // tree T is empty
       11 else if z.key < y.key
       12   y.left =z
       13 else y.right = z
       14 z.left = T.NIL
       15 z.right = T.NIL
       16 z.color = red
       17 RBT-INSERT-FIXUP(T,z)

# Deletion



















