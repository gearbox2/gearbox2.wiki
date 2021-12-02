### absolute vs relative units
* absolute units (`px`) - pixels, approximate the actual measurement on a screen there are some differences depending on a screen's resolution)
* relative units (`em` / `rem`) - relative to another length value 
  * For example, em is based on the size of an element's font. If you use it to set the font-size property itself, it's relative to the parent's font-size.
* here are several relative unit options that are tied to the size of the viewport. 
  * They are covered in the Responsive Web Design Principles section

### CSS inheritance.

* Every HTML page has a `body` element.
```html
     <style>
       body {
       background-color: black;
       }
     </style>
```
  * The above code alone renders a black screen on the browser. This proves that the body element exists.