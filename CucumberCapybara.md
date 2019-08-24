# Cucumber and Capybara

_See also: [Using Cucumber with Santa Exchange](CucumberInstructions)_

SantaExchange includes a functional [acceptance test suite](https://bitbucket.org/cedarsolutions/santa-exchange/src/tip/acceptance/?at=default)
implemented using [Cucumber](http://cukes.info/) and [Capybara](http://jnicklas.github.com/capybara/).  Cucumber tests are written in a business-readable domain-specific language.  Test bindings are written in [Ruby](http://www.ruby-lang.org), and then Capybara drives a browser session using [Selenium](http://seleniumhq.org/).

I've implemented a partial suite which covers only a subset of the user interface: mainly the landing pages, menu options, bookmark functionality, etc.  There are no tests that stress the real "guts" of the system, like the edit exchange functionality or the user maintenance features in the admin module.

I started down the path of writing automated acceptance tests well after Santa Exchange was feature-complete.  So, unlike the JUnit tests, these tests were written after the fact and not as part of the development process.  A client of mine was considering using Cucumber for their own GWT project.  I decided to use Santa Exchange as a test bed, to convince myself whether Cucumber and Capybara represent a viable mechanism for writing client-side acceptance tests.

I do think that the experiment was a success, especially after I integrated the [ArcBees IdHandler functionality](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/externalgwt/com/gwtplatform/idhandler/?at=default) to generate legible HTML ids on my GWT widgets (referenced in [this thread on the GWTP mailing list](http://groups.google.com/group/gwt-platform/browse_thread/thread/1e98b5251fb77578?pli=1), and also in [GWTP Issue #389](http://code.google.com/p/gwt-platform/issues/detail?id=389)).  The patch provides a new annotation and a related GWT generator that are used to add legible HTML ids onto GWT widgets.  Having a legible HTML id available makes it a lot easier to test using automated tools like Selenium.

Capybara coupled with Selenium seems to be a reliable way to control a browser and interact with a GWT application.  On the other hand, I suspect that these tests are likely to be brittle, because they depend on the GWT implementation of each widget.  For the same reason, they sometimes feel kind of ugly, because I have to work around GWT behaviors that are outside of my control.

It takes a lot of manual effort to write these tests.  I found that I needed to walk through each scenario by hand first, so I could write the feature in a legible way.  Then, I needed to capture implementation- specific details (i.e. how to find the right button, div, table row or whatever) using Firebug before I could write the test steps in Ruby using Capybara.
