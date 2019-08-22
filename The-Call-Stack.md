#### What is the call stack?
* The call stack is a mechanism for an interpreter to keep track of its place in a script that is calling multiple functions.
* It is mostly used for function calls.
* It uses the Last in, First Out (LIFO) principle. In other words, the last function that is pushed into the stack is the first to be removed from it.

#### What is the order in which the call stack runs?
* When a function is called, the interpreter add its to the call stack and then carries out that function.
* Any functions called by that function are then added further up the call stack and runs them where their calls are at.
* when the function is done running, it is removed from the stack, and the interpreter carries on to the next thing.
 
#### What is a stack overflow and how is it caused?
* A stack overflow occurs if the stack takes up more space than was assigned to it.
* It occurs when a function calls itself (recursive) without an exit point.

Sources:
https://developer.mozilla.org/en-US/docs/Glossary/Call_stack