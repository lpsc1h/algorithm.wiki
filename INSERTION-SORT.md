problem to solve:

**input:** a sequence of n numbers <a1,a2,...,an>

**output:** a permutation (reordering) <a1', a2',...an'> of the input sequence such that a1'<=a2'<=...<=an'

###  1. this is efficient for sorting a small number of elements---> analogy to sort a hand of play-cards.

The algorithm sorts the input numbers **in place**: it rearranges the numbers **within** the array A, with at most a constant number of them stored outside the array at any time. The input array A contains the sorted output sequence when the INSERTION-SORT procedure is finished.

     INSERTION-SORT
     1. for i=1 to A.length-1   // the first element is already in sorted-order
     2.   key <= A[i]           // store A[i], so memory of A[i] can be occupied
     3.   j=i-1
     3.   while (j>=0 && A[j]>=key)
     4.     A[j+1]=A[j]
     5.     j--
     6.   A[j+1]=key
     // line 2-6: insert A[i] into the sorted sequence A[0,1,...,j]