## Types of Errors

#### Reference Errors
* Variable not yet declared
* const and let Temporal Dead Zone (TDZ)

#### Syntax Errors
* Something cannot be parsed in terms of syntax

#### Range Errors
* Trying to manipulate an object with a length and give it an invalid length.  Like giving an array a negative length.

#### Type Errors 
* When the types (number, string, boolean, etc) you are trying to use are incompatible.
* Accessing a property that isn't defined.

## Debugging
* Simplest way is with a console.log();
* Another way is to use chrome developer tools.
  * Open your javascript page and choose your file to debug.  Click the line you want to debug and refresh your page.
  * You can also get this breakpoint by putting a *debugger* statement in your code in the line you want to break.
Sources:
 * Conditional Breakpoints: right click a previously set breakpoint.  Makes your program stop at that point only if a condition is met.

https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c