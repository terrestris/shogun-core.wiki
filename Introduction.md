This page provides basic information about the SHOGun2 project.

### What is SHOGun2?

SHOGun2 is a Java based framework to create Web[[GIS|http://en.wikipedia.org/wiki/Geographic_information_system]] applications.

It is (respectively will be) based on several high-quality Open Source frameworks, such as

  - [**[S]** pring](http://www.spring.io)
  - [**[H]** ibernate](http://hibernate.org)
  - [**[O]** penLayers](http://openlayers.org)
  - [**[G]** eoExt](http://geoext.org)
  - **[un]** counted others, originally [**[un]** d andere](http://translate.google.de/#de/en/und%20andere...)

### Tools and requirements

SHOGun2 is based on Java and managed with Maven. As you will probably create Web[[GIS|http://en.wikipedia.org/wiki/Geographic_information_system]] applications, you will also need some kind of servlet container, which can ideally be integrated into your IDE. We are using Tomcat and Eclipse for those purposes.

#### Java
We recommend to use the [Java Development Kit (JDK) 7](http://www.oracle.com/technetwork/java/javase/downloads/index.html) for the development of SHOGun2.

#### Maven

SHOGun2 uses Maven as its project management tool. It is an essential requirement that you have Maven installed on your system:

```
$ (sudo) apt-get install maven
```

More information about Maven is available here: http://maven.apache.org/

#### Servlet Container and IDE

As SHOGun2 is usually used to create Web[[GIS|http://en.wikipedia.org/wiki/Geographic_information_system]] applications, you will also need some kind of servlet container. If you will follow the [[Quickstart|getting-started]] tutorial in this wiki, we recommmend to use

* [[Tomcat 7|http://tomcat.apache.org/]]
* [[Eclipse IDE|http://www.eclipse.org/]]

as this is the scenario described in the tutorial.

Other considerable servlet containers would be [[JBoss|http://www.jboss.org/]], [[GlassFish|https://glassfish.java.net/]] or [[Jetty|http://www.eclipse.org/jetty/]] but we never tried them with SHOGun2.

If you are using SHOGun2 with a different IDE and/or servlet container or if you have any questions, feel free to contact the mailing lists: shogun-dev@googlegroups.com or shogun-users@googlegroups.com