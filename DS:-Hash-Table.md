# Background

  dictionary operations: insert(); delete(); search(). Hash table is very useful for dictionary operations.

  A hash table generalizes the simpler notion of an ordinary array. **directly addressing** into an ordinary array makes effective use of our ability to examine an arbitrary position in an array in O(1) time.
  
  when the number of keys actually stored is small relative to the total number of possible keys, has tables become an effective alternative to directly addressing an array, since a has table typically uses an array of size proportional to the number of keys actually stored. instead of using the key as an array index directly, the array index is **computed** from the key (through a hash function).

# Direct-Address Tables

direct addressing is a simple technique that works well when the universe U of keys is reasonably small, and we shall assume that no two elements have the same key.

to present the dynamic set, we use an array, or direct-address table, denoted by T[0..m-1], in which each position, or **slot**, corresponds to a key in the universe U (check fig 11.1(, slot k points to an element in the set with key k. if the set contains no element with key k, then T[k]=NIL.

       DIRECT-ADDRESS-SEARCH(T,k)
       1   return T[k]

       DIRECT-ADDRESS-INSERT(T,x)
       1   T[x.key] = x

       DIRECT-ADDRESS-DELETE(T,x)
       1   T[x.key] = NIL

#  Hash Tables

downside of direct-addressing: not suitable for large size of U.

when the set K of keys stored in a dictionary is much smaller than the universe U of all possible keys, a hash table requires much less storage than a direct-address table: for the average case, it will reduce the storage requirement to ø(K) while the searching for an element in the hash table still requires only O(1).

with direct-addressing, an element with key *k* is stored in slot *k*, with hashing, the element is stored in *h(k)*, i.e. a hash function *h* is used to compute the slot from the key *k*.

*h* maps universe U of keys into the slots of a **hash table** T[0..m-1]:

          h: U-->T[0..m-1]={0,1,...,m-1}
          m: much less than the size of U. and we say an element with key k hashes into slot h(k).

collision: two and more elements with different keys are hashed into the same slot. we should try to choose a suitable hash function to avoid this. one idea is to make h appear to be "random"; since|U|>m, there must be collision happening, thus, a "random" hash function can minimize the collisions, but we still need a method for resolving the collision when it occurs.

### Collision resolution by chaining

chaining: place all the elements that hash to the same slot into the same linked list. a slot J contains a pointer to the head of the list of all stored elements that hash to J; if there are no such elements, slot J contains NIL.

operations: insert(); search(); delete().

      // worst case running time: O(1)
      CHAINED-HASH-INSERT(T,x)
      1  insert x at the head of list T[h(x.key)]

      // worst case running time: length of the list
      CHAINED-HASH-SEARCH(T,k)
      1  search for an element with key k in the list T[h(k)]

      // worst case running time: O(1) if it's doubly linked
      // if a hash table supports deletion, then its linked lists should 
      // be doubly linked so we can delete an item quickly
      CHAINED-HASH-DELETE(T,x)
      1  delete x from list T[h(x.key)]

#### Analysis of Hashing with Chaining

load factor: a = n/m  (n elements hashed into m slots, n/m is the average number of elements stored in a chain).

worst case: all n elements are hashed into one slot, creating a list of length n ---> worst case ø(n).

average-case: depending on how the hash function *h* distributes the set of keys to be stored among the *m* slots. assume any given element is equally likely to hash into any of the m slots (**simple uniform hashing**), then the expected length of the linked list is **E[n_j]=a=n/m**, j=0,1..,m-1.

** theorem 1 **

in a hash table in which collisions are resolved by chaining, an unsuccessful search takes average-case time ø(1+a), under the assumption of simple uniform hashing.

** theorem 2 **

in a hash table in which collisions are revolved by chaining, a successful search takes average-case time ø(1+a), under the assumption of simple uniform hashing.

if the number of hash-table slots is at least proportional to the number of elements in the table, we have n=O(m) and consequently, a=n/m=O(m)/m=O(1). thus, searching takes constant time on average, since insertion takes O(1) worst-case time and deletion takes O(1) worst-case time when the lists are doubly linked, we can support all dictionary operations in O(1) time on average.
 

















