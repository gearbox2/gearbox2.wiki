You can create style groups via the following methods:
* `tag` (`<p>`, `<h2>`, etc.)
* `class` selector
* `id` selector
* `attribute` selector


***

- example of **tag** selector:
```html
 p {
    font-size: 16px;
    font-family: monospace;
  }
```

- example of **class** selector:
```html
.thick-green-border {
    border-color: green;
    border-width: 10px;
    border-style: solid;
    border-radius: 50%;
  }
```

- example of **id** selector:
```html
#cat-photo-element {
  background-color: green;
}
```
- example of **id** being applied to `h2` element:
`<h2 id="cat-photo-element">`
- An id is not reusable and should only be applied to one element. An id also has a higher specificity (importance) than a class so if both are applied to the same element and have conflicting styles, the styles of the id will be applied.

- example of **attribute** selector:
```html
[type='radio'] {
  margin: 20px 0px 20px 0px;
}
```
- understand `absolute` versus `relative` units (`px/mm/in` vs. `em/rem`)