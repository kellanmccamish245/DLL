****************
* Double Linked List
* CS 221
* 4/9/26
* Kellan McCamish, kellancarrillo5
**************** 

OVERVIEW:

This program implements Double-linked, a node-based implementation of IndexUnsortedList that supports a basic Iterator and a ListIterator. These iterators allow you to navigate forwards and backwards and supports add, remove, and set operations. Additonally there is a full test suite in ListTester that was utilized to verify correct behavior for all methods and scenerios. 

INCLUDED FILES:

 * IUDoubleLinkedList.java - source file, double linked list implementation of IndexUnsortedList including a DLLIterator class
 * ListTester.java - source file, verifies the behavior of IndexedUnsortedList and implementation with all ListIterator methods and concurrency scenarios
 * Node.java - source file, double linked node that stores an element and is able to references to both the next and previous nodes
 * IndexUnsorted.java - source file, the interface that defines all methods that IUDoubleLinkedList inherits
 * README.txt - this file


COMPILING AND RUNNING:

From the directory containing all source files, compile the driver class and all dependent files with the command:
$ javac ListTester.java
Run the compiled class file with the command: 
$ java ListTester
The output will display to the console each test result followed by a final summary showing total tests run, passed, and failed.

PROGRAM DESIGN AND IMPORTANT CONCEPTS:
 Explain the main concepts and organization of your program so that
 the reader can understand how your program works. This is not a repeat
 of javadoc comments or an exhaustive listing of all methods, but an
 explanation of the critical algorithms and object interactions that make
 up the program.

 Explain the main responsibilities of the classes and interfaces that make
 up the program. Explain how the classes work together to achieve the program
 goals. If there are critical algorithms that a user should understand, 
 explain them as well.
 
 If you were responsible for designing the program's classes and choosing
 how they work together, why did you design the program this way? What, if 
 anything, could be improved? 

The interface IndexUnsortedList interface defines the contract signed by DoubleLinkedList when it inherits IndexUnsortedList and is ultimately what this program is centered around. Some of these methods include indexed access, unsorted storage, add/remove/set operations at different positions, and both Iterator and ListIterator support. By using an interface, it can be easily modified for any future implementation as we had done previously in assignments SLL and arrayList. Node<T> is a double-linked node for linear data stuctures that is utilized in DoubleLinkedList, essentially creating the building blocks of the list. It is able to hold an element and references to both the next and previous nodes. Having both directions is what makes the list double linked by allowing you to go through the list both forward and backward. From there IUDoubleLinkedList is ready to inherit IndexUnsortedList. It keeps track of a head reference, tail reference, size counter, and modCount that increments on every change to the list. There are two helper methods I added to IUDoubleLinkedList, nodeAt(int index) and removeNode(Node<T>). nodeAt(int index) starts at the head when the target index is in the first half of the list and starts at the tail when its in the second half, helping save time to find the node. Additionally removeNode(Node<T>) saves lines of code that would have been written in each remove method. Each remove method finds the correct node and passes it to the helper, keeping it effective and clear. There is also a inner class, DLLIterator that handles both the basic Iterator and ListIterator. It keeps track of the nextNode, prevNode, and which direction the last movement was. A key component of the DLLIterator is that every method checks whether the list has been modified from outside the iterator and throws a ConcurrentModificationException if it has. 

TESTING:

Testing was done with the provided testing class ListTester and adding upon it in stages. Each scenario builder method constructs a list in a specific state, modifies it, and then tests if it was the anticipated result. These test checks every observable property of the list in that state like the size, isEmpty, first, last, contains, get, indexOf, toString, all iterator states, and all expected exceptions for out-of-bounds or invalid operations. The testing class covers four list sizes: empty, one element, two elements, three elements for all of the construction scenarios. The ListIterator were also written for all of the list sizes. 

All tests are passing with no failure.

DISCUSSION:
 
 Discuss the issues you encountered during programming (development)
 and testing. What problems did you have? What did you have to research
 and learn on your own? What kinds of errors did you get? How did you 
 fix them?
 
 What parts of the project did you find challenging? Is there anything
 that finally "clicked" for you in the process of working on this project?
 
 
