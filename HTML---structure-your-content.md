### Basic HTML tags:

1. `header`

Title of the webpage, and other properties, see **notes** sections.

2. `main`

Indicates where the main block of content is located on the webpage.

3. `static content` - blog posts or static portion of a webpage

header, paragraph, link, ordered list, unordered list

4. `<form>..</form>` (form is typically used to collect user data, such as survey or registration form)

* input elements - radio buttons, check boxes, text boxes, 
* submit buttons, etc.

- Comments in HTML start with `<!--` and end with a `-->`
- a good practice would be having a `label` element and assign the `for` attribute with the value of the `input` element's `id`.
- for organization purposes, use `div` (division) as a container to group other elements. 
- HTML5 came out in 2014.

### More on HTML tags:

- Declare the Doctype of an HTML document (HTML5)
```html
<!DOCTYPE html>
<html>
  <h1>test</h1>
</html>
- Define the Header and Body of an HTML document
<!DOCTYPE html>
<html>
  <head>
   <meta />
  </head>
  <body>
    <main>
      <div>
      </div>
    </main>
  </body>
</html>
```
<!DOCTYPE html>
<html>
  <head>
    <meta />
  </head>
  <body>
    <div>
    </div>
  </body>
</html>
- Any markup with **information** about your page would go into the `head` tag. 
- Any markup with the **content** of the page (what displays for a user) would go into the `body` tag.
- Metadata elements, such as `link`, `meta`, `title`, and `style`, typically go inside the `head` element.
- use **[CSS](https://github.com/gearbox2/gearbox2/wiki/CSS-basics)** (Cascading Style Sheets) to style HTML elements.
- every HTML page has a `body` element, and that its `body` element can also be styled with CSS.
- you can style your `body` element just like any other HTML element, and all your other elements will inherit your `body` element's styles.

- **HTML5** introduces more descriptive HTML tags. These include `main`, `header`, `footer`, `nav`, `video`, `article`, `section` and others.
- These tags give a descriptive structure to your HTML, make your HTML easier to read, and help with _Search Engine Optimization_ (SEO) and accessibility. 
- There will be no HTML6. The current HTML5 has become just HTML and will continually be updated with new features without version numbers. It's called “living standard”.