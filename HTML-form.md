* ## form structure
  * HTML form is typically used to collect & submit user data somewhere else for processing
```html
     <form action="/url-where-you-want-to-submit-form-data">
       <input>
       <button type="submit">this button submits the form</button>
     </form>
```
* ## commonly used elements within HTML form
  * text input field - `<input type="text" placeholder="this is placeholder text">` (see "tips & tricks" for more on placeholder)
  * radio buttons - all related radio buttons should have the `same` name attribute to create a radio button group (so that selecting any single radio button will automatically deselect the other buttons within the same group)
    * use `for` attribute in `<label>` tag and assign it with the value of the associated `<input>` element's `id`
```html
     <label for="indoor"> 
       <input id="indoor" value="indoor" type="radio" name="indoor-outdoor">Indoor 
     </label>
     <label for="outdoor">
       <input id="outdoor" value="outdoor" type="radio" name="indoor-outdoor">Outdoor 
     </label>
```
* ..
  * use checkboxes for questions that may have more than one answer
```html
     <label for="loving">
       <input id="loving" value="loving" type="checkbox" name="personality"> Loving
     </label>
     <label for="lazy">
       <input id="lazy" value="lazy" type="checkbox" name="personality"> Lazy
     </label>
     <label for="energetic">
       <input id="energetic" value="energetic" type="checkbox" name="personality"> Energetic
     </label>
```
* ## form action
  * In the above examples, you have two radio inputs. When the user submits the form with the indoor option selected, the form data will include the line: `indoor-outdoor=indoor`. This is from the `name` and `value` attributes of the "**indoor**" input.

  * If you omit the value attribute, the submitted form data uses the default value, which is `on`. In this scenario, if the user clicked the "indoor" option and submitted the form, the resulting form data would be `indoor-outdoor=on`, which is not useful. 
  * So the `value` attribute needs to be set to something to identify the option. This is true for both radio buttons and checkboxes.

* ## tips & tricks
  * make your input element a required field - by adding the `required` attribute, as in `<input type="text" required>`
  * set a checkbox or radio button to be checked by default - by using the `checked` attribute.
  * use `placeholder` attribute to inform user what data is expected for the input field (good practice)