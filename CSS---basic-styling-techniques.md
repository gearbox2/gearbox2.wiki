With CSS (Cascading Style Sheet), there are hundreds of `CSS properties` that you can use to change the way an element looks on your page. Instead of _inline CSS_ as in `<h2 style="color: blue;">` (which styles only that particular element), you can use `CSS selector` to style different HTML elements.

### element selector
At the top of HTML code, create a `style block`, and use element selector (`h2` in this case) to style the same type of elements (all the `h2` elements) in the HTML below.
```html
     <style>
       h2 {
         color: red;
       }
     </style>
```
* Inside that style block, you have created a _CSS selector_ for all h2 elements. 
* For that CSS selector, you have created a style rule that makes all h2 elements to be red.

### class selector
Another way is to use `CSS class` to style an element. Classes are _**reusable**_ styles that can be added to HTML elements. Here's an example CSS class declaration:
```html
     <style>
       .blue-text {
         color: blue;
       }
     </style>
```
You can apply this `class` to an HTML element like this: `<h2 class="blue-text">some text</h2>`. 
* Note that in your CSS style element, class names start with a period. In your HTML elements' class attribute, the class name does not include the period. 
* Classes allow you to use the same CSS styles on multiple HTML elements. 
* In fact, you can apply the `blue-text class` to any element, for example to a `p` element: 
```html
     <p class="blue-text">a paragraph</p>
```
* You can apply multiple classes to an element using its `class` attribute, by separating each class name with a _space_.
```html
     <img class="smaller-image thick-green-border" src="https://mysite.com/my-image.jpg" alt="">
```

### id selector
Next method is to use the `id` selector to style an element (which has its `id` attribute set to `form-element-1`):
```html
     <style>
       #form-element-1 {
         background-color: green;
       }
     </style>
```

### attribute selector
Last, you can use the [attr=value] attribute selector to style and element:
```html
     <style>
       [type='radio'] {
         margin: 20px 0px 20px 0px;
       }
     </style>
```
* In the above code, you have styled the margins for all the _radio buttons_.
* You can create a style for all the checkboxes, by using `[type='checkbox']` in the style block.