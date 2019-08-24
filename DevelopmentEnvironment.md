# Development Environment

## Platform

My primary development environment is 64-bit Windows 7.  However, I periodically test in my Debian environment, and I expect the build scripts and Eclipse functionality to work more-or-less the same on Linux as on Windows.

## Browser

The production application runs in any modern browser.  However, for development purposes, I usually rely on the old-style GWT development mode, and that only works in some browsers these days.  For more information about which browser you might want to use, see [Browser Support for GWT Development Mode](BrowserDevMode).

## Java

Recent versions of the AppEngine runtime only work with Java 7. So, although the code uses compatibility level 1.6 because that's the highest version supported by GWT v2.7, you'll need a Java 7 runtime in order to run the unit tests or boot the AppEngine server for local testing.

Set `JAVA_HOME` to point at a 1.7 JVM.  Configure Eclipse so that its default JVM is a 1.7 JVM, using **Window > Preferences > Java > Installed JREs**.

## TortoiseHg

I usually use the [TortoiseHg](http://tortoisehg.bitbucket.org/) Mercurial client.  It's stable and works well.  I still want to have the Mercurial Eclipse plugin installed, because it helps manage adds, removes, refactorings, etc. However, I like the TortoiseHg checkin interface better than the one provided by the Eclipse plugin.

Although it's not strictly necessary, I suggest you configure the [Mercurial EOL Extension](https://mercurial.selenic.com/wiki/EolExtension) for your user, by adding the following lines to your user `~/.hgrc` file:

    [extensions]
    eol =

See the extension documentation for more information.

## Gradle

The SantaExchange code is managed using the [Gradle 2](http://www.gradle.org/) build system.  Download and install Gradle >= 2.5 in your development environment and make sure the `gradle` command is on your system path.

### Problems with Gradle v1.12

I initially had problems with Gradle v1.12 prior to the Gradle 2 conversion.  I got errors like this:

```
/home/pronovic> gradle --version

FAILURE: Build failed with an exception.

* What went wrong:
net.rubygrapefruit.platform.internal.jni.PosixFileFunctions.symlink(Ljava/lang/String;Ljava/lang/String;Lnet/rubygrapefruit/platform/internal/FunctionResult;)V

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output.
```

t's apparently a problem on older Linux systems.  If you have this problem, the fix is described in [this bug](http://forums.gradle.org/gradle/topics/gradle_1_12_rc_2_fails_with_unsatisfiedlinkerror_on_some_linux_versions):

```
#!bash
export GRADLE_OPTS="-Dorg.gradle.native=false"
```

Per [this bug](https://github.com/adammurdoch/native-platform/issues/6), there's apparently no need for the native features unless you're building C++.

### Gradle Path for Eclipse on Linux

If you want to be able to execute Gradle tasks from within Eclipse (i.e. from the `build.xml` Ant wrapper), you must ensure that `gradle` is on the path that is inherited by Eclipse.

On Windows, this happens automatically (once you change the path, Eclipse can use it after the next restart).

On Linux, it depends on how you start Eclipse.  If you put Gradle on the `$PATH` in your profile, interactive shells will be able to use it, and so will Eclipse if you start Eclipse from a shell.  However, if you are starting Eclipse from a menu or a desktop shortcut, Eclipse might not inherit the environment.  You can work around this by launching a script that sources the profile first:

```
#!/bin/ksh
. ~/.profile
$HOME/local/lib/eclipse/eclipse-4.2.2/eclipse
```

## Eclipse

I recommend using the most "basic" Eclipse install you can find.  This used to be called "Eclipse Classic", but that name has apparently changed with recent versions of Eclipse.  As of now, what seems to work best is to download a package from the [Eclipse Downloads](http://download.eclipse.org/eclipse/downloads/) page.  SantaExchange was originally developed using Eclipse 3.6.2, but as of mid-2015 I am using Eclipse 4.5 (Mars).

The SantaExchange project is designed to work with the Eclipse plugins documented below.  Technically, you don't need any of these, but I recommend installing all of them.  (If you don't install the Google plugin, you won't be able to run the web application or the client-side unit tests from Eclipse.)

### Problems with Ant in Eclipse Mars

When first converting to Eclipse 4.5 (Mars), I had problems running Ant scripts from Eclipse.  The error complains about jar `org.eclipse.swt.win32.win32.x86_64_3.104.0.v20150528-0211.jar` not existing.  

This turns out to be related to a [Eclipse Bug #470390](https://bugs.eclipse.org/bugs/show_bug.cgi?id=470390), scheduled to be fixed in Eclipse 4.5.1.  The problem is a space in the install path for Eclipse.  I found the solution on [StackOverflow](http://stackoverflow.com/questions/31140101/eclipse-mars-ant-task-references-missing-swt-library): 

```
mklink /D C:\Program%20Files "C:\Program Files"
```

This provides the path that the Eclipse Ant runner is looking for.

### Google Plugin for Eclipse

This is Google's official Eclipse plugin.  It provides support for developing GWT and GAE applications.

  * Project homepage: http://code.google.com/eclipse/
  * Automatic update URL (Eclipse 3.6): http://dl.google.com/eclipse/plugin/3.6
  * Automatic update URL (Eclispe 3.7): http://dl.google.com/eclipse/plugin/3.7
  * Automatic update URL (Eclipse 4.2): http://dl.google.com/eclipse/plugin/4.2
  * Automatic update URL (Eclipse 4.3): http://dl.google.com/eclipse/plugin/4.3
  * Automatic update URL (Eclipse 4.4): http://dl.google.com/eclipse/plugin/4.4

There are a number of different artifacts available via the update URL.  You need to install the plugin itself.  You should not need any of the SDKs to work with SantaExchange, because Gradle takes care of downloading the right SDK for you.

Note: as of this writing, there is no plugin URL for Eclipse 4.5 (Mars).  I have found that the plugin for Eclipse 4.4 (Luna) works with Eclipse 4.5 (Mars).  The only oddity I have noticed is an Eclipse error about formatting (maybe for error messages?) when I disconnect a browser from a running development mode server.

### Checkstyle plugin

Integrates the Checkstyle style-checker into Eclipse.

  * Project homepage: http://eclipse-cs.sourceforge.net/
  * Automatic update URL: http://eclipse-cs.sourceforge.net/update

This plugin enforces a coding style.  Violations show up as warnings alongside compile errors and other problems.  I don't allow checkins that contain any code warnings (from Checkstyle or otherwise).

### Emma plugin

Integrates the EMMA code coverage tool into Eclipse.

  * Project homepage: http://www.eclemma.org/
  * Automatic update URL: http://update.eclemma.org/

_Note that you have to use a customized version of the Emma plugin if you want code coverage for GWT client-side unit tests.  See [Coverage for GWT Client Tests](GwtCodeCoverage) for more information._

Right click on a project, package, or class and use **Coverage As > Junit Test** to run coverage for the entire project.  Once you do a coverage run, you can open files from the coverage results.   Covered lines will be highlighted in green, non-covered lines will be highlighted in red.

### AnyEdit Plugin

Plugin that enhances most of Eclipse's editors:

  * Project homepage: http://andrei.gmxhome.de/anyedit/
  * Automatic update URL: http://andrei.gmxhome.de/eclipse/

When you use the auto-update URL, you'll have to dig around until you find AnyEdit. It's in there somewhere.

I use AnyEdit to convert tab characters to spaces and to trim trailing blanks.  I have the plugin configured to do this conversion automatically whenever a file is saved.  The plugin also supports some other useful behaviors.  For instance, if you highlight a filename in a config file and choose **Open File Under Cursor**, the plugin will find the file for you and open it.

### Implementors Plugin

This plugin gives the ability to find interfaces and related implementations:

  * Project homepage: http://eclipse-tools.sourceforge.net/implementors/
  * Automatic update URL: http://eclipse-tools.sourceforge.net/updates/

It adds new right-click menu options like **Open Implementation** and **Open Interface**.

### Mercurial Eclipse Plugin

This plugin provides integration with Mercurial via the **Team** menu.  I like having it installed because it manages adds, removes, refactorings, etc.  However, I tend to use [TortoiseHg](http://tortoisehg.bitbucket.org/) for checkins because I like the interface better.

There has been a lot of churn on this project.  It has gone through a number of "owners" and several forks.  These two pages provide some explanations:

  * http://www.jroller.com/andyl/entry/how_open_is_mercurialeclipse
  * http://ekkescorner.wordpress.com/2010/02/15/dvcs-install-gitegit-and-mercurialhgeclipse/

For now, this looks like the right place to get the plugin:

  * Project homepage: http://code.google.com/a/eclipselabs.org/p/mercurialeclipse/
  * Automatic update URL: http://mercurialeclipse.eclipselabs.org.codespot.com/hg.wiki/update_site/stable

If you are using Mercurial and TortoiseHg >= 1.7 you definitely need to get this plugin and not the Intland version.
