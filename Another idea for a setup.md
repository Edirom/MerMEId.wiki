# Another idea for a setup

## Using exist as the central service and adding others as needed

With the current version of exist dropping `.war` support exist itself cannot be part of another servlet container.

But despite the exist project dropping `.war` builds exist is still running in a servlet container: Jetty.

Recently Jetty became a servlet container that is as capable as tomcat in all aspects used in this project.

## Running orbeon within the exist servlet

## Configuring a path within the exist subdirectory for orbeon XForms filtering

## Possible downsides of this setup

* The exit JVM needs to use some additional resources for the other services
* The setup is more complex than just using some standard containers and connecting them using docker.
