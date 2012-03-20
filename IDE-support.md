At the time of this writing (March 2012) Cucumber-JVM isn't natively supported by any IDEs. This page exists primarily to help IDE vendors implement support for it. Consider it a wish-list.

A lot of these features are already implemented in the excellent [RubyMine](http://www.jetbrains.com/ruby/features/ruby_unit_testing.html#Cucumber), but this focuses on Ruby only. We want these great features for Cucumber-JVM - in IntelliJ IDEA and Eclipse!

## Running Feature files directly with Eclipse:
 
###1: Right click on the feature file and select "Debug As" or "Run As"

Create a new "Java Application" execution.
  
###2: Under the "Main" tab....  

**2.1**  It should have your Project name in the "Project:" field.... ***TODO: test replacing with a system prop for the currently selected files project****
**2.2**  Enter "cucumber.cli.Main" without quotes for the "Main class" field..

###3: Under the tab for "Arguments"

**3.1**  For "Program Arguments", enter...

    ${selected_resource_loc}
    --glue com.your.glue.location
    --format gherkin.formatter.PrettyFormatter

I hacked the Pretty Formatter to be monochromatic, to work with Eclipse's Console.  Extended it and change the constructor... done, until a better solution is developed.
 
For linux/unix/mac people: http://stackoverflow.com/questions/6286701/an-eclipse-console-view-that-respects-ansi-color-codes

This will allow any selected feature file to be run, and ensure useful logging is sent to the IDE's console.

**3.2** Under "VM Arguments..."

    -ea
    
if you want to pass in system parameters, do so here: 

    -DtargetAppType=MobileWebApp

This will turn on java assert() statements, which is need to allow the Then steps to throw assertion exceptions if the code a test is testing is broken.

STEPS 1 - 3 will be saved so you will not have to repeat them again.

###4. Click the "Run" or "Debug" button.


##Running Feature files directly with IDEA

###There are two possible ways to run the application in IDEA

1. One is running the selected feature file via an "external tool", that tool happens to be java... more in a second.
2. The other way is run the the test as via a main method with run/debug as application functionality.

###The trade offs:

* When running an external tool you can not (easily) debug the test.
* When running as a java main method you will have to type in the feature file name... very annoying.

**Recommendation:** run as an external tool when running tests, and debug as a main method application as your about to go through a very annoying process anyway.

####Configuring External tool execution in IDEA:

1. Open "Settings"
2. Under "External Tools" menu
3. Click "add"
4. On the "Edit Tool" enter the following values with out quotes for each field
    * **Name:**  "Run"
    * **Group:** "Cucumber"
    * **Description:** "Cucumber"
    * **Program:**  "$JDKPath$/bin/java"  (reverse the slashes on windows, maybe leave quotes if spaces in path)
    * **Parameters:** "-cp $Classpath$:$OutputPath$ cucumber.cli.Main $FilePath$ --glue your.glue.path --format gherkin.formatter.PrettyFormatter" (replace : with ; on windows and add "" around $Classpath$:$OutputPath$)
    * **Working Directory:** "$ModuleFileDir$/target" (reverse the slash on windows)
5. Press Save

	Now you can right click on any *.feature file and click on the "Cucumber" -> "Run" menu and you will run that test.

 
####Configuring Application run in IDEA:

1. Under the "Run" menu select "Edit Configuration..."
2. On the "Run/Debug Window"
3. Cick the "+" button and select "Application"
4. For the following field the the values without quotes
    * **Name:** "Cucumber"
    * **Main method:** "cucumber.cli.Main"
    * **VM Options:** "-ea"
    * **Program Arguments:** "$FilePath$ --glue com.your.gluecode.path --format gherkin.formatter.PrettyFormatter"
    * **Working Directory:** "$MODULE_DIR$/target/" (reverse the slashes on windows)
    * **Use classpath of Module:** Make sure your module is selected...

You may also pass system properties in the VM Arguements section with -D parameters like -DtargetAppType=MobileWebApp
   
#####The problem with this approach:  
You will have to replace the $FilePath$ with the actual full path of your feature file.

Then you will be able to debug the test.
   
If you are using IntelliJ IDEA, consider voting for [IDEA-81672](http://youtrack.jetbrains.com/issue/IDEA-81672).

## Run features and scenarios with JUnit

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

(Actually - this isn't fully implemented yet, but will be before 1.0 - see [#160](https://github.com/cucumber/cucumber-jvm/issues/160))

A better way would be to open a feature in the IDE, place the cursor on the scenario you want to run, and press a key combination to run it (`CTRL-SHIFT-F10` in IDEA for example).

Not only would this not require a JUnit class - it would also render the results in the gherkin source directly (see below).

## Better JUnit support

Even if an IDE has native support for running a feature/scenario with a keystroke, it is still practical to have a single JUnit class to run everything. When all scenarios are run and displayed in the JUnit result tree, it should be possible to rerun the failing ones (or perhaps just one of them) by clicking on the failed scenario and choose "run again".

## Render results in the gherkin source

When a scenario or feature is run in an IDE, results could be displayed simply by colouring gherkin rows red (failed), green (passed), yellow (pending or undefined) or cyan (skipped). For failed steps there will also be a stack trace, and this could be displayed when the mouse hovers the line - and/or by hitting a keystroke.

## Syntax highlighting

Gherkin source highlighting would make the editing and reading experience much nicer. The [gherkin-syntax-highlighters](https://github.com/cucumber/gherkin-syntax-highlighters) project already supports many systems, but it is a must in an IDE as well.

It should choose the appropriate i18n language based on the `#language` header if present. For example, `#language: fr` should highlight French Gherkin keywords. Numbers and quoted strings should probably be highlighted too.

## Auto formatting

The [gherkin](https://github.com/cucumber/gherkin) project has a `PrettyFormatter` class that is used for printing results to the console, but it can also be used in an IDE to format the source. It even formats tables, aligning all columns.

## Go to step definition

Just like you can go to a method definition in Java, you should be able to go to a step definition from a Gherkin step (`CTRL-B` in IDEA).

## See usages of stepdefs

Just like you can find usages of a method in Java, you should be able to find (Gherkin step) usages of a step definition. Cucumber-JVM already has the ability to create a "database" of steps, step definitions and their usages. See [this example](https://github.com/cucumber/cucumber-jvm/blob/master/picocontainer/src/test/resources/.cucumber/stepdefs.json).

This can be used as the basis for such a feature.

## Don't mark step definitions as "unused"

A method that isn't explicitly called from anywhere turns up gray in most IDEs. The exception is JUnit test methods, which the IDE understands are "special" since they are called by reflection by JUnit. Step definitions should be treated the same way.

## Create snippets

If a Gherkin step is undefined (no matching step definition), it should be possible to create a step definition with a keystroke (`ALT-ENTER` in IDEA). This should use Cucumber-JVM's [internal](https://github.com/cucumber/cucumber-jvm/tree/master/core/src/main/java/cucumber/runtime/snippets) [utilities](https://github.com/cucumber/cucumber-jvm/blob/master/java/src/main/java/cucumber/runtime/java/JavaSnippet.java) for creating the source snippet, and ask the user in what file it should be placed.

What [Backend](https://github.com/cucumber/cucumber-jvm/blob/master/core/src/main/java/cucumber/runtime/Backend.java) implementation is on the `CLASSPATH` can be used to determine the appropriate programming language for the step definition snippet.

## Code completion

When a user edits a gherkin scenario, writing a step should pop up a code completion widget based on the available step definitions (`CTRL-SPACE` in IDEA). Selecting one should fill it in, and the Capture groups should be tabbable, just like they are when doing the same for java methods and their arguments.

## Stack trace support

When a step fails with an exception, Cucumber-JVM will add a stack trace frame pointing to the failing gherkin step. It should be possible to click on this frame in the IDE and go to the source line.