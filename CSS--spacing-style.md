All HTML elements are essentially little rectangles. Three important properties control the space that surrounds each HTML element: `padding`, `border`, and `margin`.

### padding
* An element's `padding` controls the amount of space between the element's content and its border. (spacing within)
  * When you increase an element's padding, it will increase the distance (padding) between the text and the border around it.
  * This essentially expands the element, if there's enough space in its parent element.
  * CSS allows you to control the padding of all four individual sides of an element with `padding-top`, `padding-right`, `padding-bottom`, and `padding-left`.
  * clockwise notation - `padding: 10px 20px 10px 20px;`
    * The four values correspond to: top, right, bottom, left (produces the same result as using the side-specific padding instructions)

### margin
* An element's `margin` controls the amount of space between an element's border and surrounding elements. (spacing outside)
  * When you increase an element's margin, it will increase the distance between its border and surrounding elements. 
  * This essentially shrinks the element. (would there be conflict if the element's children size is too big for it to contain?)
  * If you set an element's margin to a negative value, the element will grow larger.
  * CSS allows you to control the margin of all four individual sides of an element with `margin-top`, `margin-right`, `margin-bottom`, and `margin-left`.
  * clockwise notation - `margin: 10px 20px 10px 20px;`
    * These four values work like a clock: top, right, bottom, left (a short-hand notation).
