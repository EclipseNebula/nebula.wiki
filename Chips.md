# Introduction

<img width="593" height="316" alt="image" src="https://github.com/user-attachments/assets/e2a4e277-f108-4738-99f9-571c46cd9a52" />

This widget displays a round-shaded button. It could be used for example to filter a list of data (like the tags in blogs)

# Usage
The first thing to do is instantiate the widget. 2 style flags can be applied : **SWT.PUSH** to create a Chip displayed like a toogle button or **SWT.CHECK** to create a Chip that reacts like a checkbox. You can use the **SWT.CLOSE** flag to display a "close" button.

```java
final Chips chip1 = new Chips(cmp, SWT.NONE);
final Chips chip2 = new Chips(cmp, SWT.CLOSE);
final Chips chip3 = new Chips(cmp, SWT.CHECK | SWT.CLOSE);
```

This widget is highly customizable : you can change the background color, the foreground color, the border color, ... You can also customize these colors when the mouse is hover, when the button is "selected" (toggle on), ... For that, just call the relevant setters. I recommand you to look at the snippet, which shows all possibilities.

# Example
An example called **ChipsSnippet.java** is located in the plugin **org.eclipse.nebula.widgets.chips.snippets**.

This example is also available here : [ChipsSnippet.java](https://github.com/eclipse/nebula/blob/master/widgets/chips/org.eclipse.nebula.widgets.chips.snippets/src/org/eclipse/nebula/widgets/chips/ChipsSnippet.java)