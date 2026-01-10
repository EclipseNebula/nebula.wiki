# Introduction

<img width="640" height="152" alt="image" src="https://github.com/user-attachments/assets/f2f7d83e-aba3-4485-94a7-b0ad26963f62" />

<img width="640" height="152" alt="image" src="https://github.com/user-attachments/assets/9f585470-a6c8-4100-8af2-56edeecc03af" />

This widget with a checkbox. When one clicks on the checkbox, the whole content of the group is deactivated.

# Usage
This widget is divided in 2 parts :

- The checkbox that activates/deactivates the content
    - You can set/get the text and the font of the checkbox (by calling the methods `setText()` and `setFont()`)
    - You can get the value of the selection by using the getter `boolean isActivated()`
    - You can set the state of this checkbox (and thus enable or disable the content of the group) by using the methods `activate()` and `deactivate()`
- The content, which is a Composite, is accessible with the getter `getContent()`
- Use this composite to store elements

# Example
An example called **SnippetCheckBoxGroup** is available in the plugin **org.eclipse.nebula.widgets.opal.checkboxgroup.snippets**.

This example is also available here : 

[SnippetCheckBoxGroup.java](https://github.com/eclipse/nebula/blob/master/widgets/opal/checkboxgroup/org.eclipse.nebula.widgets.opal.checkboxgroup.snippets/src/org/eclipse/nebula/widgets/opal/checkboxgroup/snippets/SnippetCheckBoxGroup.java)