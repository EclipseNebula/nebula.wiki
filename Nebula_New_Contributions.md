If you want to add a new widget to Nebula, please work with the project leads to get the initial contribution in. After this is done, the general process is described below

## Create an issue to announce your new widget
If you want to add a new widget to Nebula, please work with the project leads to get the initial contribution in. After this is done, the general process is described below

## Create a PR to request your code to be pulled
The team will review your widget. Before code can be included, we need an ECA (Eclipse Contributor Agreement)

### Steps
1. Create an Eclipse Account (or use your existing one)
2. Sign the ECA

Once the account has been created and the ECA is signed, we can merge your code.

### Submission Requirements

* Include the source code and additional resources (images, etc.).
* Provide one or more **plug-in projects**.
* Only include code that **you own and hold copyright for**.
* Each source file must contain the **standard EPL header**.
* Do **not** include:

  * Third-party code
  * ZIP files inside projects
* You may include:

  * Links to working products
  * Links to screenshots

---

## Provide Legal Information

If your code is to be distributed from Eclipse, you must comply with legal rules.

One requirement is the inclusion of:

* Copyright notices in source code
* Legal documents in features and plug-ins

More information is available at:

**[A Guide to the Legal Documentation for Eclipse-Based Content](https://www.eclipse.org/legal/)**

---

## Contribution Assessment

Your code will be reviewed for quality.

If issues arise, feedback will be provided via the PR.

A preliminary **Intellectual Property (IP)** check will also be performed.

After this:

1. The project lead files a new bug in **IPZilla**.
2. This bug is called a **CQ (Contribution Questionnaire)**.

### Automated Scanning Includes
* Foul language
* Religious statements
* Terroristic content
* Other sensitive material

You must also declare that you have the rights to the code.

Then:

* An Eclipse PMC member authorizes the CQ.
* The Eclipse legal team performs final triage and approval.

---

## Committer Vote

Nebula committer votes are based on **meritocracy**.

You are invited based on your contributions.

For new widget contributions, the Nebula project lead may propose you as committer once legal approval is complete.

### Voting Rules

* The vote is mostly a formality.
* You must receive:

  * **Two or more +1 votes**
  * **Zero -1 votes**

Once approved, Eclipse Webmasters provide your **committer ID**.

### Rationale

Nebula has no single shared codebase:

* Widgets are self-contained.
* Usually maintained by original contributors.

### Multiple Committers

* Initially only **one committer** is voted in.
* Additional team members must earn committer status via contributions.
* Immediate multi-committer onboarding requires filing a **new project**.

---

## Create a Contribution to the Example View

Nebula provides an **Example View** with an extension point.

You must contribute a **tab** demonstrating your widget.

All widgets must include this contribution in a **separate bundle**.

---

## Organize Your Code

You receive a dedicated slot in the Nebula Git repository.

You may also become a **sub-project**, operating semi-independently.

If not:

* You start in the **Nebula incubation area**.
* Multiple components are required for full inclusion.

### Example Structure (Oscilloscope Widget)

#### Main Widget

```
org.eclipse.nebula.widgets.oscilloscope
```

* Primary codebase
* May span multiple projects
* Follow namespace conventions

#### Example Contribution

```
org.eclipse.nebula.widgets.oscilloscope.example
```

* Example View integration
* Showcase features
* Make it visually compelling

#### Feature Project

```
org.eclipse.nebula.widgets.oscilloscope.feature
```

* Contains only the UI component
* Follow existing feature patterns

#### Snippets

```
org.eclipse.nebula.widgets.oscilloscope.snippets
```

* Short usage examples
* Mandatory

#### Tests

```
org.eclipse.nebula.widgets.oscilloscope.tests
```

* Unit tests
* Minimum **80% coverage** required

---

## Check In Your Code

With a committer account, you can commit directly.

If not, a current committer will do it for you.

Requirements:

* Use the provided **SSH Git link**.
* After check-in, the widget must be added to the build.

If needed, request help on the mailing list.

Resources:

* All you need to know about Git
* Nebula Git repository

---

## Provide Build Information

### Build & CI Overview

Nebula uses **Tycho** for builds after every commit.

Review existing `pom.xml` files and replicate their structure.

Once stable:

* Notify the mailing list
* Widget enters **incubation build**

It must remain there until **API stability**.

⚠️ Breaking the build breaks everything — monitor CI closely.

### Build Jobs

* [https://ci.eclipse.org/hudson/job/nebula.nebula/](https://ci.eclipse.org/hudson/job/nebula.nebula/)
* [https://ci.eclipse.org/hudson/job/nebula.incubation/](https://ci.eclipse.org/hudson/job/nebula.incubation/)

Committers have build configuration access.

---

## Add Your Component to the Build

### Add POMs to Your Folders

Create `pom.xml` files for:

* Plugins
* Features
* Tests

Copy from existing widgets.

#### Example POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
  http://maven.apache.org/xsd/maven-4.0.0.xsd"
  xmlns="http://maven.apache.org/POM/4.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <modelVersion>4.0.0</modelVersion>

  <parent>
    <artifactId>nebula-parent</artifactId>
    <groupId>org.eclipse.nebula</groupId>
    <version>1.0.0-SNAPSHOT</version>
    <relativePath>
      ../../../releng/org.eclipse.nebula.nebula-parent
    </relativePath>
  </parent>

  <groupId>org.eclipse.nebula</groupId>
  <artifactId>
    org.eclipse.nebula.widgets.myComponent.bundleName
  </artifactId>
  <version>0.1.0-SNAPSHOT</version>
  <packaging>
    eclipse-test-plugin | eclipse-plugin | eclipse-feature
  </packaging>

</project>
```

Only modify:

* `artifactId`
* `packaging`

---

## Contribute to Aggregation Features & Update Sites

Use Eclipse editors to avoid mistakes.

Keep the `.qualifier` version suffix.

Add:

* `.example` bundle →
  `releng/org.eclipse.nebula.incubation.examples.feature/feature.xml`

* `.feature` →
  `releng/org.eclipse.nebula.incubation.feature/feature.xml`

* `.feature` →
  `releng/org.eclipse.nebula.updatesite.incubation/category.xml`
  Category: **Nebula Individual Incubation Widgets**

---

## Contribute to Master POM

Add modules to:

```
releng/org.eclipse.nebula.nebula-incubation/pom.xml
```

Example:

```xml
<module>
  ../../widgets/myComponent/
  org.eclipse.nebula.widgets.myComponent
</module>
<module>
  ../../widgets/myComponent/
  org.eclipse.nebula.widgets.myComponent.example
</module>
<module>
  ../../widgets/myComponent/
  org.eclipse.nebula.widgets.myComponent.snippets
</module>
<module>
  ../../widgets/myComponent/
  org.eclipse.nebula.widgets.myComponent.tests
</module>
<module>
  ../../widgets/myComponent/
  org.eclipse.nebula.widgets.myComponent.feature
</module>
```

---

## Test Locally Before Committing

From:

```
releng/org.eclipse.nebula.nebula-incubation
```

Run:

```bash
mvn clean install
```

If successful, proceed with commit.

---

## Add Component to the Website

Once you are a committer:

* You can check out the website repository.
* Changes publish within **5 minutes** after check-in.

Website contribution instructions are documented separately.
