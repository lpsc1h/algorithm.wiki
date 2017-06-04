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

# Rotation





