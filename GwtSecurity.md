# GWT Security

## References

These are general references that I reviewed before implementing SantaExchange and the related common code in CedarCommon:

  * http://stackoverflow.com/questions/1382088/session-id-cookie-in-gwt-rpc
  * http://code.google.com/appengine/docs/java/config/appconfig.html#Enabling%5FSessions
  * http://stackoverflow.com/questions/3507926/gwt-storing-session-id-in-cookie-and-then-what
  * http://stackoverflow.com/questions/3357956/gwt-accessing-session-id-in-client-side
  * http://code.google.com/p/google-web-toolkit-incubator/wiki/LoginSecurityFAQ
  * http://stackoverflow.com/questions/95655/comparison-of-ways-to-maintain-state

## UI Security

In the user interface, I initially struggled to understand how to limit certain users to certain areas of the site.  I had experience with Ageci and similar frameworks (i.e. under .NET), but these frameworks rely on URL filtering.  A GWT application only has one URL.

In [Mvp4g](http://code.google.com/p/mvp4g/), the recommended approach is to create separate modules for separate areas of the site.  Then, each module can implement an EventFilter with the rules in it.  You can't rely on this kind of filter to protect your back-end services (RPCs), but it's about as good as you're going to get for code being executed in the client browser.

In the end, I implemented an abstract [`ModuleSessionEventFilter`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/client/gwt/module/ModuleSessionEventFilter.java?at=default) class that gets extended for each module (for instance [`AdminEventFilter`](https://bitbucket.org/cedarsolutions/santa-exchange/src/tip/src/com/cedarsolutions/santa/client/admin/AdminEventFilter.java?at=default) for the admin module).  This filter relies on a singleton [`ClientSession`](https://bitbucket.org/cedarsolutions/santa-exchange/src/tip/src/com/cedarsolutions/santa/shared/domain/ClientSession.java?at=default) object.

It took me a while to get it all working, but now that the frameworks are built, it's easy to add new modules and restrict them to a given role.

## RPCs in SantaExchange

In the end, I decided to use [GWT-SL](https://github.com/ggeorgovassilis/gwt-sl) to map Spring services as RPCs.  As a result, I was able use Spring security to protect my RPCs.  Spring also provides all of the session-related functionality.

I had to implement my own authentication provider to map GAE credentials into the Spring infrastructure.  All of this functionality is found in the [`com.cedarsolutions.wiring.gae.security`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/wiring/gae/security/?at=default) package.  I based it on the instructions in the article [Spring Security in Google AppEngine](http://blog.springsource.com/2010/08/02/spring-security-in-google-app-engine).

Although any Spring service can be mapped as an RPC, I have decided to treat RPCs specially.  There's a separate interface package only for RPCs, and only methods useful to clients are exposed in the interface.  This helps limit my risk.

RPCs are usually implemented as thin wrappers over other back-end DAO or service implementations.  In some cases, an RPC might directly proxy to the back-end implementation.  In other cases, the RPC's purpose is process orchestration.  RPCs do not inject other RPCs.  Back-end functionality that needs to be shared goes in the service layer.

Either entire RPC interfaces or specific RPC method calls can be protected using Spring security annotations.  Interfaces or methods annotated with `@Secured("ROLE_USER")` can only be invoked by logged-in users.  Interfaces or methods  annotated as `@Secured("ROLE_ADMIN")` can only be invoked by logged-in adminstrators.  Other methods or interfaces can be invoked without an existing session (i.e. by anyone in the world).

Some RPC methods interact with data owned by a specific user.  These methods always rely on the session to identify the user, rather than accepting credentials or other user identifiers as method arguments.  This way, one logged in user will not be able to spoof another logged in user.  Users will only be able to get at their own data.

_Note: On the client-side, I follow a somewhat unusual pattern when invoking RPCs.  See the [RPC Caller Mechanism](RPCCallerMechanism) discussion._

