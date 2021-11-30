* ## form structure
  * HTML form is typically used to collect & submit user data somewhere else for processing
```html
     <form action="/url-where-you-want-to-submit-form-data">
       <input>
       <button type="submit">this button submits the form</button>
     </form>
```
* ## commonly used elements within HTML form
  * text input field - `<input type="text" placeholder="this is placeholder text">` (placeholder attribute is optional)
  * radio buttons - all related radio buttons should have the `same` name attribute to create a radio button group (so that selecting any single radio button will automatically deselect the other buttons within the same group)
```
     <label for="indoor"> 
       <input id="indoor" type="radio" name="indoor-outdoor">Indoor 
     </label>
     <label for="outdoor">
       <input id="outdoor" type="radio" name="indoor-outdoor">Outdoor 
     </label>
```
* ## make your input element a required field
  * by adding the `required` attribute - `<input type="text" required>`