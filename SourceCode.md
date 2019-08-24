# Working with the Source Code

## Creating the Projects

Once you have finished with the procedure in [[DevelopmentEnvironment]], you're ready to work with the source code.

The source code is in a [Mercurial](http://mercurial.selenic.com/) repository provided by BitBucket. See the project home page for more information about the Mercurial repository URLs.  You really only need one Eclipse project: SantaExchange.  If you want, you can also get the [CedarCommon](https://bitbucket.org/cedarsolutions/cedar-common) code -- follow the instructions there if you are interested.

In the simplest case (with a command-line Mercurial client), you'll do something like this:

```
hg clone https://bitbucket.org/cedarsolutions/santa-exchange
```

On Windows, the easiest way to do this is from TortoiseHg.  Right click and select the **Tortoise Hg > Clone ...**  context menu.  I think it works best to clone these projects right into your Eclipse workspace folder on disk.

Once the project has been cloned, open a command prompt.  In the source directory, execute:

```
gradle eclipse
```

This will generate the proper Eclipse configuration files.  Then, execute:

```
gradle test
```

to build the code and execute the unit tests.

Finally, assuming you have Firefox installed, you can run the Cucumber acceptance tests.  The simplest thing is to let the build script install Cucumber for you:

```
gradle installCucumber
```

If you'd prefer to use a system-wide version of Cucumber instead, see the [[CucumberInstructions]]

Once you have installed Cucumber, run the acceptance tests, which will take 5-10 minutes:

```
gradle acceptancetest
```

All of the tests should pass. If a substantial portion of the tests fail, something is broken in your development environment.

Once Eclipse configuration has been generated and you have run all of the tests, open Eclipse and use **Import... > General > Existing Projects into Workspace** to import the projects into your workspace.

## Working with the Code in Eclipse

Assuming everything builds, you should be in good shape.

Inside Eclipse, the first thing you should do is run all of the unit tests.  There are two suites in each project: `UnitTestSuite` and `ClientTestSuite`.  Normally, the right-click context menu gives you sensible choices.  You'll use **Run As ... > JUnit Test** for `UnitTestSuite` and **Run As ... > GWT JUnit Test** for `ClientTestSuite`.  Sometimes, the Google Eclipse plugin gets confused, and you'll have to open up `ClientTestSuite` and right click on `GWTTestSuite` before you'll get the correct runner.

If the unit tests pass, then the application should work with no problems.

## Running the Application in Development Mode

Right-click on SantaExchange and chose **Run As... > Web Application**.  Back-end logging will go to the Console view, and client logging will go to the Development Mode view.  When the site is ready to be tested, the Development Mode view will give you a URL to click on.  That's all there is to it.  (Although you may need to increase [PermgenSpace](PermgenSpace.md).)

When the web site loads in your browser for the first time, you will be prompted to install the GWT development plugin.  You have to do this, because it's the only way development mode works.  (See [Browser Support for GWT Development Mode](BrowserDevMode) for some important caveats.)

Once you have the plugin installed and you're working with the web site, you need to log in before you can do much.  Click **Sign In with Google**.  The login screen will be stubbed.  You can enter any username that you want.  Check checkbox if you want to log in as an admin user.

## Making Changes in CedarCommon

Remember that dependent applications like SantaExchange get CedarCommon functionality via Maven, not via an Eclipse project reference.  So, if you make changes in CedarCommon that you want to show up in SantaExchange, you have to install a new version of the jar.  See the instructions on the CedarCommon wiki for more information about how this works.

## Configuring the Build

Gradle gets its configuration from properties files.  Defaults are provided for all properties inside `build.properties`, but you can override properties for your local system by creating a file called `local.properties` in the root of the each project.  You'll probably only need to override the paths to tools.  You should _not_ change `build.properties` unless you intend to check in your changes and make them permanent for everyone.

## Configuring Gradle and Maven

By default, Gradle stores its cache in `~/.gradle`, and Maven stores its local repository in `~/.m2`.  If you back up your home directory or it sits on a network drive, you may not want these big cache directories written to your home directory.  Here's how to override the location.

For gradle, use an environment variable to assign your cache directory:

```
#!bash
GRADLE_USER_HOME=c:/ken/gradle-cache
```

For Maven, create a file `~/.m2/settings.xml` and specify the path to your local repository:

```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <localRepository>c:/ken/maven-repo</localRepository>
</settings>
```

