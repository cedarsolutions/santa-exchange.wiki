# RPC Caller Mechanism

For SantaExchange, I have chosen to use a somewhat atypical pattern when calling RPCs.

In many GWT examples, you'll see RPCs invoked using an anonymous callback:

```
#!java
    rpc.getStrings(new AsyncCallback<List<String>>() {
       public void onFailure(Throwable caught) {
          GWT.log("Failed", caught);
       }

       public void onSuccess(List<String> result) {
          GWT.log("Succeeded");
       });
```

I'm not a fan of this idiom for two reasons: first, I find it difficult to read, especially as the callback grows larger. Second -- and more importantly -- the callback can't be unit-tested.  As far as I'm concerned, that's a deal-breaker, since RPC callbacks are by definition one of the major places where testable business logic is implemented.

In the original SantaExchange implementation (circa 2011), I worked around the unit-testing concern by creating `protected static` inner classes in the presenter invoking the RPC.  I tested these callbacks in the junit tests for the presenter, along with the similar callbacks for event handlers, etc.

This actually worked fine.  Even better, when I implemented a common parent class for all callbacks to inherit from, I got consistent error-handling across-the-board, and the callbacks usually ended up being pretty small and legible.

However, as I gained experience helping out with problematic GWT applications in my day job, I realized that I wasn't completely happy with this pattern.  The big problem is that it's difficult to apply system-wide policies to RPC calls.  In this case, system-wide policies are things like a consistent timeout, or consistent retry behavior for specific error conditions, or consistent GWT logging when RPCs are invoked.  A common parent callback class helps implement these policies, but doesn't completely solve the problem.

In early 2013, I played with a few different options before settling on my final solution, which I think of as the Caller Pattern.  Take the example of `DeleteHandler`, which deletes one or more selected users in the administrative interface.  The original implementation looked like this:

```
#!java
    /** Delete handler. */
    protected static class DeleteHandler extends AbstractViewEventHandler<UserTabPresenter> {
        public DeleteHandler(UserTabPresenter parent) {
            super(parent);
        }

        @Override
        public void handleEvent(UnifiedEvent event) {
            List<RegisteredUser> records = this.getParent().getView().getSelectedRecords();
            DeleteRegisteredUsersCallback callback = new DeleteRegisteredUsersCallback(this.getParent());
            this.getParent().getAdminRpc().deleteRegisteredUsers(records, callback);
        }
    }
```

The new implementation looks like this:

```
#!java
    /** Delete handler. */
    protected static class DeleteHandler extends AbstractViewEventHandler<UserTabPresenter> {
        public DeleteHandler(UserTabPresenter parent) {
            super(parent);
        }

        @Override
        public void handleEvent(UnifiedEvent event) {
            List<RegisteredUser> records = this.getParent().getView().getSelectedRecords();
            DeleteRegisteredUsersCaller caller = new DeleteRegisteredUsersCaller(this.getParent());
            caller.setMethodArguments(records);
            caller.invoke();
        }
    }
```

This is what the `DeleteRegisteredUsersCaller` looks like:

```
#!java
    /** Caller for IAdminRpc.deleteRegisteredUsers(). */
    protected static class DeleteRegisteredUsersCaller extends StandardRpcCaller<IAdminRpcAsync, Void> {
        protected UserTabPresenter parent;
        protected List<RegisteredUser> records;

        public DeleteRegisteredUsersCaller(UserTabPresenter parent) {
            super(parent.getAdminRpc(), "IAdminRpc", "deleteRegisteredUsers");
            this.parent = parent;
            this.markRetryable();  // it's safe to retry this RPC call
        }

        public void setMethodArguments(List<RegisteredUser> records) {
            this.records = records;
        }

        @Override
        public void invokeRpcMethod(IAdminRpcAsync async, AsyncCallback<Void> callback) {
            async.deleteRegisteredUsers(this.records, callback);
        }

        @Override
        public void onSuccessResult(Void result) {
            this.parent.getDataSource().clear();  // to refresh the display
        }
    }
```

The parent class [`StandardRpcCaller`](https://bitbucket.org/cedarsolutions/santa-exchange/src/tip/src/com/cedarsolutions/santa/client/rpc/util/StandardRpcCaller.java?at=default) uses the`invokeRpcMethod()` method as a hook, and implements the various standard policies like logging, retries, etc.  The guts of the implementation can be found in the [`AbstractRpcCaller`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/client/gwt/rpc/util/AbstractRpcCaller.java?at=default) and [`RpcCallback`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/client/gwt/rpc/util/RpcCallback.java?at=default) classes.  All the `StandardRpcCaller` does is override a bunch of methods to specialize the implementation for use by SantaExchange.

The resulting code looks a little unusual -- especially compared to the many minimalist GWT examples you find out there -- but ends up being fairly easy to read and unit test.  It's a little disappointing that the actual RPC method invocation isn't quite as obvious any more, but I think the advantages of the Caller Pattern outweigh that disadvantage.

