1. `header`

Title of the webpage.

2. `main`

Indicates where the main block of content is located on the webpage.

3. `static content`

paragraph, link, ordered list, unordered list

4. `dynamic or responsive content` (inside `<form>..</form>`)

radio buttons, check boxes, text boxes, submit buttons, etc.

- note: a good practice would be having a label element and assign the `for` attribute with the value of the >input element's `id`.
- note: for organization purposes, use `div` (division) as a container to group other elements. 
- note: Declare the Doctype of an HTML document (HTML5)
`<!DOCTYPE html>`
`<html>`
  `<h1>test</h1>`
`</html>`
- note: Define the Header and Body of an HTML document<br />
`<!DOCTYPE html>`<br />
`<html>` <br />
  `<head>`<br />
    `<meta />`<br />
  `</head>`<br />
  `<body>`<br />
    `<div>`<br />
    `</div>`<br />
  `</body>`<br />
`</html>`<br />
- Any markup with information about your page would go into the head tag. 
- Any markup with the content of the page (what displays for a user) would go into the body tag.
- Metadata elements, such as link, meta, title, and style, typically go inside the head element.