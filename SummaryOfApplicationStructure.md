# Summary of Application Structure

All in all, this application looks a lot like the last .NET application I wrote using the same design pattern.

The SantaExchange UI is implemented using the Model-View-Presenter (Passive View) design pattern via the Mvp4g framework.  It's mostly built using CSS and not the "whole screen" GWT layout widgets, because the whole screen layout widgets make it difficult to create a page template system (certain widgets can't be nested within other widgets).  

In Passive View, all UI orchestration happens in the Presenter layer.  The View layer is mainly concerned with presenting content and trapping user-initiated events, so a View usually delegates all important actions back to its Presenter.  Presenter code handles all RPC invocations and also fires (and handles) all events related to UI state transitions.  So, if you've unit-tested the Presenter layer, you can be pretty sure that application flow works properly.

All RPCs are implemented as client-visible Spring services.  There are also a variety of other server-side Spring services which are not client-visible.  Process orchestration happens in the server-side RPC layer and not on the client.  As a result, RPC calls are usually course-grained.  There's typically a 1:1 mapping between GUI action (i.e. "save") and RPC call even if lots of different things have to happen on the back-end to implement that GUI action.   

Validation activities (like, are all the right fields filled in on save) are usually implemented on the server side.  This isn't the only way to do it, but it's very simple and easy to test.   Also, the server will usually have to validate its input anyway, so I figure there's no reason to duplicate that behavior in the client.  The client is possibly more "chatty" as a result of this choice, but I'm willing to make this trade-off.

Front-end security (which you ultimately can't trust because you don't control the execution environment) is role-based.  Upon login, the client makes an RPC call to get a client session object.  Each module has a filter that gets invoked before a view is rendered.  The filter checks the client session object and decides whether the logged-in user is allowed to render the view.  Back-end security (i.e. RPC access control) is also role-based, and it's implemented via Spring Security.  Even if someone spoofs client-side credentials they can't accomplish anything useful on the server.
