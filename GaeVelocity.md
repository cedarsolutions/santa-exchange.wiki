## Velocity on Google AppEngine (GAE)

CedarCommon uses [Velocity](http://velocity.apache.org/) for template rendering.  In SantaExchange, this template functionality is used to generate various emails, such as the invitations that are sent to users.

These are the references I started with when first researching the subject:

  * http://jvdkamp.wordpress.com/2010/02/12/combining-gae-apache-velocity-and-jquery/
  * http://www.mail-archive.com/google-appengine-java@googlegroups.com/msg03659.html
  * https://gist.github.com/240182
  * http://groups.google.com/group/google-appengine-java/browse_thread/thread/2bf379fa908a75f1

In the end, all of template functionality was factored out into [`GaeVelocityTemplateService`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/server/service/impl/GaeVelocityTemplateService.java?at=default), which uses [`GaeVelocityUtils`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/util/gae/GaeVelocityUtils.java?at=default) and [`GaeVelocityResourceLoader`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/util/gae/GaeVelocityResourceLoader.java?at=default).  There's also a generalized [`EmailTemplate`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/util/com/cedarsolutions/shared/domain/email/EmailTemplate.java?at=default) that's used in the interface for [`GaeEmailService`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/server/service/impl/GaeEmailService.java?at=default).

