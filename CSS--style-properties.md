There are basic style properties that you can use to change the font, color, and spacing of an element, for a start.
* font-size
```
     h1 {
       font-size: 30px;
     }
```
* font-family
```
     h2 {
       font-family: sans-serif;
     }
```
### import a Google font
In addition to specifying common fonts that are found on most operating systems, you can also specify non-standard, custom web fonts for use on your website. There are many sources for web fonts on the Internet. For this example we will focus on the _Google Fonts library_.

Google Fonts is a free library of web fonts that you can use in your CSS by referencing the font's `URL`.

To import a Google Font, you can copy the font's URL from the Google Fonts library and then paste it in your HTML (before the `opening style element`):
```
<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">
```
You can use this _custom font_ in the `CSS style block` like so:
```
     h2{
       font-family: Lobster;
     }
```
When one font isn't available, you can tell the browser to "degrade" to another font. There are several default fonts that are available in all browsers. These generic font families include `monospace`, `serif` and `sans-serif`.  
```
     font-family: FAMILY_NAME, GENERIC_NAME;
```
* The GENERIC_NAME is optional, and is a _fallback_ font in case the other specified font is not available. 
* Note font family names are case-sensitive and need to be wrapped in quotes if there is a space in the name. For example, you need quotes to use the "Open Sans" font. 
* Generic font family names are not case-sensitive. Also, they do not need quotes because they are CSS keywords
### element size, spacing, and color

### font-family (style), font size, and color

### image size, and border

### use CSS variables to change several elements at once