You can create CSS style using the following methods:
* `element/tag` selector
* `class` selector
* `id` selector
* `attribute` selector

***

- example of **element/tag** selector:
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
- example of **attribute** selector:
```html
[type='radio'] {
  margin: 20px 0px 20px 0px;
}
```

***

A few words about the element `id`:
* An `id` is not reusable and should only be applied to one element. 
* An `id` also has a higher specificity (importance) than a class.
  * So if both are applied to the same element and have conflicting styles, the styles of the `id` will be applied.
* You can use `id` to select and modify specific elements using _JavaScript_.
* `id` attributes should be unique, even though browsers won't enforce this. 

