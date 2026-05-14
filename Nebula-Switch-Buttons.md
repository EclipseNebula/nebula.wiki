# Switch Buttons

These widgets are a switch button and a tr--state switch button to pick one value which are a different graphical representation of a checkbox button.

## Switch Button
<img width="355" height="452" alt="image" src="https://github.com/user-attachments/assets/14c8622b-7531-4a7f-915b-635487e8572d" />

### Usage

The API is similar to the Button widget. You can get or set the selection, add selection listeners, enable or disable the button, etc.

```java
final SwitchButton button = new SwitchButton(shell, SWT.NONE);
button.setText("Switch button...");
button.setTextForSelect("Selected...");
button.setTextForUnselect("Unselected...");
button.addListener(SWT.Selection, e -> {
    System.out.println("Before clicking, the selection was... " + button.getSelection());
});
```

### Customisation

By default, the button is grey, without border, with a blue background and two labels "On" and "Off". You can customise almost all elements of a switch button by setting the following properties:

* `textForSelect` — text associated to the selected state of the button
* `textForUnselect` — text associated to the unselected state of the button
* `text` — text displayed beside the button
* `round` — if `true`, the switch button's corners are round; if `false`, they are square
* `borderColor` — if set, a border is displayed around the widget
* `focusColor` — color of the button when it has focus
* `selectedForegroundColor` and `selectedBackgroundColor` — text and background colors of the selected state
* `unselectedForegroundColor` and `unselectedBackgroundColor` — text and background colors of the unselected state
* `buttonBorderColor`, `buttonBackgroundColor1` and `buttonBackgroundColor2` — colors of the toggle button (border and gradient)
* `gap` — gap between the button and the associated text
* `foreground`, `background` — foreground and background colors of the whole widget
* `font` — font of the widget

### Examples

An example called **SwitchButtonSnippet.java** is located in the plugin `org.eclipse.nebula.widgets.opal.switchbutton.snippets`.

This example is also available here: [SwitchButtonSnippet.java](https://github.com/eclipse/nebula/blob/master/widgets/opal/switchbutton/org.eclipse.nebula.widgets.opal.switchbutton.snippets/src/org/eclipse/nebula/widgets/opal/switchbutton/snippets/SwitchButtonSnippet.java)

### Tri-State Switch Button 

<img width="605" height="946" alt="image" src="https://github.com/user-attachments/assets/e64b8da0-58b3-4e1d-9349-6bd61f714264" />