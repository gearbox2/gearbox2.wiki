### Use CSS Variables to change several elements at once
* create the custom CSS variable in the style class declaration:
```
--penguin-skin: gray;
```
* Use a custom CSS Variable
```
background: var(--penguin-skin);
```
* After you create your variable, you can assign its value to other CSS properties by referencing the name you gave it.
* Attach a Fallback value to a CSS Variable
```
background: var(--penguin-skin, black);
```
* This will set background to black if your variable wasn't set or the given variable is invalid. Note that this can be useful for debugging.
* This fallback is not used to increase browser compatibility, and it will not work on **IE** browsers.