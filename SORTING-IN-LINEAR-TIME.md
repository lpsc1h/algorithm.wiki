all the comparison sorting must take (nlgn) comparisons in the worst case to sort n elements.

## Lower bounds for sorting

### the decision-tree model

A decision tree is a full binary tree that represents the comparisons between elements that are performed by a particular sorting algorithm operating on an input of a given size. Control, data movement, and all other aspects of the algorithm are ignored.

the length of the longest simple path from the root of a decision tree to any of its reachable leaves represents the worst-case number of comparisons that the corresponding sorting algorithm performs. consequently, the worst-case number of comparisons for a given comparison sort algorithm equals the height of its decision tree. A lower bound on the heights of all decision trees in which each permutation appears as a reachable leaf is therefore a lower bound on the running time of any comparison sort algorithm.

#### theorem 1: any comparison sort algorithm requires Ω(nlgn) comparison in the worst case.

#### theorem 2: heapsort and merge sort are asymptotically optimal comparison sorts.

## Counting Sort


