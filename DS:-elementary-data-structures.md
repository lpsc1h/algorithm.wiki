## STACK and QUEUES

**STACK**: last-in, first-out (LIFO)

**QUEUES**: first-in, first-out (FIFO)

### Stacks

##### operations: delete (pop); insert (push); isEmpty; etc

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








