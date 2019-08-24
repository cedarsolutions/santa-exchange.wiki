## Rolling Back a Google AppEngine (GAE) Deployment

Every so often, a GAE deployment will fail.  When this happens, things can sometimes get pretty screwed up.  For instance, you might not be able to deploy a new version without rolling back first.

Rolling back is not something you can do from Eclipse.  You have to do it using the command-line tools, installed in the Eclipse plugin directory.  There's a good procedure here: http://www.celinio.net/techblog/?p=864

Here's what it looked like the one time I needed to do it so far:

```
C:> cd Program Files\eclipse\plugins\com.google.appengine.eclipse.sdkbundle_1.5.5.r36v201110112027\appengine-java-sdk-1.5.5\bin
C:> appcfg rollback c:\ken\workspaces\SantaExchange\SantaExchange\war
Reading application configuration data...
Oct 19, 2011 12:38:42 PM com.google.apphosting.utils.config.AppEngineWebXmlReader readAppEngineWebXml
INFO: Successfully processed c:/ken/workspaces/SantaExchange/SantaExchange/war\WEB-INF/appengine-web.xml
2011-10-19 12:38:42.114:INFO::Logging to STDERR via org.mortbay.log.StdErrLog
Oct 19, 2011 12:38:42 PM com.google.apphosting.utils.config.AbstractConfigXmlReader readConfigXml
INFO: Successfully processed c:/ken/workspaces/SantaExchange/SantaExchange/war\WEB-INF/web.xml
Oct 19, 2011 12:38:42 PM com.google.apphosting.utils.config.AbstractConfigXmlReader readConfigXml
INFO: Successfully processed c:/ken/workspaces/SantaExchange/SantaExchange/war\WEB-INF/cron.xml
Oct 19, 2011 12:38:42 PM com.google.apphosting.utils.config.IndexesXmlReader readConfigXml
INFO: Successfully processed c:\ken\workspaces\SantaExchange\SantaExchange\war\WEB-INF\appengine-generated\datastore-indexes-auto.xml
Beginning server interaction for santa-exchange...
0%  on backend null.
Email: xxx@gmail.com
Password for xxx@gmail.com:
Success.
Cleaning up temporary files...
```
