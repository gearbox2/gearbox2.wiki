### Use Hex Code for Specific Colors
```html
body {
  color: #000000;
}
```
* `#000000` represents the `color` black
* hex codes use 6 hexadecimal digits to represent colors, two each for red (R), green (G), and blue (B) components.
### Use Abbreviated Hex Code
* red's hex code `#FF0000` can be shortened to `#F00`. 
* This shortened form gives one digit for red, one digit for green, and one digit for blue.
* This reduces the total number of possible colors to around 4,000. 
* The browsers will interpret #FF0000 and #F00 as exactly the same color.
### Use RGB values to Color Elements
```
rgb(0, 0, 0)        <!-- black-->
rgb(255, 255, 255). <!-- white-->
rgb(255, 165, 0).   <!-- orange-->
```
* RGB lets you specify the brightness of each color with a number between 0 and 255.
* If you do the math, the two digits for one color equal 16 times 16, which gives us 256 total values. 
* So RGB, which starts counting from zero, has the exact same number of possible values as hex code.