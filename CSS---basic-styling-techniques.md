With CSS (Cascading Style Sheet), there are hundreds of `CSS properties` that you can use to change the way an element looks on your page. Instead of _inline CSS_ as in `<h2 style="color: blue;">` (which styles only that particular element), you can use `CSS selector` to style different HTML elements.

At the top of HTML code, create a `style block`
```
     <style>
       h2 {
         color: red;
       }
     </style>
```
* Inside that style block, you have created a _CSS selector_ for all h2 elements. 
* For that CSS selector, you have created a style rule that makes all h2 elements to be red.

Another way is to use `CSS class` to style an element. Classes are _**reusable**_ styles that can be added to HTML elements. Here's an example CSS class declaration:
```
     <style>
       .blue-text {
         color: blue;
       }
     </style>
```
You can apply this `class` to an HTML element like this: `<h2 class="blue-text">some text</h2>`. 
* Note that in your CSS style element, class names start with a period. In your HTML elements' class attribute, the class name does not include the period. 
* Classes allow you to use the same CSS styles on multiple HTML elements. 
* For example, you can apply the `blue-text class` to a `p` element like this: 
```
     <p class="blue-text">a paragraph</p>
```