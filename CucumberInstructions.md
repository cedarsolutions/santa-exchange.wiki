# Using Cucumber with Santa Exchange

_See also: [Cucumber and Capybara](CucumberCapybara)_

## What is Cucumber?

I use [Cucumber](http://cukes.info/) to write functional acceptance tests for SantaExchange.

It's probably best to think of the acceptance test suite as a smoke test.  Although the acceptance test suite doesn't cover the entire application, it's still a useful double-check to make sure you haven't broken anything major.  Since these tests are run directly in Firefox, the acceptance test suite is a true test of how the application behaves when compiled into Javascript.

It turns out to be fairly difficult to write good functional tests for GWT applications.  The tests end up tightly coupled to the GWT implementation, because in order to test the interface you need to know how GWT constructs a particular widget.  They're also somewhat timing-dependent, and test tools like Capybara and Selenium don't always cope well with the GWT rendering model.

Usually, all of the acceptance tests pass.  Occasionally, one or two tests fail, often because some page element didn't become visible as fast as the test framework expected it to be (or something like that).  The two-stage process used by the Gradle script re-runs failed tests.  Gradle only reports an error if a test fails both times, so intermittent failures usually go away on their own.  

If not, you may be able to fix the problem by increasing the default AJAX wait time in `local.properties`:

```
config_defaultAjaxWaitTime=5  
```

On relatively modern hardware, the 5-second wait time is usually adequate, but I have an old 32-bit laptop that needs 8-10 seconds instead.

If one or two tests fail, I wouldn't worry about it too much.  If lots of tests fail, you've probably got something misconfigured in your development environment.

## Running the Tests

The Cucumber tests are always run from the Gradle build script.  All of the Gradle tasks are also available via the `build.xml` Ant script, so you can execute them from Eclipse.  The tasks that need information from you will pop up a little GUI window to capture that information.

If you want to rebuild the entire application and run the entire suite, use:

```
gradle acceptancetest
```

You also have some finer-grained options that don't automatically do a build:

  * `runCucumber` runs all of the Cucumber tests
  * `runCucumberByFeature` runs all of the tests in a `.feature` file, relative to the `acceptance/cucumber` directory
  * `runCucumberByName` runs all features whose name matches a substring

When you run `runCucumberByFeature` or `runCucumberByName`, the build script will prompt you to enter the information it needs.

Remember, before you run any of these tasks, you need to build the application and boot the server:

```
gradle buildApplication
gradle startDevmode
```

When you're done, you need to stop the server:

```
gradle stopDevmode
```

If you make changes to the application, you need to rebuild it.  If you only make changes to Cucumber scripts, you do not.

Starting up devmode clears the underlying AppEngine database.  If you want to wipe the database out before running your tests, you can reboot the server, i.e.

```
gradle rebootDevmode runCucumberByFeature
```


## Installing Cucumber

The easiest way to install Cucumber for use with this project is to use the install process that's provided by the build script:

```
gradle installCucumber
```

This will install a standalone version of [JRuby](http://jruby.org/) in your workspace and will configure it to include all of the gems required to run Cucumber.

Alternately, you can use a system-wide Ruby installation and tell the build script how to use it.  First, install Ruby either through an installer program or via your operating system (i.e. `apt-get`).  Then, install the following Ruby gems:

```
gem install selenium-webdriver
gem install rspec -v 2.14.1
gem install capybara -v 2.1.0
gem install cucumber -v 1.3.8
```

I recommend these specific versions because they are the versions I test with.  Sometimes, getting the latest version can cause problems: for instance, I accidentally upgraded from Capybara 1.x to 2.x and broke most of my tests.

Once all of the gems are installed, edit `local.properties` and add a configuration option.  On Windows, it would normally be something like:

```
config_rubyInstallDir=c:/Ruby193
```

On Linux with `/usr/bin/ruby`, use:

```
config_rubyInstallDir=/usr
```

Then, verify the Cucumber install:

```
gradle verifyCucumber
```

If it doesn't report any errors, you're good to go.
