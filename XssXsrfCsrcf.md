# XSS and CSRF/XSRF Protection

## Vulnerabilities

Since GWT applications are written in Javascript, they're vulnerable to XSS attacks (cross-site scripting) and CSRF/XSRF attacks (cross-site request forgery).  There is a pretty good write-up called [Security for GWT Applications](https://developers.google.com/web-toolkit/articles/security_for_gwt_applications) which reviews the issues.

For SantaExchange, I'm not very concerned about XSS attacks.  Since I don't use external Javascript libraries or JSON, the main vulnerability seems to be when setting `innerHTML` without validating the contents first. Apparently, most GWT widgets aren't directly vulnerable as long as you're setting values and not trying to set HTML directly.  As a result, XSS doesn't seem like it's a big problem for me.

On the other hand, CSRF/XSRF attacks do seem possible, if unlikely.  In a CSRF/XSRF scenario, a malicious attacker could trick a logged-in user into inadvertently invoking a RPC call via a session that the browser is already maintaining for them.  Since my RPC calls are atomic and accomplish a lot with a single call (i.e. delete a user or an exchange) it seems like there is a risk here that I should mitigate.

## Documentation

There's actually quite a bit of documentation out there if you search for it, although it was difficult to find consensus on the right way to deal with the problem.

Besides the GWT article (referenced above), I thought that the StackOverflow thread [GWT - Dealing with XSRF/CSRF](http://stackoverflow.com/questions/6121576/gwt-dealing-with-xsrf-csrf) was useful, as were the [CSRF Prevention](http://groups.google.com/group/gwt-sl/browse_thread/thread/ee8bc5109a98f2f5) thread on GWT-SL's mailing list and [OWASP's Cross-Site Request Forgery Prevention Cheat Sheet](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_%28CSRF%29_Prevention_Cheat_Sheet).

Otherwise, a general search for "gwt" with "xsrf" or "csrf" brings up lots of relevant links.

## Mitigating CSRF/XSRF Concerns

The guts of my solution is in [`SecuredServiceExporter`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/wiring/gwt/rpc/SecuredServiceExporter.java?at=default), which is a specialized version of the GWT-SL class that dispatches GWT RPC calls off to the appropriate Spring services.

There are two different approaches.  The first approach is a very limited check based on the permutation strong name field that GWT automatically includes in the HTTP request header.  If the permutation strong name is empty, then the request is assumed to be a CRSF/XSRF attack.  GWT-SL actually already includes support for this, but I modified the method to throw a different exception that's easier for me to deal with.  This check is better than nothing, but it's not really sufficient, since a motivated attacker could presumably just add the field to their own HTTP request.

The second approach is more sophisticated, and is based on a mechanism similar to the [`XsrfTokenServiceServlet`](http://code.google.com/p/google-web-toolkit/source/browse/tags/2.4.0/user/src/com/google/gwt/user/server/rpc/XsrfTokenServiceServlet.java) introduced with GWT 2.3.0.  Following this approach, any "protected" RPC call must be preceded by a call to my new [`XsrfTokenRpc`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/server/rpc/impl/XsrfTokenRpc.java?at=default).  The RPC call retrieves a cryptographic token that's based on the session cookie.  This token is included in the real RPC call and is validated on the server side.  By validating this token, we can block requests from "evil" sources, since any attacker will theoretically not have the means to generate a valid token.  (They can get the browser to make the request on their behalf -- that's the forgery part.  However, due to the same-origin policy, they can't read the response from the [`XsrfTokenRpc`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/server/rpc/impl/XsrfTokenRpc.java?at=default) call and they also can't generate the token on their own by reading the session cookie's value.)

To protect an RPC call, you annotate the service interface or method with `@XsrfProtect`.  However, the mechanism depends on a session being available.  Practically speaking, this means that I can only use `@XsrfProtect` on RPCs or methods that are also marked with `@Secured`.  That shouldn't present a problem, since in the context of a CSRF/XSRF attack, I'm only worried about services that can actually accomplish something useful, and I already secure all of those services anyway.

The implementation in  [`SecuredServiceExporter`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/wiring/gwt/rpc/SecuredServiceExporter.java?at=default) has been backported from the [`XsrfProtectedServiceServle`t](http://code.google.com/p/google-web-toolkit/source/browse/tags/2.4.0/user/src/com/google/gwt/user/server/rpc/XsrfProtectedServiceServlet.java) in GWT 2.4.0.  There's no opportunity to inherit from that class while still using GWT-SL.  However, since the `GWTRPCServiceExporter` and  [`XsrfProtectedServiceServlet`](http://code.google.com/p/google-web-toolkit/source/browse/tags/2.4.0/user/src/com/google/gwt/user/server/rpc/XsrfProtectedServiceServlet.java) both extend the same class, the code can be pulled out of  [`XsrfProtectedServiceServlet`](http://code.google.com/p/google-web-toolkit/source/browse/tags/2.4.0/user/src/com/google/gwt/user/server/rpc/XsrfProtectedServiceServlet.java) and implemented in  [`SecuredServiceExporter`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/wiring/gwt/rpc/SecuredServiceExporter.java?at=default).  I followed the basic outline from  [`XsrfProtectedServiceServlet`](http://code.google.com/p/google-web-toolkit/source/browse/tags/2.4.0/user/src/com/google/gwt/user/server/rpc/XsrfProtectedServiceServlet.java), and then made several adjustments so that `RpcTokenException` would get thrown back to the RPC caller in a legible way.

I chose to implement my own RPC rather than using GWT's servlet because it simplifies things for me.  Because I'm using my standard RPC mechanism, all of the important configuration ends up in the Spring `rpc-servlet.xml` file rather than being scattered around in various other places like `web.xml` and the `.gwt.xml` file.

Besides that, I also wanted to flexibility to swap out the mechanism that's used to generate the token, and the GWT code isn't really flexible enough to allow that.  The way I have this wired up ([`XsrfTokenRpc`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/server/rpc/impl/XsrfTokenRpc.java?at=default) invoking a Spring-injected token generator, currently [`GwtCookieXsrfTokenService`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/server/service/impl/GwtCookieXsrfTokenService.java?at=default)), I could eventually implement a different mechanism if I decide it's warranted -- for instance, maybe a random token with a timeout.

## Client-side Changes

The main annoyance with this mechanism is that protected RPC calls now get a lot more complicated: every call turns into two calls (one to get the token, one for the actual RPC call).  I really don't want to propagate this knowledge out to all of the RPC clients -- they shouldn't need to know those sorts of details.

My initial implementation used hand-built proxies.  I created a proxy for each RPC interface and then changed all of the RPC clients to invoke the proxy instead of using the asynchronous interface directly.  This worked, but I didn't like it -- there was too much boilerplate code, and the RPC clients still needed to know that a given service was protected (unless I wanted to write useless proxies for unprotected RPCs just to get symmetry).

In the end, I came up with a way to customize GWT's existing mechanism to generate RPC proxies.  This is the same mechanism that magically gives you back an asynchronous implementation when you ask for a synchronous one:

```
#!java
    IAdminRpcAsync adminRpc = GWT.create(IAdminRpc.class);
```

My customized process starts by configuring a new generator ([`XsrfRpcProxyGenerator`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/wiring/gwt/rpc/XsrfRpcProxyGenerator.java?at=default)).  This generator gets invoked to handle any class that extends `com.google.gwt.user.client.rpc.RemoteService`,  just like the standard `ServiceInterfaceProxyGenerator` class that it's based on.

When a given `RemoteService` interface is passed to the generator, I invoke a customized proxy creator class ([`XsrfRpcProxyCreator`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/wiring/gwt/rpc/XsrfRpcProxyCreator.java?at=default)).  This is where all of the code generation lives.  If the RPC method call is protected, then I generate custom code based on a new class ([`XsrfRpcProxy`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/client/gwt/rpc/proxy/XsrfRpcProxy.java?at=default)).  Otherwise, I fall back on the original GWT implementation.

From what I can see, this follows a pretty typical generator pattern.  The only unusual part to it is the way I interact with the existing [`ProxyCreator`](http://code.google.com/p/google-web-toolkit/source/browse/tags/2.4.0/user/src/com/google/gwt/user/rebind/rpc/ProxyCreator.java) class.  To future-proof the implementation as much as possible, I wanted to use the original code to generate the "real" proxy method.  However, `ProxyCreator` wasn't written in a way that makes it easy to extend.  So, I had to jump through some hoops to get at the generated code in a usable way.
