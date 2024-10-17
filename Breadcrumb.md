# Introduction
A simple breadcrumb toolbar.

![Breadcrumb](https://github.com/user-attachments/assets/a4d13996-ab2a-48d9-9a03-1eb6b49512f7)

## Usage
This is very simple: you instantiate a `Breadcrumb` object and then create `BreadcrumbItems` (it works like the SWT Toolbar):

```java
final Breadcrumb bc = new Breadcrumb(shell, breadCrumbArgument);
final BreadcrumbItem item = new BreadcrumbItem(bc, SWT.PUSH);
item.setText("Text");
```

And voilà!

The `BreadcrumbItem` can be labels (style `SWT.NONE`), buttons (style `SWT.PUSH`), or toggle buttons (style `SWT.TOGGLE`).

## Examples

An example called `BreadcrumbSnippet.java` is located in the plugin `org.eclipse.nebula.widgets.opal.breadcrumb.snippets`.

This example is also available here: [BreadcrumbSnippet.java](../blob/master/widgets/opal/breadcrumb/org.eclipse.nebula.widgets.opal.breadcrumb.snippets/src/org/eclipse/nebula/widgets/opal/breadcrumb/snippets/BreadcrumbSnippet.java)