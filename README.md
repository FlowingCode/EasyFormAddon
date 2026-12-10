[![Published on Vaadin Directory](https://img.shields.io/badge/Vaadin%20Directory-published-00b4f0.svg)](https://vaadin.com/directory/component/easy-form-add-on)
[![Stars on vaadin.com/directory](https://img.shields.io/vaadin-directory/star/easy-form-add-on.svg)](https://vaadin.com/directory/component/easy-form-add-on)
[![Build Status](https://github.com/FlowingCode/EasyFormAddon/actions/workflows/maven.yml/badge.svg)](https://github.com/FlowingCode/EasyFormAddon/actions/workflows/maven.yml)
[![Maven Central](https://img.shields.io/maven-central/v/com.flowingcode.vaadin.addons/easy-form-addon)](https://mvnrepository.com/artifact/com.flowingcode.vaadin.addons/easy-form-addon)
[![Javadoc](https://img.shields.io/badge/javadoc-00b4f0)](https://javadoc.flowingcode.com/artifact/com.flowingcode.vaadin.addons/easy-form-addon)

# Easy Form Add-on

Vaadin Flow component that automatically generates a fully functional form from a Java POJO definition, using reflection and Bean Validation (JSR-380) annotations. All customization is programmatic through a fluent Java API — the POJO stays clean.

## Features

* Automatic field discovery from POJO properties (getter/setter conventions)
* Type-to-component mapping with sensible Vaadin defaults, overridable globally, per form, or per property
* Automatic data binding and Bean Validation (`@NotNull`, `@Size`, `@Email`, `@Min`, `@Max`, ...)
* Fluent per-field API: labels, placeholders, helper texts, validators, converters, custom components
* Field states: visible, read-only, or hidden
* Configurable save/cancel button bar with support for extra buttons and components, aligned at the start or the end
* Responsive multi-column layout with per-field column spanning

## Online demo

[Online demo here](http://addonsv24.flowingcode.com/easy-form)

## Download release

[Available in Vaadin Directory](https://vaadin.com/directory/component/easy-form-add-on)

### Maven install

Add the following dependencies in your pom.xml file:

```xml
<dependency>
   <groupId>com.flowingcode.vaadin.addons</groupId>
   <artifactId>easy-form-addon</artifactId>
   <version>X.Y.Z</version>
</dependency>
```
<!-- the above dependency should be updated with latest released version information -->

Release versions are available from Maven Central repository. SNAPSHOT versions are published to [GitHub Packages](https://github.com/FlowingCode/EasyFormAddon/packages) (`https://maven.pkg.github.com/FlowingCode/EasyFormAddon`), which requires authenticating with a GitHub token that has the `read:packages` scope.

## Building and running demo

- git clone repository
- mvn clean install jetty:run

To see the demo, navigate to http://localhost:8080/

## Release notes

See [here](https://github.com/FlowingCode/EasyFormAddon/releases)

## Issue tracking

The issues for this add-on are tracked on its github.com page. All bug reports and feature requests are appreciated. 

## Contributions

Contributions are welcome. There are two primary ways you can contribute: by reporting issues or by submitting code changes through pull requests. To ensure a smooth and effective process for everyone, please follow the guidelines below for the type of contribution you are making.

#### 1. Reporting Bugs and Requesting Features

Creating an issue is a highly valuable contribution. If you've found a bug or have an idea for a new feature, this is the place to start.

* Before creating an issue, please check the existing issues to see if your topic is already being discussed.
* If not, create a new issue, choosing the right option: "Bug Report" or "Feature Request". Try to keep the scope minimal but as detailed as possible.

> **A Note on Bug Reports**
> 
> Please complete all the requested fields to the best of your ability. Each piece of information, like the environment versions and a clear description, helps us understand the context of the issue.
> 
> While all details are important, the **[minimal, reproducible example](https://stackoverflow.com/help/minimal-reproducible-example)** is the most critical part of your report. It's essential because it removes ambiguity and allows our team to observe the problem firsthand, exactly as you are experiencing it.

#### 2. Contributing Code via Pull Requests

As a first step, please refer to our [Development Conventions](https://github.com/FlowingCode/DevelopmentConventions) page to find information about Conventional Commits & Code Style requirements.

Then, follow these steps for creating a contribution:
 
- Fork this project.
- Create an issue to this project about the contribution (bug or feature) if there is no such issue about it already. Try to keep the scope minimal.
- Develop and test the fix or functionality carefully. Only include minimum amount of code needed to fix the issue.
- For commit message, use [Conventional Commits](https://github.com/FlowingCode/DevelopmentConventions/blob/main/conventional-commits.md) to describe your change.
- Send a pull request for the original project.
- Comment on the original issue that you have implemented a fix for it.

## License & Author

This add-on is distributed under Apache License 2.0. For license terms, see LICENSE.txt.

Easy Form Add-on is written by Flowing Code S.A.

# Developer Guide

## Getting started

```java
// Minimal usage — three lines to a working form
EasyForm<Person> form = new EasyForm<>(Person.class);
form.setSaveAction(person -> personService.save(person));
add(form);
```

Customization is done through a fluent API:

```java
EasyForm<Person> form = new EasyForm<>(Person.class);

// Field order (unlisted fields follow, in declaration order)
form.setFieldOrder("firstName", "lastName", "email", "birthDate");

// Field selection (everything not listed is excluded from the layout and the binding)
form.setVisibleFields("firstName", "lastName", "email", "birthDate");

// Or per field
form.configureField("internalCode").excluded();

// Field-level customization (configureField returns the wrapper, field the component)
form.configureField("email").withLabel("Email Address").asRequired("Email is required");
form.configureField("notes").withComponent(new TextArea()).withColSpan(2);

// Events — enable a save button only while the form is valid and dirty
form.addStatusChangeListener(event ->
    form.getSaveButton().setEnabled(!event.hasValidationErrors() && event.getBinder().hasChanges()));

// Layout
form.setResponsiveSteps(new ResponsiveStep("0", 1), new ResponsiveStep("600px", 2));

// Button bar
form.setSaveAction(person -> personService.save(person));
form.setCancelAction(() -> navigateBack());
form.addButton("Reset", event -> form.reset());
form.addToButtonBarEnd(new Button("Help", event -> showHelp())); // any component, at the right
// or, with nothing at the end, put save and cancel at the right
form.setButtonBarJustifyContentMode(JustifyContentMode.END);

// Pre-populate for editing
form.setBean(existingPerson);
```

## Special configuration when using Spring

By default, Vaadin Flow only includes `com/vaadin/flow/component` to be always scanned for UI components and views. For this reason, the add-on might need to be allowed in order to display correctly. 

To do so, just add `com.flowingcode` to the `vaadin.allowed-packages` property in `src/main/resources/application.properties`, like:

```
vaadin.allowed-packages = com.vaadin,org.vaadin,dev.hilla,com.flowingcode
```
 
More information on Spring scanning configuration [here](https://vaadin.com/docs/latest/integrations/spring/configuration/#configure-the-scanning-of-packages).
