# Code Splitting / Compiler Analysis

GWT supports a feature called Code Splitting, which is basically a way to break up your application into chunks.  The total size of your application is not changed, but the GWT runtime can be smarter about what order the code is downloaded in.  The application often appears to load and run a lot faster as a result.

The GWT document [Developer's Guide - Code Splitting](https://developers.google.com/web-toolkit/doc/latest/DevGuideCodeSplitting) explains code splitting in a little more detail.  Frameworks like Mvp4g and GWTP add their own code splitting mechanisms built on the low-level GWT mechanism, so projects which use those frameworks don't create split points using `GWT.runAsync()` as shown in the Developer's Guide.

The [Mvp4g vs GWTP](http://code.google.com/p/mvp4g/wiki/Mvp4g_vs_GWTP#Code_splitting) page has a good discussion of how Mvp4g code splitting differs from GWTP code splitting.  The basic difference is that all code splitting in Mvp4g happens by dividing the application up into sub-modules, where in GWTP specific presenters are annotated to be split out (either singly or in groups).  Here are a few more references:

  * [Mvp4g Code Splitting](http://code.google.com/p/mvp4g/wiki/MultiModules)
  * [GWTP Getting Started](http://code.google.com/p/gwt-platform/wiki/GettingStarted#Your_first_Proxy)
  * [GWTP Code Splitting](http://stackoverflow.com/questions/8652534/gwtp-code-splitting)

The GWTP mechanism is more flexible, but I find Mvp4g's mechanism easier to use and comprehend.  You're going to want to break your application into modules anyway for maintenance purposes, so it's nice that these modules automatically end up as split points when GWT compiles the application.

GWTP's code splitting mechanism also has a drawback in that it seems to be difficult to split out code which isn't directly tied to a presenter. This is admittedly is an unusual situation, but I've run into large GWTP applications where less than 10% of the total code ended up in a split even when every presenter was annotated as a split point.

If you have configured your code to use split points, you can run a compile report to see how well it has worked.  A compile report call tells you which code is within each split, and also tells you how much code is part of the initial download and how much is eligible to be downloaded later.

The [Developers Guide - Compiler Report](https://developers.google.com/web-toolkit/doc/latest/DevGuideCompileReport) document describes the compiler report in more detail.  The quick summary is that you add `-compileReport` to your GWTP compiler command-line.  This creates a new `extras` directory that contains an HTML compile report.  You can drill down in the compile report to learn more details about how your code is translated into Javascript.

The compile report works pretty well for small applications.  However, for large applications (the one example I tried with is around 350,000 SLOC) it's got some problems.  First, with a codebase that large, you need to give the compiler's JVM a full 2 GB of memory (`-Xmx2048m`).  So, it's only practical to generate the compiler report on 64-bit hardware.

Second, at a certain point, the report just breaks.  I tried to drill down to see what chain of dependencies caused a particular piece of code to be included in my initial download.  Eventually, my browser crashed.  It turns out that this happens with any browser (I tested with Chrome, Firefox 10, IE).  The embedded Javascript is recursive (or something?) and runs the browser out of memory, causing it to crash.  Apparently, the GWT guys did not consider that anyone would want to use the compiler tools on an application this large.
