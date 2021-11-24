### Linking font library example:
`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`<br /><br />
`<style>`<br /><br />
  `.red-text {`<br />
    `color: red;`<br />
  `}`<br /><br />
  `h2 {`<br />
    `font-family: Lobster;`<br />
  `}`<br /><br />
  `p {`<br />
    `font-size: 16px;`<br />
    `font-family: monospace;`<br />
  `}`<br /><br />
`</style>`<br />

- Classes are reusable styles that can be added to HTML elements.
- Note that in your CSS style element, class names start with a period. 
- In your HTML elements' class attribute, the class name does not include the period.
- you can apply multiple classes to an element using its class attribute, by separating each class name with a space. 
- ?recommended practice: also used on rel="preload" link types, to make sure the browser only downloads file types that it supports.