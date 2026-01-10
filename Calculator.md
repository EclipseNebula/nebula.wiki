# Introduction

<img width="306" height="219" alt="image" src="https://github.com/user-attachments/assets/2dd9f06b-d159-4966-9d84-1e9fc50ba3d5" />

<img width="306" height="219" alt="image" src="https://github.com/user-attachments/assets/2dd9f06b-d159-4966-9d84-1e9fc50ba3d5" />

A simple calculator, displayed as a whole widget or inside a combo.

# Usage
This is very simple : you instantiate a **Calculator** or a **CalculatorCombo**, then you attach a **ModifyListener** in order to be informed when the value changed :

```java
final Calculator calc = new Calculator(shell, SWT.NONE);
calc.addModifyListener(new ModifyListener() {

 @Override
 public void modifyText(final ModifyEvent e) {
          System.out.println("New value is " + calc.getValue());
 }
});
```
And voilà !

# Examples
2 examples called **CalculatorSnippet.java** and **CalculatorComboSnippet.java** are located in the plugin `org.eclipse.nebula.widgets.opal.calculator.snippets`.

These examples are also available here :

- [CalculatorSnippet.java](https://github.com/eclipse/nebula/blob/master/widgets/opal/calculator/org.eclipse.nebula.widgets.opal.calculator.snippets/src/org/eclipse/nebula/widgets/opal/calculator/snippets/CalculatorSnippet.java)
- [CalculatorComboSnippet.java](https://github.com/eclipse/nebula/blob/master/widgets/opal/calculator/org.eclipse.nebula.widgets.opal.calculator.snippets/src/org/eclipse/nebula/widgets/opal/calculator/snippets/CalculatorComboSnippet.java)