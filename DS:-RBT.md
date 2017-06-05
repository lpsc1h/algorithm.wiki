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

      by studying the pattern, only when the inserted node is appended to node 
      in following case, we need to fix the tree:
                                   B
                                  /  \
                                 R    R

in the above pattern, B.p can be either Black or Red. 

1. if it's black, once a node (with R color) is inserted to either one of its Red child, we can simply swap the color between the node and its children:

                                     B
                                    /
                                   R
                                  /  \
                                 B    B
                                /
                               R (inserted node)

2. if it's red, after doing the above color swapping, we can get the following tree.
 
                                       B
                                      /  \
                                     R    ?
                                    / \
                                   R   B
                                  /  \
                                 B    B
                                /
                               R (inserted node)

then we will make the first rotation at the higher red node:

                                     B
                                    /  \
                                   R    ?
                                  /  \
                                 B    R
                                /    / \
                (inserted node)R    B   B

fix the color:

                                     B
                                    /  \
                                   R    ?
                                  /  \
                                 B    B
                                /    / \
                (inserted node)R    R   R

**please go to the tex book to review all the cases**


