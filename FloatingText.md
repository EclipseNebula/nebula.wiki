[< Back to Nebula Main Page](/Nebula "Nebula")

## Introduction

<img width="620" height="718" alt="image" src="https://github.com/user-attachments/assets/6f475472-86ba-409d-8996-bb86c2b53c0e" />

A floating text widget that combines a label an a text in a composite and floats the label above the text.

## Contents

*   [1 Introduction](#Introduction)
*   [2 Usage](#Usage)
*   [3 Examples](#Examples)

## Usage

Instantiate a `FloatingText` and then operate on the Text.

```java
final FloatingText txt1 = new FloatingText(group, SWT.BORDER);
txt1.setLayoutData(new GridData(GridData.FILL, GridData.FILL, true, false));
txt1.getText().setMessage("Floating text");
```

And _voilà_ !

You can decorate the FloatingText in various ways, for example by adding a separator and playing with the colors:

```java
final FloatingText txt11 = new FloatingText(group, SWT.BORDER | SWT.SEPARATOR);
txt11.setLayoutData(new GridData(GridData.FILL, GridData.FILL, true, false));
txt11.getText().setMessage("Text + Separator + Gray label");
txt11.getLabel().setForeground(txt11.getDisplay().getSystemColor(SWT.COLOR\_GRAY));
```

## Examples

We have snippets with more examples in the [FloatingText Snippet Directory](https://github.com/eclipsenebula/tree/master/widgets/floatingtext/org.eclipse.nebula.widgets.floatingtext.snippets/src/org/eclipse/nebula/widgets/floatingtext/snippets)