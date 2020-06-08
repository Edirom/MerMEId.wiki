v# Another idea for a setup

## Using exist as the central service and adding others as needed

With the current version of exist dropping `.war` support exist itself cannot be part of another servlet container.

But despite the exist project dropping `.war` builds exist is still running in a servlet container: Jetty.

Recently Jetty became a servlet container that is as capable as tomcat in all aspects used in this project.

## Running orbeon togehter within the exist servlet

jetty started by exist can run any servlet. It is not configured to run JSP by default because there is no use for JSPs when running exist based web applications. Nevertheless the missing functionality can be enabled if necessary by adding some jar files and some configuration instructions.

In an exist 2-4 distribution the servlets and there configuration are in `tools/jetty/webapps`. In exist 5 this directory is `etc/jetty/webapps`.

Two servlets are always configured:

* portal, which forwards to the dashboard if someone accesses exist only by hostname without any path (or the `exist` path)
* exist itself which is a servlet but is spaces out over the entire distribution directory tree but is registered with jetty here using a configuration file `exist-webapp-context.xml`

To add more servlets the easiest way is to put them into this `webapps` either as a `.war` file if the servlet does not have to be changed or unpacked into a subdirectory here (or elsewhere for that matter). It is quite easy to change unpacked `.war` files like deleting unused parts as is [recommended for `orbeon.war` for example](https://doc.orbeon.com/configuration/advanced/production-war).

In addition to putting the `.war` or its contents into the `webapps` directory a small configuration file is needed. All filenames and directory names are suggestions as jetty will read any `.xml` file in the `webapps` directory on startup.

`orbeon.xml`
```xml
<Configure class="org.eclipse.jetty.webapp.WebAppContext">
 <Set name="war"><Property name="jetty.webapps" default="."/>/orbeon</Set>
 <Set name="contextPath">/orbeon</Set>
 <Get name="securityHandler">
    <Set name="loginService">
      <New class="org.eclipse.jetty.security.HashLoginService">
        <Set name="name">Orbeon</Set>
        <Set name="config"><Property name="jetty.webapps" default="."/>/orbeon.properties</Set>
        <Set name="hotReload">true</Set>
        <Call name="start"></Call>
      </New>
    </Set>
 </Get>
</Configure>
```

The only additional service configured here is a login service. This is for test purpose only. The login service should be shared with exist.

If the configuration is correct you will see some messages from orbeon during startup of exist:

```
2020-06-08 14:00:03,561 INFO  [org.orbeon.oxf.webapp.Orbeon$] : Starting Orbeon Forms 4.9.0.201505052329 CE
 Starting Orbeon Forms 4.9.0.201505052329 CE
2020-06-08 14:00:03,571 INFO  [org.orbeon.oxf.webapp.Orbeon$] : Initializing Resource Manager with: {oxf.resources.priority.5=org.orbeon.oxf.resources.ClassLoaderResourceManagerFactory, org.orbeon.oxf.resources.WebAppResourceManagerImplWebAppContext=org.orbeon.oxf.webapp.ServletWebAppContext@401926df, oxf.resources.factory=org.orbeon.oxf.resources.PriorityResourceManagerFactory, oxf.resources.priority.3=org.orbeon.oxf.resources.WebAppResourceManagerFactory, oxf.resources.priority.3.oxf.resources.webapp.rootdir=/WEB-INF/resources}
 Initializing Resource Manager with: {oxf.resources.priority.5=org.orbeon.oxf.resources.ClassLoaderResourceManagerFactory, org.orbeon.oxf.resources.WebAppResourceManagerImplWebAppContext=org.orbeon.oxf.webapp.ServletWebAppContext@401926df, oxf.resources.factory=org.orbeon.oxf.resources.PriorityResourceManagerFactory, oxf.resources.priority.3=org.orbeon.oxf.resources.WebAppResourceManagerFactory, oxf.resources.priority.3.oxf.resources.webapp.rootdir=/WEB-INF/resources}
2020-06-08 14:00:03,576 INFO  [org.orbeon.oxf.webapp.Orbeon$] : Using run mode: prod
 Using run mode: prod
2020-06-08 14:00:03,578 INFO  [org.orbeon.oxf.webapp.Orbeon$] : Using properties file: oxf:/config/properties-prod.xml
 Using properties file: oxf:/config/properties-prod.xml
```

A simple check if XForms actually work is browsing to the following URL: http://localhost:8080/orbeon/xforms-hello/

## Configuring a path within the exist subdirectory for orbeon XForms filtering

## Possible downsides of this setup

* The exit JVM needs to use some additional resources for the other services
* The setup is more complex than just using some standard containers and connecting them using docker.
