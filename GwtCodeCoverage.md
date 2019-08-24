# Coverage for GWT Client Tests

*Unfortunately, this procedure no longer works when using a Java 1.7 JDK with GWT 2.7.0+.  If you are still using an older version of GWT or an actual 1.6 JDK (as opposed to a 1.7 JDK with a 1.6 compatibility level), the instructions below may be useful to you.  Otherwise, this page is only interesting as a historical reference.*

## GWT's Support for Code Coverage

I aim for as close to 100% unit test coverage as possible.  I use the [EclEmma](http://www.eclemma.org/) plugin for Eclipse to measure code coverage, because it's easy to use and its results are easy to understand.  However, out-of-the box, EclEmma only works for normal JUnit tests, not for GWT client-side tests (tests which extend `GWTTestCase`).

If you refer to GWT's [Code Coverage](http://code.google.com/webtoolkit/doc/latest/DevGuideTestingCoverage.html) guide, you can see that GWT supports the [Emma](http://emma.sourceforge.net/) toolkit for measuring code coverage.
The Emma toolkit was the original basis for the EclEmma plugin.  However, recent versions (2.0 and greater) of EclEmma no longer use Emma.  Instead, they use a new internal coverage framework called [JaCoCo](http://www.eclemma.org/jacoco/index.html).

As a result, GWT's procedure and patch from the Code Coverage guide are basically obsolete.  From what I can tell, GWT's patch probably only works with one version of EclEmma, v1.3.2 from way back in 2008.  The Eclipse update site for EclEmma does not offer versions that old, so you can't really follow GWT's procedure any more.

