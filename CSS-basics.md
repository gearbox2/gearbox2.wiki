### Linking font library example:
```html
<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`<br /><br />
<style>
  .red-text {
    color: red;
  }
  h2 
    font-family: Lobster;
  }
  p {
    font-size: 16px;
    font-family: monospace;
  }
</style>
```
- Classes are reusable styles that can be added to HTML elements.
- Note that in your CSS style element, class names start with a period. 
- In your HTML elements' class attribute, the class name does not include the period.
- you can apply multiple classes to an element using its class attribute, by separating each class name with a space. 
- ?recommended practice: also used on rel="preload" link types, to make sure the browser only downloads file types that it supports.