# Introduction
This widget is an extension of a CCombo text field. It allows user to select a data, but instead of displaying data as a list it displays data as a tree:

<img width="409" height="266" alt="image" src="https://github.com/user-attachments/assets/b2dad35a-642e-4157-9705-120a6db8bd19" />

# Usage
You use this widget like a CCombo widget :

```java
 CTreeCombo ctc = new CTreeCombo(group, SWT.BORDER | SWT.READ_ONLY);
 ctc.setLayoutData(new GridData(200, SWT.DEFAULT));
```

You fill the widget like a Tree widget, so you have to create CTreeComboItem that may have children:

```java
 for (final Country country : modelList) {
   final CTreeComboItem item = new CTreeComboItem(ctc, SWT.NONE);
   item.setText(country.getName());
   for (final String commiter : country.getCommiters()) {
     final CTreeComboItem commiterItem = new CTreeComboItem(item, SWT.NONE);
     commiterItem.setText(commiter);
   }
 }
```

# Examples
An example called **PasswordRevealerSnippet.java** is located in the plugin **org.eclipse.nebula.widgets.passwordrevealer.snippets**.

This example is also available here : [CTreeComboSnippet.java](https://raw.githubusercontent.com/eclipse/nebula/master/widgets/ctreecombo/org.eclipse.nebula.widgets.ctreecombo.snippets/src/org/eclipse/nebula/widgets/ctreecombo/snippets/CTreeComboSnippet.java)