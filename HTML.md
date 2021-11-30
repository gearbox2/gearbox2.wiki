# HTML - the structure & layout of the content

* ### Some basic concepts
  * HTML tag - `<p>`This is a paragraph.`</p>` (`<p>` and `</p>` are HTML tags)
  * HTML element - `<p>`This is a paragraph.`</p>` (this whole thing is a paragraph element)
  * HTML attribute - `<p style="color: blue;">`test`</p>` (style="color: blue;" is an HTML attribute)

* ### key elements
  * h1, h2, ..., h6 - headings, also provide structure for the content (text)
  * image - `<img src="https://www.mysite.com/my-image.jpg" alt="">` 

* ### bonus elements
  * video - 
```html 
     <iframe id="video" height="315"
        src="https://www.youtube-nocookie.com/embed/y8Yv4pnO7qc?rel=0&amp;controls=0&amp;showinfo=0"
        frameborder="0"
        allowfullscreen>
     </iframe>
```
main, header, footer, nav, video, article, section
* ### tips & tricks
  * HTML comment - `<!-- <h1>Hello World</h1> -->` (use <!-- and --> to wrap the portion you want comment out)
  * placeholder (text or link) - use placeholder text (some random text) to test for design and style effect; use "#" for dead link as in `href="#"` 