## Email on Google AppEngine (GAE)

SantaExchange uses email for a few different things.  The most obvious one is the email invitations sent to exchange participants.  However, there are also some administrative notifications (like bug reports) that also happen via email.

Here are links to some of the official GAE documentation about email:

  * http://code.google.com/appengine/docs/java/mail/overview.html
  * http://code.google.com/appengine/docs/java/mail/receiving.html

In CedarCommon, email functionality has been implemented in [`GaeEmailService`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/server/service/impl/GaeEmailService.java?at=default), which relies on [`GaeEmailUtils`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/util/gae/GaeEmailUtils.java?at=default).  There are also an number of generalized, GWT-safe domain objects in the [`com.cedarsolutions.shared.domain.email`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/util/com/cedarsolutions/shared/domain/email/?at=default) package.

As of this writing, it's not clear to me whether the implementation of multipart emails in `GaeEmailUtils` is specific to GAE, or would work in other application server environments.  There seem to be several different ways to do this, and this is the way I got it working for GAE.

