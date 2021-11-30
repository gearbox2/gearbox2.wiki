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
    * use `for` attribute in `<label>` tag and assign it with the value of the associated `<input>` element's `id`
```
     <label for="indoor"> 
       <input id="indoor" type="radio" name="indoor-outdoor">Indoor 
     </label>
     <label for="outdoor">
       <input id="outdoor" type="radio" name="indoor-outdoor">Outdoor 
     </label>
```
* ..
  * use checkboxes for questions that may have more than one answer
```
     <label for="loving"><input id="loving" type="checkbox" name="personality"> Loving</label>
     <label for="lazy"><input id="lazy" type="checkbox" name="personality"> Lazy</label>
     <label for="energetic"><input id="energetic" type="checkbox" name="personality"> Energetic</label>
```
* ## make your input element a required field
  * by adding the `required` attribute - `<input type="text" required>`