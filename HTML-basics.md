# HTML - structure & layout of the content

* ### some basic concepts
  * HTML tag - `<p>`This is a paragraph.`</p>` (`<p>` and `</p>` are HTML tags)
  * HTML element - `<p>`This is a paragraph.`</p>` (this whole thing is a paragraph element)
  * HTML attribute - `<p style="color: blue;">`test`</p>` (`style` is an HTML attribute; also inline CSS code)

* ### key elements
  * `h1, h2, ..., h6` - main heading (**h1**) and different level of sub-headings, also provide _structure_ for the content (text)
    * It is important for the heading tags to have semantic meaning and relate to each other (not just for their size values).
      * _Semantic meaning_ means that the tag you use around content indicates the `type` of information it contains.
      * Each page should always have one (and only one) **h1** element, which is the _main subject_ of your content. 
      * The headings are used in part by search engines to understand the topic of the page.

  * image - `<img src="https://www.mysite.com/my-image.jpg" alt="">` 
  * link - `<a href="https://www.mysite.com" target="_blank">anchor text</a>` 
    * The anchor `target` attribute with the value of `“_blank”` opens the linked document in a new window or tab.
  * bullet list/unordered list - 
```html
     <ul>
       <li>list item</li>
       <li>another list item</li>
     </ul>
```
* ..
  * ordered list - 
```html
     <ol>
       <li>list item 1</li>
       <li>list item 2</li>
     </ol>
```
* ### bonus points
  * add a link to your image - embed your image `<img>` within an `<a>` element
```html
     <a href="https://www.mysite.com" target="_blank">
       <img src="https://www.mysite.com/my-image.jpg" alt="">
     </a>
```
* ..
  * use an internal anchor link, to jump to its target element:
```html
     <a href="#footer">Go to footer</a>
       ...
     <footer id="footer">Contacts</footer>
```
* ..
  * add video to your webpage - 
``` html
     <iframe id="video" height="315"
        src="https://www.youtube-nocookie.com/embed/y8Yv4pnO7qc?rel=0&amp;controls=0&amp;showinfo=0"
        frameborder="0"
        allowfullscreen>
     </iframe>
```
* ..
  * HTML5 elements - `main, header, footer, nav, video, article, section` and others
    * these tags give a descriptive structure to your HTML, make your HTML easier to read
    * help with Search Engine Optimization (SEO) and accessibility.

* ### [HTML form](https://github.com/gearbox2/gearbox2/wiki/HTML-form) 
  * for collecting _user input/user data_ and send it somewhere for processing

* ### tips & tricks
  * HTML comment - `<!-- <h1>Hello World</h1> -->` (use <!-- and --> to wrap the portion you want comment out)
  * use `<br>` to add a line break
  * placeholder (text or link) - use placeholder text (some random text) to test for design and style effect; use "#" for dead link as in `<a href="#">` 
  * use `<div>` (division) to group a set of elements and provide structure
  * HTML elements flow sequentially top to bottom
  * [sample HTML structure](https://github.com/gearbox2/gearbox2/wiki/Sample-HTML-structure)

* ### additional info
  * https://www.w3schools.com/html/