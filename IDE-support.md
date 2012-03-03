At the time of this writing (March 2012) Cucumber-JVM isn't natively supported by any IDEs. This page exists primarily to help IDE vendors implement support for it. Consider it a wish-list.

## Run features and scenarios

It's currently possible to run features and scenarios from an IDE via JUnit:

```java
import cucumber.junit.Cucumber;
import org.junit.runner.RunWith;

@RunWith(Cucumber.class)
public class RunCukesTest {
}
```

This will run all Cucumber features, but if you want to run a single scenario you have to edit the Java class to add tags, line numbers or names. For example:

```java
@RunWith(Cucumber.class)
@Cucumber.Options(paths={"my/super.feature:34"})
```

or:

```java
@RunWith(Cucumber.class)
@Cucumber.Options(tags={"@hello"})
```

(Actually - this isn't fully implemented yet, but will be before 1.0 - see #160)

A better way would be to open a feature in the IDE, place the cursor on the scenario you want to run, and press a key combination to run it (CTRL-SHIFT-F10 in IDEA for example).

Not only would this not require a JUnit class - it would also render the results in the gherkin source directly (see below).

## Render results in the gherkin source

When a scenario or feature is run in an IDE, results could be displayed simply by colouring gherkin rows red (failed), green (passed), yellow (pending or undefined) or cyan (skipped). For failed scenario there will also be a stack trace, and this could be displayed when the mouse hovers the line - and/or by hitting a key combination.

## Syntax highlighting

Gherkin source highlighting would make the editing and reading experience much nicer. The [gherkin-syntax-highlighters](https://github.com/cucumber/gherkin-syntax-highlighters) project already supports many systems, but it is a must in an IDE as well.

It should choose the appropriate i18n language based on the ``

## Auto formatting

use built-in formatter. Tables.

## Go to step definition

## See usages of stepdefs

use stepdefs.json

## Code completion

use stepdefs.json

## Stack trace support

When a step fails with an exception, Cucumber-JVM will add a stack trace frame pointing to the failing gherkin step. It should be possible to click on this frame in the IDE and go to the source line.