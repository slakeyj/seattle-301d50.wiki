### Responsive Web Design:
* Responsive Web Design is the practice of building a website that is suitable for every device and screen size.
* It is broken into 3 main components:
  * Flexible layouts
  * Media Queries
  * Flexible Media
* Flexible Layouts
  * Uses a grid system that resizes to any width.
  * Uses percentage and em units.
  *Formula to help identify proportions of a flexible layout using relative values:
    * Target element width / width of parent element = relative width of target element
* Media Queries
* Gives the ability to specify different styles for individual browser and device circumstances
  * Uses an @media rule, followed by the media type and a query expression.
  * If the query expression equates to true, the styles will be applied.
* Flexible Media
  * Media doesn’t always scale in responsive design.
  * One way to deal with this is to set the max-width to 100%.
  * This doesn’t work for iframes.  Must set its parent element to absolute position with a width of 100%.

### Floats:
* Positioned left or right.  Remain a part of the flow of a web page with text and images wrapping around it.
* To keep elements from wrapping around the floated element, use clear.
* If a parent element only contains floated elements, it will collapse down to nothing.  To avoid this, clear the float after the floated elements.  This can be done in 3 ways:
  * Create an empty div element after the floated element giving it a clear: both style.
  * Give the parent element a style of overflow: auto; or overflow: hidden;
  * Use :after applied to parent element, insert a small bit of content that is hidden from view and use clear: both.
