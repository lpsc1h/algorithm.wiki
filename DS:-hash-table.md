# Background

  dictionary operations: insert(); delete(); search(). Hash table is very useful for dictionary operations.

  A hash table generalizes the simpler notion of an ordinary array. **directly addressing** into an ordinary array makes effective use of our ability to examine an arbitrary position in an array in O(1) time.
  
  when the number of keys actually stored is small relative to the total number of possible keys, hash tables become an effective alternative to directly addressing an array, since a hash table typically uses an array of size proportional to the number of keys actually stored. instead of using the key as an array index directly, the array index is **computed** from the key (through a hash function).

# Direct-Address Tables

direct addressing is a simple technique that works well when the universe U of keys is reasonably small, and we shall assume that no two elements have the same key.

to present the dynamic set, we use an array, or direct-address table, denoted by T[0..m-1], in which each position, or **slot**, corresponds to a key in the universe U (check fig 11.1), slot k points to an element in the set with key k. if the set contains no element with key k, then T[k]=NIL.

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

collision: two and more elements with different keys are hashed into the same slot. we should try to choose a suitable hash function to avoid this. one idea is to make *h* appear to be "random"; since|U|>m, there must be collision happening, thus, a "random" hash function can minimize the collisions, (and make the numbers into each bucket more even), but we still need a method for resolving the collision when it occurs.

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

**theorem 1**

in a hash table in which collisions are resolved by chaining, an unsuccessful search takes average-case time ø(1+a), under the assumption of simple uniform hashing.

**theorem 2**

in a hash table in which collisions are revolved by chaining, a successful search takes average-case time ø(1+a), under the assumption of simple uniform hashing.

if the number of hash-table slots is at least proportional to the number of elements in the table, we have n=O(m) and consequently, a=n/m=O(m)/m=O(1). thus, searching takes constant time on average, since insertion takes O(1) worst-case time and deletion takes O(1) worst-case time when the lists are doubly linked, we can support all dictionary operations in O(1) time on average.
 
# Hash Functions

three schemes: division, multiplication, and universal hashing (using randomization)

A good hash function should: make each key equally likely to hash to any of the m slots, independently of where any other key has hashed to.

example: if we know that the keys are random real numbers k independently and uniformly distributed in the range 0<=k<=1, then the hash function can be: h(k)=[km]

**division**: this is a heuristic technique, and computing the hash value as the remainder when the key is divided by a special **prime number**, assuming we choose a prime number that is unrelated to any patterns in the distribution of keys.

if we note that some applications of hash functions might require stronger properties than are provided by simple uniform hashing, then **universal hashing** provides the desired properties.

## interpreting keys as natural numbers

most of the hash functions assume that the universe of keys is the set N={0,1,2...} of natural numbers. thus, if the keys are not natural numbers, we find a way to interpret them as natural numbers. (for example: the character string can be interpreted as decimal integers in the ASCII character set.)

### the division method

        hash function: 

        h(k) = k mod m

since a hash function requires only a single division, hashing by division is quite fast.

when using division method, usually a certain values of m are avoided:

 1. m should NOT be a power of 2, since if m=2^p, then h(k) is just the p lowest-order bits of k, choosing m=2^p-1 when k is a character string interpreted in radix 2^p is a good choice.

 2. A prime number NOT too close to an exact power of 2 is often a good choice for m. for example: for n=2000 characters, and each character has 8 bits; if we do not mind examining an average of 3 elements (i.e. a=n/m=3) in an unsuccessful search, and so we allocate a hash table of size m= 701 (2000/3=667, choose the closest prime number, and not close to power of 2), h(k) = k mod 701.

### the multiplication method

two steps are required:

1). we multiply the key k by a constant A in the range 0<A<1, and extract the fractional part of k*A.
 
2). then we multiply this value by m and take the floor of the result.

      hash function: 
      
      h(k) = [ m * (k*A mod 1)]

      where "k*A mod 1" means the fractional part of k*A, that is k*A-[k*A].

the advantage of the multiplication method is that the value of m is not critical. we typically choose it to be a power of 2 (m=2^p for some integer p), since we can then easily implement the function on most computers as follows: suppose that the word size of the machine is w bits and that k fits into a single word (i.e. length of k is w bits), we restrict A to be a fraction of the forms s/2^w, where s is an integer in the range of 0<s<2^w. 

       if we follow the above: k*A = (k*s)/2^w ---> calculate k*s, and the 

       fractional part is the lower w-bit (remember division is a right-shift operation)

we first multiply k by the w-bit integer s= A*2^w, this will result in a 2w-bit value: **r1*2^w + r0**; where r1 is the high-order word of the product and r0 is the low-order word of the product. remember we should use the fractional part of k*A, here in this form, the fractional parts are in r0. the desired p-bit hash value consists of the p MSB of r0.

the above method works better with some values than others, the optimal choice depends on the characteristics of the data being hashed. a reasonably working well value is:
     
       A ~ (5^0.5-1)/2 = 0.61803399

### Universal Hashing

An effective way to avoid collision is to choose the hash function randomly in a way that is independent of the keys that are actually going to be stored --> universal hashing.

in the universal hashing, at the beginning of the execution we select the hash function at random from a carefully designed class of functions. because we randomly select the hash function, the algorithm can behave differently on each execution, even for the same input, guaranteeing good average performance for any input.

Let H be a finite collection of hash functions that maps a given universe U of keys into the range {0,1,..,m-1}, such a collection is said to be universal if for each pair of distinct keys k,l belonging to U, the number of hash functions h belonging to H for which h(k)=h(l) is at most |H|/m. in other words, with a hash function randomly chosen from H, the chance of a collision between distinct keys k and l is no more than the chance 1/m of a collision if h(k) and h(l) were randomly and independently chosen from the set {0,1..,m-1}.

if n_k denote the length of list T[k]; suppose that a hash function h is chosen randomly from a universal collection of hash functions and has been used to hash n keys into a table T of size m, using chaining to resolve collisions. if key k is not in the table, then the expected length E[n_h(k)] of the list that key k hashes to is at most the load factor a=n/m. if key k is in the table, then the expected length E[n_h(k)] of the list containing key k is at most 1+a.

**using universal hashing and collision resolution by chaining in an initially empty table with m slots, it takes expected time ø(n) to handle any sequence of n INSERT, SEARCH, and DELETE operations containing O(m) INSERT operations.**

#### designing a universal class of hash functions

based on number theory!

choosing a prime number P large enough so that every possible key k is in the range 0 to P-1, inclusive. Let Z1 denote the set {0,1,..,p-1}, and let Z2 denote the set {1,2,..,p-1}, since we assume that the size of the universe of keys is greater than the number of slots in the hash table, we have p > m.

define the hash function h_ab with any a from Z2, any b from Z1 using a linear transformation followed by reductions modulo p and then modulo m:
 
       h_ab(k)= ((ak+b) mod p) mod m

then the family of all such hash functions is:

       H_pm = { h_ab : a from Z2, and b from Z1}

each hash function h_ab maps to Z1 to Zm. since we have p-1 choices for a and p choices for b, the collection H_pm contains p(p-1) hash functions, and H_pm is universal.

# Open Addressing

in open addressing, all elements occupy the hash table itself, that is, each table entry contains either an element of the dynamic set of NIL. when searching for an element, we systematically examine table slots until either we find the desired element or we have ascertained that the element is not in the table. No lists and no elements are stored outside the table, unlike chaining. thus, in open addressing, the hash table can "fill up" so that no further insertion can be made, one consequence is that, the load factor a can never exceed 1.

basically open addressing is trying to avoid pointers altogether. the extra memory freed by not storing pointers provides the hash table with a larger number of slots for the same amount of memory, potentially yielding fewer collisions and faster retrieval.

**to perform insertion using open address, we successively examine, or probe, the hash table until we find an empty slot in which to put the key**. instead of being fixed in the order 0,1..m-1 which requires ø(n) search time, the sequence positions probed depends on the key being inserted. to determine which slots to probe, we extend the hash function to include the probe number (starting from 0) as a second input, thus the hash function becomes:

        h: U x {0,1,...,m-1} --> {0,1,...,m-1}

with open addressing, the requirement for probe sequence for every key k:

      < h(k,0), h(k,1), h(k,2),..., h(k,m-1)>

be a permutation of {0,1,...,m-1}, so that every hash-table position is eventually considered as a slot for a new key as the table fills up.


       HASH-INSERT(T,k)
       1   i=0
       2   repeat:
       3       j=h(k,i)
       4       if T[j] == NIL   //if the slot is empty, insert key k to there
       5          T[j]=k
       6          return j
       7       else i=i+1
       8   until i==m
       9   error: hash table overflow  //if all the m slots are occupied, then key k cannot be inserted

       HASH-SEARCH(T,k)
       1   i=0
       2   repeat:
       3      j=h(k,i)
       4      if T[j]==k
       5         return j
       6      i=i+1
       7   until T[j]==NIL or i==m
       8   return NIL

deleting from an open-address hash table is difficult. when we delete a key from slot i, we cannot simply mark that slot as empty by storing NIL in it. if we did, we might be unable to retrieve any key k during whose insertion we had probed slot i and found it occupied. to solve this, we can mark the slot, and store in it the special value DELETED instead of NIL, we would then modify the procedure HASH-INSERT to treat such a slot as if it were empty so that we can insert a new key there. No need to modify HASH-SEARCH since it will pass over DELETED values while searching.When we use the special value DELETED, however, search times no longer depend on the load factor a, and for this reason chaining is more commonly selected as a collision resolution technique when keys
must be deleted.

**uniform hashing**: the probe sequence of each key is equally likely to be any of the m! permutations of <0,1,..,m-1>. 

#### three common techniques to compute the probe sequences: linear probing, quadratic probing, double hashing

### Linear probing:

given an auxiliary hash function h':U--> {0,1,...,m-1}, the linear probing does the following:
 
      h(k,i)=(h'(k)+i) mod m  ,for i=0,1,...,m-1

because the initial probe determines the entire probe sequence, there are only m distinct probe sequences.

issue on linear probing: primary clustering. long runs of occupied slots build up, increasing the average search time. clusters arises because an empty slot preceded by i full slots gets filled next with probability (i+1)/m.

### quadratic probing

hash function:

        h(k,i)= (h'(k)+c1*i+C2*i^2) mod m

h' is the aux hash function, and c1 and c2 are positive aux constants; this works much better to avoid clustering than linear probing, but to make full use of the hash table, the values of c1 and c2 and m are constrained. also if two keys have the same initial probe position, then their probe sequences are the same, since h(k1,0)=h(k2,0) implies h(k1,i)=h(k2,i). this leads to a problem called **secondary clustering**.

### double probing

the double probing make the permutations have many of the characteristics of randomly chosen permutations:

      h(k,i)= (h1(k)+i*h2(k)) mod m

h1 and h2 are aux hash functions. the value h2(k) must be relatively prime to the hash-table size m for the entire hash table to be searched. a convenient way to ensure this condition is to let m be a power of 2 and to design h2 so that it always produces an odd number. another way is to let m be prime and to design h2 so that it always returns a positive integer less than m. for example:

      h1(k)=k mod m
      h2(k)=1+(k mod m')

where m' is chosen slightly less than m, (say, m-1).

### Analysis of open-addressing hashing

1. given an open-address hash table with load factor a=n/m <1, the expected number of probes in an unsuccessful search is at most 1/(1-a), assuming uniform hashing.

2. inserting an element into an open address hash table with load fact a requires at most 1/(1-a) probes on average, assuming uniform hashing.

# Hashing in Java

### Class: HashMap

this is a data structure.

check here: https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html

HashMap is a collection class that is designed to store elements as key-value pairs. Maps provide a way of looking up one thing based on the value of another.

HashSet and HashMap will be printed in no particular order. If the order of insertion is important in your application, you should use LinkeHashSet and/or LinkedHashMap classes. If you want to print dtata in sorted order, you should use TreeSet and or TreeMap classes

### Class: HashSet

this is a data structure.

check here: https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html

HashSet is a regular set - all objects in a set are distinct. HashSet stores and retrieves elements by their content, which is internally converted into an integer by applying a hash function. Elements from a HashSet are retrieved using an Iterator. The order in which elements are returned depends on their hash codes.

      The following are some of the HashSet methods:
      set.add(key) -- adds the key to the set.
      set.contains(key) -- returns true if the set has that key.
      set.iterator() -- returns an iterator over the elements

HashSet and HashMap will be printed in no particular order. If the order of insertion is important in your application, you should use LinkeHashSet and/or LinkedHashMap classes. If you want to print data in sorted order, you should use TreeSet and or TreeMap classes

### Class: Hashtable<K,V>

check here: https://docs.oracle.com/javase/8/docs/api/java/util/Hashtable.html

### method: hashCode()

the hasCode() method is in Java, and call the hash function and return the hash code of the input.

check here: https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode--






























