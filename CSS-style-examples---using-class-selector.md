Use CSS class selector to style an image (or _any element_):

You can specify image size, by creating a CSS style class: 
```html
     <style>
       .larger-image {
         width: 500px;
       }
     </style>
```
and then assign this _class_ to an image to specify its size,
```html
     <img class="larger-image" src="https://mysite.com/my-image.jpg" alt="">
```

You can add borders to your image, by creating a CSS style class:
```html
     <style>
       .thin-red-border {
         border-color: red;
         border-width: 5px;
         border-style: solid;
         border-radius: 10px;
       }
     </style>
```
and then assign this _class_ to an image to add borders to it.

So, an image can have specific size and defined borders, by using the `class` attribute.
```html
     <img class="larger-image thin-red-border" src="https://mysite.com/my-image.jpg" alt="">
```
In addition to `pixels` (which can be used to created rounded borders), you can also specify the border-radius using a percentage. 
```html
         border-radius: 50%;
```
This will create a circle image.

You can set an element's background color by creating a CSS class:
```html
       .green-background {
         background-color: green;
       }
```
And assign this class to your element. Say, `<div class="green-background">`