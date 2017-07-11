# 1. The Stack

A stack is a special region of your computer's memory that stores **temporary** variables created by **each function (including the main() function)**. The stack is a "LIFO" (last in, first out) data structure, that is managed and optimized by the CPU quite closely. **Every time a function declares a new variable, it is "pushed" onto the stack**. Then every time a function exits, all of the variables pushed onto the stack by that function, are freed (that is to say, they are deleted). Once a stack variable is freed, that region of memory becomes available for other stack variables.

The advantage of using the stack to store variables, is that memory is managed for you. You don't have to allocate memory by hand, or free it once you don't need it any more. What's more, because the CPU organizes stack memory so efficiently, reading from and writing to stack variables is very fast.

A key to understanding the stack is the notion that when a function exits, all of its variables are popped off of the stack (and hence lost forever). Thus stack variables are local in nature. This is related to a concept we saw earlier known as variable scope, or local vs global variables. A common bug in C/Java programming is attempting to access a variable that was created on the stack inside some function, from a place in your program outside of that function (i.e. after that function has exited).

Another feature of the stack to keep in mind, is that there is a limit (varies with OS) on the size of variables that can be store on the stack. **This is not the case for variables allocated on the heap**.

To summarize the stack:

    the stack grows and shrinks as functions push and pop local variables

    there is no need to manage the memory yourself, variables are allocated and freed automatically

    the stack has size limits

    stack variables only exist while the function that created them, is running

    Stack memory only contains local primitive variables and reference variables to objects in heap space.

# 2. The Heap

The heap is a region of your computer's memory that is not managed automatically for you, and is not as tightly managed by the CPU. It is a more free-floating region of memory (and is larger). To allocate memory on the heap, you must use malloc() or calloc(), which are built-in C functions. Once you have allocated memory on the heap, you are responsible for using free() to deallocate that memory once you don't need it any more. If you fail to do this, your program will have what is known as a memory leak. That is, memory on the heap will still be set aside (and won't be available to other processes). 

Unlike the stack, the heap does not have size restrictions on variable size (apart from the obvious physical limitations of your computer). Heap memory is slightly slower to be read from and written to, because one has to use **pointers** to access memory on the heap. We will talk about pointers shortly.

Unlike the stack, variables created on the heap are accessible by any function, anywhere in your program. **Heap variables are essentially global in scope**.

Java Heap space is used by java runtime to allocate memory to Objects and JRE classes. Whenever we create any object, it’s always created in the Heap space. Garbage Collection runs on the heap memory to free the memory used by objects that doesn’t have any reference. Any object created in the heap space has global access and can be referenced from anywhere of the application.


          +--------------------------+
          |                          |
          |      command line        |
          |        arguments         |
          |    (argc and argv[])     |
          |                          |
          +--------------------------+
          | Stack                    |
          | (grows-downwards)        |
          |                          |
          |                          |
          |                          |
          |         F R E E          |
          |        S P A C E         |
          |                          |
          |                          |
          |                          |
          |                          |
          |     (grows upwards) Heap |
          +--------------------------+
          |                          |
          |    Initialized data      |
          |         segment          |
          |                          |
          +--------------------------+
          |                          |
          |     Initialized to       |
          |        Zero (BSS)        |
          |                          |
          +--------------------------+
          |                          |
          |      Program Code        |
          |                          |
          +--------------------------+

#### Data Segment

The data segment contains the global and static data that are explicitly initialized by the users containing the intialized values.

The other part of data segment is called BSS (because of the old IBM systems had that segment initialized to zero). It is the part of memory where the OS initializes the memory block to zeros. That is how the uninitialized global data and static get default value as zero. This area is fixed and has static size.

The data area is separated into two areas based on explicit initialization because the variables that are to be initialized can be initialized one-by-one. However, the variables that are not initialized need not be explicitly initialized with 0's one-by-one. Instead of that, the job of initializing the variable is left to the OS. This bulk initialization can greatly reduce the time required to load the executable file.

Mostly the layout of the data segment is in the control of the underlying OS, still some loaders give partial control to the users. This information may be useful in applications such as embedded systems.

This area can be addressed and accessed using pointers from the code. Auto variables have overhead in initializing the variables each time they are required and code is required to do that initialization. However, the variables in the data area does not have such runtime overload because the initialization is done only once and that too at loading time.

#### Code segment

The program code is the code area where the executable code is available for execution. This area is also of fixed size. This can be accessed only by function pointers and not by other data pointers. Another important information to note here is that the system may consider this area as read only memory area and any attempt to write in this area leads to undefined behavior.

Constant strings may be placed either in code or data area and that depends on the implementation.

# 3. Stack vs Heap Pros and Cons

## Stack

   - very fast access
   - don't have to explicitly de-allocate variables
   - space is managed efficiently by CPU, memory will not become fragmented
   - local variables only
   - limit on stack size (OS-dependent)
   - variables cannot be resized

## Heap

   - variables can be accessed globally
   - no limit on memory size
   - (relatively) slower access
   - no guaranteed efficient use of space, memory may become fragmented over time as blocks of memory are allocated, then freed
   - you must manage memory (you're in charge of allocating and freeing variables)
   - variables can be resized using realloc()

### another summary:

Heap memory is used by all the parts of the application whereas stack memory is used only by one thread of execution.

Whenever an object is created, it’s always stored in the Heap space and stack memory contains the reference to it. Stack memory only contains local primitive variables and reference variables to objects in heap space.

Objects stored in the heap are globally accessible whereas stack memory can’t be accessed by other threads.
Memory management in stack is done in LIFO manner whereas it’s more complex in Heap memory because it’s used globally. Heap memory is divided into Young-Generation, Old-Generation etc, more details at Java Garbage Collection.

Stack memory is short-lived whereas heap memory lives from the start till the end of application execution.
We can use -Xms and -Xmx JVM option to define the startup size and maximum size of heap memory. We can use -Xss to define the stack memory size.

When stack memory is full, Java runtime throws java.lang.StackOverFlowError whereas if heap memory is full, it throws java.lang.OutOfMemoryError: Java Heap Space error.

Stack memory size is very less when compared to Heap memory. Because of simplicity in memory allocation (LIFO), stack memory is very fast when compared to heap memory.

# Example:

    package com.journaldev.test;

    public class Memory {

	    public static void main(String[] args) { // Line 1
		int i=1; // Line 2
		Object obj = new Object(); // Line 3
		Memory mem = new Memory(); // Line 4
		mem.foo(obj); // Line 5
	    } // Line 9

	    private void foo(Object param) { // Line 6
		String str = param.toString(); //// Line 7
		System.out.println(str);
	    } // Line 8

    }

let's discuss the Stack and Heap memory with reference to above program and how they are being used to store primitive, Objects and reference variables.

   - As soon as we run the program, it loads all the Runtime classes into the Heap space. When main() method is found at line 1, Java Runtime creates stack memory to be used by main() method thread.

   - We are creating primitive local variable at line 2, so it’s created and stored in the stack memory of main() method.

   - Since we are creating an Object in line 3, it’s created in Heap memory and stack memory contains the reference for it. Similar process occurs when we create Memory object in line 4.

   - Now when we call foo() method in line 5, a block in the top of the stack is created to be used by foo() method (like the main() method). Since Java is pass by value, a new reference to Object is created in the foo() stack block in line 6.
   - A string is created in line 7, it goes in the String Pool in the heap space and a reference is created in the foo() stack space for it.
   - foo() method is terminated in line 8, at this time memory block allocated for foo() in stack becomes free.
In line 9, main() method terminates and the stack memory created for main() method is destroyed. Also the program ends at this line, hence Java Runtime frees all the memory and end the execution of the program.