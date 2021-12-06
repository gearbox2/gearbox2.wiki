### CSS inheritance.

Every HTML page has a `body` element.
```html
     <style>
       body {
       background-color: black;
       }
     </style>
```
The above code alone renders a black screen on the browser. This proves that the body element exists. You can style your body element just like any other HTML element, and all your other elements will inherit your body element's styles.

### CSS precedence
Sometimes your HTML elements will receive multiple styles that conflict with one another.
```html
     <style>
       body {
         background-color: black;
         font-family: monospace;
         color: green;
       }
       .pink-text{
         color: pink;
       }
     </style>
     <h1 class="pink-text">Hello World!</h1>
```
The result shows that the color style using the `class` selector overrides the `body` element's color style (which is in the body element's style declaration).

The second class declaration will always take precedence over the first. 
```html
     <style>
       body {
         background-color: black;
         font-family: monospace;
         color: green;
       }
       .pink-text {
         color: pink;
       }
       .blue-text {
         color: blue;
       }
     </style>
     <h1 class="blue-text pink-text">Hello World!</h1>
```
This code will render the text (h1) in blue color. The order of the class declarations in the <style> section is important; the order the classes are listed in the HTML element doesn't matter.

The `id` attribute will always take precedence.
```html
     <style>
       body {
         background-color: black;
         font-family: monospace;
         color: green;
       }
       #orange-text {
       color: orange;
       }
       .pink-text {
         color: pink;
       }
       .blue-text {
         color: blue;
       }
     </style>
     <h1 id="orange-text" class="pink-text blue-text">Hello World!</h1>
```
The above code will render the text in orange.

Inline styles will override all the other style declaration (`body`, `class`, `id`).
```html
     <h1 style="color: white" id="orange-text" class="pink-text blue-text">Hello World!</h1>
```
The above code will show the text in white.

In many situations, you will use CSS libraries. These may accidentally override your own CSS. So when you absolutely need to be sure that an element has specific CSS, you can use `!important`, which override all other style declaration (`body`, `class`, `id`, `inline`).
```html
       .pink-text {
         color: pink !important;
       }
```
Use `!important` to override all other styles!
