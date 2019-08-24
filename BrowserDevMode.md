# Browser Support for GWT Development Mode

## What is Development Mode?
The GWT Developer Plugin is a browser component that talks to the Jetty application server in Eclipse, using the "code server" port.  The plugin proxies requests to the code server, then the code server compiles some code and sends it back to the plugin, which then renders it.  Collectively, this is often called "development mode".

The GWT Developer Plugin is the reason that you don't have to recompile the entire site every time you want to test from Eclipse.  It's what enables fast turnaround times in the development cycle.  It also facilitates integrated debugging between the browser and Eclipse, i.e. the ability to step through client code.

## The Problem
As of Firefox 27 (in early 2014), the GWT Developer Plugin no longer works in Firefox.  Chrome also removed support for the plugin in September 2014.  So, as of late 2014, the only "current” browser in which the plugin will work is Internet Explorer.

The reason the plugin no longer works in Firefox is that the Firefox C++ binary interface changed, removing certain features the plugin requires.  Per this [Google Groups posting](https://groups.google.com/forum/#!topic/google-web-toolkit/QSEjbhhHB4g), those features will not be put back.

In Chrome, all plugins which use the NPAPI plugin architecture were "unpublished" in September 2014, and Google intends to remove the related interfaces from the browser.  See [this bug](https://code.google.com/p/google-web-toolkit/issues/detail?id=7778) for a discussion.  You can also see [these](https://docs.google.com/a/google.com/presentation/d/1DTWZ_06dQsTPhinIwzHSdoPMndRr92wpZoZWicK97YQ/edit?pli=1#slide=id.g29754e903_00)
[slides](https://docs.google.com/a/google.com/presentation/d/1DTWZ_06dQsTPhinIwzHSdoPMndRr92wpZoZWicK97YQ/edit?pli=1#slide=id.g29754e903_036).

## The Workarounds

### Super Dev Mode

Theoretically, the workaround is to use [Super Dev Mode](http://www.gwtproject.org/articles/superdevmode.html), the new development mode replacement that appeared around the time of GWT 2.5.  I personally consider Super Dev Mode a poor replacement for the legacy development mode using the browser plugin, because I rely heavily on debugging integration with Eclipse, and support for this style of debugging is poor in Super Dev Mode.  Super Dev Mode also doesn't support Java web applications within a war file.

### Use Firefox 24 ESR

If you want to use legacy development mode, the best workaround is to use the Firefox 24 ESR branch, the last branch that will support the plugin.

Firefox 24 ESR is out-of-date and no longer receives security updates. So, I would not recommend using it as the only browser on your system. On Windows, I suggest keeping an up-to-date Firefox as your system Firefox, and then use [Portable Firefox 24.7.0 ESR](http://sourceforge.net/projects/portableapps/files/Mozilla%20Firefox%2C%20Portable%20Ed./Mozilla%20Firefox%20ESR%2C%20Portable%20Edition%2024.7.0/) for your testing with Eclipse.   On Linux, just install a separate instance of [Firefox 24.8.1 ESR](http://ftp.mozilla.org/pub/mozilla.org/firefox/releases/24.8.1esr/) in another location like `/usr/local`. See this [discussion](http://forums.mozillazine.org/viewtopic.php?f=23&t=2821799) at MozillaZine for information about how to run multiple versions of Firefox on your system.

Don't forget to configure Portable Firefox after you install it.  Once it's installed, go to the `Other\Source` directory and find the `FirefoxPortable.ini` file.  Copy that file next to `FirefoxPortable.exe`.  Then, edit the file and set:

```
AllowMultipleInstances=true
```

Otherwise, you won't be able to have Portable Firefox open at the same time as any other Firefox version on your computer.

Once you have Firefox 24 ESR installed, then you have to tell Eclipse to use it.  Start your application with **Run As > Web Application**.  When the **Development Mode** tab shows you a start URL, right click and choose **Open With > Add a Browser**.  Add a new browser called "Firefox 24 ESR" and provide the path to the Firefox you installed above.

The first time you use the new browser with a GWT application, you'll need to install the GWT Developer Plugin, and possibly restart the browser manually.

After that, Eclipse _should_ use Firefox 24 ESR as the default.  I've sometimes seen flaky behavior where the new browser disappears from the list.  Usually, I can fix this by adding Firefox 24 ESR in **Window > Preferences > General > Web Browser**.

I recommend installing a few other Firefox plugins, such as [The Addon Bar](https://addons.mozilla.org/en-US/firefox/addon/the-addon-bar), [Empty Cache Button](https://addons.mozilla.org/en-us/firefox/addon/empty-cache-button/), [Firesizer](https://addons.mozilla.org/en-US/firefox/addon/firesizer/), and [Firebug](http://www.getfirebug.com).
