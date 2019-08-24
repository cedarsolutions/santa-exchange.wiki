# Google AppEngine (GAE) Datastore and Pagination

## References

Here are some general references about using the GAE datastore:

  * http://borglin.net/gwt-project/?page_id=604
  * http://stackoverflow.com/questions/2394280/looking-for-opinions-on-using-objectify-appengine-instead-of-jdo-in-gae-j
  * http://code.google.com/p/siena/wiki/GoogleAppEngineSupport
  * http://code.google.com/p/twig-persist/
  * http://code.google.com/p/objectify-appengine

## Data Access Objects

After trying a few different things, I finally settled on the (now-obsolete) Objectify 3 as my data access framework.  It seems to work pretty well.  There are limitations to what it can do (i.e. relative to an SQL database), but those are mostly infrastructure limitations, not limitations in Objectify 3 itself.  I think Objectify 3 does a good job of putting a "sane" layer on top of the underlying GAE interface.

The one complaint I have about Objectify 3 is that it's kind of picky.  For instance, you have to initialize it with a list of managed classes, and you can do this exactly once.  This doesn't fit in real well with the way I want to manage my Spring-based DAOs.  So, I created [`ObjectifyServiceProxy`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/dao/gae/impl/ObjectifyServiceProxy.java?at=default) to make the interface a bit friendlier.  Then, I created [`DaoObjectifyService`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/dao/gae/impl/DaoObjectifyService.java?at=default) to be injected into DAOs that talk to the GAE datastore (which all extend [`AbstractGaeDao`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/dao/gae/impl/AbstractGaeDao.java?at=default)).

## Pagination

It took me a while to figure out how I wanted to deal with pagination for large data sets.  According to the Objectify documentation, the right way to do this is to save off a GAE cursor, which is basically a marker for your current location in the datastore.  If you want to "page down", you re-run the query at the marker and retrieve the next page's worth of rows from the returned iterator.

This works, but I felt that it exposed too much of the GAE implementation outside of the DAO layer.  I don't want my client code to understand GAE cursors, or even know that they exist for that matter.  Instead, I implemented a generic interface in the [`Pagination`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/util/com/cedarsolutions/dao/domain/Pagination.java?at=default) and [`PaginatedResults`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/util/com/cedarsolutions/dao/domain/PaginatedResults.java?at=default) classes.  Underneath, the implementation is specific to GAE, but the interface could be reimplemented for other kinds of datastores. (See [Pagination on Other Platforms](https://bitbucket.org/cedarsolutions/cedar-common/wiki/Pagination) for more information.)

## UI Components

When I have to display a large dataset, I generally use a GWT [`CellTable`](http://gwt.google.com/samples/Showcase/Showcase.html#!CwCellTable).  Performance is decent, and the programmatic interface isn't too confusing.

All of the SantaExchange code uses a customized version of `CellTable` called [`DataTable`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/client/gwt/widget/table/DataTable.java?at=default).  `DataTable` standardizes the look-and-feel of the widget, which turns out to be  a pain because you can't use global CSS for this purpose.  `DataTable` also standardizes the behavior of the widget, and adds a standard checkbox "selection column" that supports select-all behavior, etc.

I also use a custom pager implementation called [`DataTablePager`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gwt/com/cedarsolutions/client/gwt/widget/table/DataTablePager.java?at=default).  This implementation, taken from a [Google Groups posting](http://www.mail-archive.com/google-web-toolkit@googlegroups.com/msg62640.html), works around some annoying behavior in the standard pager (like reporting "1 to 1 of 0", duh).

