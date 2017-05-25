## STACK and QUEUES

**STACK**: last-in, first-out (LIFO)

**QUEUES**: first-in, first-out (FIFO)

### Stacks

##### operations: delete (pop); insert (push); isEmpty; etc

 in Java, there are more methods implemented, and we can just call the methods to do the operations:
   
       https://docs.oracle.com/javase/7/docs/api/java/util/Stack.html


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

    in Java, there are more methods implemented, and we can just call the methods to do the operations:
   
       https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html





