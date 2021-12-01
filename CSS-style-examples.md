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
       }
     </style>
```
and then assign this _class_ to an image to add borders to it.

So, an image can have specific size and defined borders.
```html
     <img class="smaller-image thick-green-border" src="https://mysite.com/my-image.jpg" alt="">
```