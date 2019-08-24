# Coverage for GWT Client Tests

*Unfortunately, this procedure no longer works when using a Java 1.7 JDK with GWT 2.7.0+.  If you are still using an older version of GWT or an actual 1.6 JDK (as opposed to a 1.7 JDK with a 1.6 compatibility level), the instructions below may be useful to you.  Otherwise, this page is only interesting as a historical reference.*

## GWT's Support for Code Coverage

I aim for as close to 100% unit test coverage as possible.  I use the [EclEmma](http://www.eclemma.org/) plugin for Eclipse to measure code coverage, because it's easy to use and its results are easy to understand.  However, out-of-the box, EclEmma only works for normal JUnit tests, not for GWT client-side tests (tests which extend `GWTTestCase`).

If you refer to GWT's [Code Coverage](http://code.google.com/webtoolkit/doc/latest/DevGuideTestingCoverage.html) guide, you can see that GWT supports the [Emma](http://emma.sourceforge.net/) toolkit for measuring code coverage.
The Emma toolkit was the original basis for the EclEmma plugin.  However, recent versions (2.0 and greater) of EclEmma no longer use Emma.  Instead, they use a new internal coverage framework called [JaCoCo](http://www.eclemma.org/jacoco/index.html).

As a result, GWT's procedure and patch from the Code Coverage guide are basically obsolete.  From what I can tell, GWT's patch probably only works with one version of EclEmma, v1.3.2 from way back in 2008.  The Eclipse update site for EclEmma does not offer versions that old, so you can't really follow GWT's procedure any more.

## Installing a Patched EclEmma Plugin for Eclipse

Based on GWT's procedure, I have created a [zip file](https://bitbucket.org/cedarsolutions/santa-exchange/downloads/eclemma-1.3.2-gwt.zip)  that can be used to install a properly-patched version of EclEmma v1.3.2 (originally downloaded from [SourceForge](http://sourceforge.net/projects/eclemma/files/01_EclEmma_Releases/1.3.2/)).

To install this plugin, first unzip the file to create the `eclemma-1.3.2-gwt` folder.  Then, in Eclipse, use **Help > Install New Software**.  Click **Add**, then click **Local** and find the `eclemma-1.3.2-gwt` folder.  Uncheck the **Group Items by Category** checkbox, and you should see an item _EclEmma Java Code Coverage (Patched for GWT)_.  Select this item and proceed through the rest of the wizard.

## Measuring Code Coverage for Client Tests

Before you can measure system-wide code coverage, there is some setup that you need to do.

First, make sure that your `src` and `test` folders have different output folders (via **Properties > Java Build Path > Source**).

Next, create yourself two test suite classes, one for normal unit tests and one for GWT client-side tests.  Normally, I would recommend using **Run As > JUnit Test** at the package or source folder level rather than creating explicit suite classes. However, I haven't had any luck making that work well for GWT projects.

My test suite for standard unit tests is called [`UnitTestSuite`](https://bitbucket.org/cedarsolutions/santa-exchange/src/tip/suites/suites/UnitTestSuite.java?at=default). I used [ClasspathSuite](https://github.com/takari/takari-cpsuite) to dynamically generate the suite contents.

My test suite for GWT client tests is [`ClientTestSuite`](https://bitbucket.org/cedarsolutions/santa-exchange/src/tip/suites/suites/ClientTestSuite.java?at=default).  This class extends the standard `GWTTestSuite` class.  However, I simplified the suite creation process by using `DirectorySuiteBuilder` from the  [JUnit Addons](http://sourceforge.net/projects/junit-addons/) project.

To get coverage for your standard unit tests, right-click your on unit test suite class and choose **Coverage As > JUnit Test**.  Let the test suite run.  It will probably double-count tests, but you can ignore that for the time being.

Once the suite has finished running, right-click on the unit test suite class again and choose **Coverage Configurations**.  In the **Coverage** tab, uncheck all folders except your `src` folder.

Now that things are configured properly, click **Apply**, then click **Coverage**.  This time, when the suite runs, you should get the correct number of tests and the coverage analysis should show only your `src` folder.

To get coverage for your GWT client-side test cases, right-click on your client test suite class and choose **Coverage As > JUnit Test**.  The first time the suite runs, all of the tests will fail.  This is expected.

Once the suite has finished running, right-click on the client test suite class again and choose **Coverage Configurations**.  In the **Arguments** tab, place the following in the **VM Arguments** box:

```
    -Dgwt.args="-war www-test"
```

This option tells GWT to generate a `www-test` folder for the compiled code, rather than trying to re-use (or generate) the `war` directory.  The standard GWT test runner does this automatically, but we have to be explicit about it here.

Next, in the **Coverage** tab, uncheck all folders except `src`.  Then, in the **Classpath** tab, click on **User Entries**, then click **Advanced**.  Select the **Add Folders** radio button and click OK.  Then, add your `src` and `test` folders to the classpath.

Now that things are configured properly, click **Apply**, then click **Coverage**.  This time, when the suite runs, all of the tests should pass.

At this point, you'll have two separate coverage reports shown in the **Coverage** view, one for each suite.  Click the **Merge Sessions** icon in the **Coverage** view, and EclEmma will merge the two coverage reports into a single report.  This will tell you about the overall coverage for both kinds of tests.

Once you get this all set up for the first time, it will continue to work in the future unless you remove the run configurations in Eclipse.

_See also: GWT's [Testing](http://code.google.com/webtoolkit/doc/1.6/DevGuideTesting.html) and [JUnit Testing](http://code.google.com/webtoolkit/doc/latest/DevGuideTesting.html) guides._


## Intermittent Failures

At one point, I was seeing intermittent problems with **Coverage > As** when using this version of Emma on some development environments.  I would get an error like:

```
An internal error occurred during: "Launching UnitTestSuite".
java.lang.ExceptionInInitializerError
```

or sometimes:

```
Could not initialize class com.vladium.logging.Logger
```

This appeared to be a long-standing problem for some people (I found references [here](http://sourceforge.net/p/eclemma/discussion/614870/thread/c9c37c59), [here](http://sourceforge.net/p/eclemma/bugs/10/?page=1), [here](http://devnet.jetbrains.com/thread/269615), and [here](http://devnet.jetbrains.com/thread/270199)).  The problem is apparently that `stdout` is not available like something expects.

In my case, I eventually discovered that this was related to the Groovy plugin for Eclipse that I had installed in some of my development environments but not others.  The problem went away when I uninstalled the plugin.

If the root cause is different on your system, there is one simple (if annoying) workaround: simply edit your `eclipse.ini` file and use a `java.exe` interpreter rather than `javaw.exe`.

## Issues with Java 1.7 Compliance Level

If you use this plugin with Java 7 and a compliance level of 1.7, you'll probably have to add some extra JVM arguments before coverage will work.  I got this exception in Eclipse 4.2.2 with Java 1.7.0\_21:

```
java.lang.ClassFormatError: Illegal local variable table length 5 in method com.cedarsolutions.santa.client.junit.StubbedClientTestCase.<init>()V
   at java.lang.Class.forName0(Native Method)
   at java.lang.Class.forName(Class.java:188)
   ...
```

Fortunately, there's a workaround.  On the **Arguments** tab, place the following in the **JVM Arguments** box:

```
    -XX:-UseSplitVerifier
```

GWT doesn't really support a compliance level of 1.7 as of this writing, so this probably doesn't matter to most people -- but I wanted to document it to avoid confusion.

