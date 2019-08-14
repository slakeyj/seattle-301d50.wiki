### Pair Programming
* There are 2 roles in pair programming:
  * Driver: Does all of the typing of code
  * Navigator: Guides the driver, but should not type any code
#### 6 reasons for pair programming:
1. Greater efficiency
   * It’s easier to catch mistakes with two sets of eyes on the code.  Produces higher quality code when you have 2 sets of knowledge to work through a problem.
2. Engaged collaboration
   * You’re more focused and less likely to get distracted by other things such as social media.  
3. Learn from fellow students.
   * Exposes students to different ways of solving problems that they may not have thought of themselves.
4. Social Skills. 
   * Helps to improve them.  Communication is key when pair programming because you need to be able to express your ideas clearly to your partner.
5. Job Interview Readiness
   * Many interviews include pair programming.  
6. Work Environment Readiness
   * Code Fellow student will be ready to hit the ground running at a new job since they are already skilled in pair programming.  This will save time for the employer and CF grad.

#### jQuery
* jQuery allows you to:
  * Select elements
  * Perform tasks: do something with the elements selected
  * Handle Events
* Some things to keep in mind when using jQuery:
  * jQuery stores a reference to nodes in the DOM tree.  It does not create a copy.
  * There is no need to use a for loop.  Instead, the method .each() can be used.
  * Methods that update an element can be chained using dot notation. Methods that retrieve an element cannot be chained.
  * The following code is used to check that a page is ready for your code to be worked with:
```
$document.ready(function() {
//script here
});
```
Or
```
$(function() {
	//script here
});  
```

* 4 methods to update elements:
  * .html()
  * .text()
  * .replaceWith()
  * .remove()
* Methods for inserting elements:
  * .before()
  * .after()
  * .prepend()
  * .append()
