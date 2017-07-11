## STACK and QUEUES

**STACK**: last-in, first-out (LIFO)

**QUEUES**: first-in, first-out (FIFO)

### Stacks

##### operations: there are in total 5 operations on stack in Java.

      delete (pop); 
      insert (push);
      isEmpty; 
      peek (check the top element of the stack without removing it from the stack);
      search (search and return a 1-based position where an object is on this stack).

 to define a data as a **stack** type (example):
 
      stack<Integer> st = new stack<Integer>();
   
 https://docs.oracle.com/javase/8/docs/api/java/util/Stack.html


      STACK-EMPTY(S)
      1  if S.top==0    //in Java, there is a method: empty()
      2    return true 
      3  else return false

      PUSH(S,x)         //in Java, there is a method: Push(S,x)
      1 S.top=S.top+1
      2 S[S.top]=x

      POP(S)            //in Java, there is a method: Pop(S); there is another one: Peek(S), 
                        //returns the top without remove it from the stack
      1 if STACK-EMPTY(S)
      2   error "underflow"
      3 else S.top=S.top-1
      4   return S[S.top+1]

### QUEUES

   Queue has **head** and **tail**. when an element is en-queued, it takes place at the end of the line. when the element is de-queued, it takes place at the head of the line.

   we "wrap around" the elements in the sense that location 1 immediately follows location n in a circular order. so when Q.head=Q.tail, the queue is empty; when Q.head=Q.tail+1, the queue is full.

 in Java, there are more methods implemented, and we can just call the methods to do the operations:

 https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html


      ENQUEUE(Q,x)
      1 Q[Q.tail]=x
      2 if Q.tail==Q.length
      3   Q.tail=1
      4 else Q.tail=Q.tail+1

      DEQUEUE(Q)
      1  x=Q[Q.head]
      2  if Q.head==Q.length
      3    Q.head=1
      4  else Q.head=Q.head+1
      5  return x

### LINKEDLIST

https://docs.oracle.com/javase/7/docs/api/java/util/LinkedList.html

doubly-linkedlist: consisted of attribute **key** and two pointer values: **next** and **prev**. for a doubly-linkedlist A, if A.prev=NIL --> A is the head of the list; if A.next=NIL --> A is the end of the list; if A.head=NIL --> A is empty. A **sorted** link is link sorted based on the **key** values. 

Circular list: in a circular list, the *prev* pointer of the head of the list points to the tail, and the *next* pointer of the tail of the list points to the head.

#### searching a linked list: the searching starts from the head of the list

     LIST-SEARCH(L,k)
     1   x = L.head
     2   while x != NIL and x.key != k
     3      x =x.next
     4   return x

#### inserting into a linked list: inserting an element into the front of the linked list

     LIST-INSERT(L,x)
     1   x.next = L.head
     2   if L.head != NIL  // the list is not empty
     3      L.head.prev = x
     4   L.head = x
     5   x.prev = NIL

#### deleting from a linked list: removing an element from a linked list L; this is essentially changing the pointers so the x.prev.next is pointing to x.next; and x.next.prev is pointing to x.prev.

     LIST-DELETE (L,x)
     1   if x.prev != NIL
     2      x.prev.next = x.next
     3   else L.head = x.next   // if L.head is deleted
     4   if x.next != NIL       // if not the last element
     5      x.next.prev = x.prev

#### sentinels: in the previous examples, L.head.prev.next (remember: L.head.prev=NIL) is meaningless and also L.tail.next.prev (remember: L.tail.next=NIL) is meaningless. here, in order to make the above meaningful, a NIL (or dummy) linkedlist element is defined to simply the boundary conditions. this sentinel turns a regular doubly linkedlist into a circular linkedlist. ** the attribute L.nil.next points to the head of the list, and L.nil.prev points to the tail; both the *next* attribute of the tail and the *prev* attribute of the head point to NIL.

     LIST-SEARCH'(L.k)
     1   x=L.NIL.next
     2   while x!=L.nil and x.key != k
     3       x = x.next
     4   return x

     LIST-INSERT'(L,x)   // --> the L.head attribute is removed and replaced by L.nil.next
     1   x.next = L.nil.next
     3   L.nil.next.prev = x
     4   L.nil.next = x
     5   x.prev = L.NIL

CAUTION: the gain from using sentinels within the loops is usually a matter of clarity of code rather than speed. the linked list code becomes simpler when we use sentinels, but we save only O(1) time in the LIST-INSERT' and LIST-DELETE' procedures. in other situations, however, the use of sentinels helps to tighten the code in a loop, thus reducing the coefficient of, say n or n^2 in the running time.

we should use sentinels judiciously. when there are many small lists, the extra storage used by their sentinels can represent the significant wasted memory. 

## Implementing pointers and objects

there two ways to implement the objects and pointers:

1. homogeneous way: three arrays used. the array *key* holds the values of the key currently in the dynamic set, and the pointers reside in the array *next* and *prev*. for a given array index x, the array entries *key*[x], *next*[x], and *prev*[x] represent an object in the linked list. under this interpretation, a pointer x is simply a common index into the *key*, *next*, and *prev* arrays.

A variable L holds the index of the head of the list.

2. heterogeneous: only one array used. (in many programming languages, an object occupies a contiguous set of locations in the computer memory). An object occupies a contiguous subarray A[j..k], each attribute of the object corresponds to an offset in the range from 0 to k-i; and a pointer to the object is the index j. to read the value of *i.prev*, given a pointer *i*, we add the value *i* of the pointer to the offset 2, thus reading A[i+2].

the first way is preferred since most of the data structures are homogeneous.

## Allocating and freeing objects

   using the multi-array representation for the dynamic set containing n<=m elements; and the remaining m-n objects are *free*, the free objects are available to represent elements inserted into the dynamic set in the future.

   we keep the free objects in a singly linked list, which we call the **free list**. the free list uses only the *next* array, which stores the *next* pointers within the list. the head of the free list is held in the global variable free.
   
   the free list acts like a stack: the next object allocated is the last one freed. we can use a list implementation of the stack operation PUSH and POP to implement the procedures for allocating and freeing objects, respectively. we assume that the global variable *free* used in the following procedures points to the first element of the free list.

     ALLOCATE-OBJECT()
     1   if free == NIL
     2     error "out of space"
     3   else x = free
     4        free = x.next
     5        return x


     FREE-OBJECT(x)
     1   x.next = free
     2   free = x

# Representing rooted trees

  Heap ---> what's the property of a heap tree?  Max_Heap and Min_Heap

  ### Binary Tree
  
  A binary tree have the following attributes: p, left, right to store pointers to the parent, left/right child of each node in the binary tree T. if x.p=NIL, then x is the root. if a node has no left/right child, then x.left/x.right = NIL. the root of the entire tree T is pointed to by the attribute T.root. if T.root=NIL, then the tree is empty.