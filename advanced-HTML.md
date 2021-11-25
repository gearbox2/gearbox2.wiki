### Three important properties control the space that surrounds each HTML element: _`padding`_, _`border`_, and _`margin`_.
* An element's _`padding`_ controls the amount of space between the element's content and its border.
> CSS allows you to control the padding of all four individual sides of an element with the padding-top, padding-right, padding-bottom, and padding-left properties.

* An element's _`margin`_ controls the amount of space between an element's border and surrounding elements.
* An element's _`border`_ can have different styles based on style, color, width, and radius.

### notes
- note that browsers interpret the HTML file _sequentially_ top to bottom. 
- It doesn't matter which order the classes are listed in the HTML element.
- However, the order of the class declarations in the `<style>` section is what is important. The second declaration will always take precedence over the first. (Browsers read [CSS](https://github.com/gearbox2/gearbox2/wiki/CSS-basics) from top to bottom in order of their declaration, which means that, in the event of a conflict, the browser will use whichever CSS declaration came last.)
- Another way to override class declarations is by styling `id` attributes
- And you can always use an `inline` style to override class and `id` declarations
- Use Clockwise Notation (_`top`_, _`right`_, _`bottom`_, _`left`_) to Specify the Padding of an Element (e.g. `padding: 10px 20px 10px 20px;`)
- margin works the same (w/ clockwise notation)
