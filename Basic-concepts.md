This page explains the basic concepts of the SHOGun2 software design.

### Goals of the SHOGun2 software design

SHOGun2 is intended to be

  * Reusable
  * Extendable
  * Maintainable

Therefore SHOGun2 shall consist of (preferably independent) modules. To achieve this, SHOGun2 is organized as a [Maven Multi Module](http://maven.apache.org/guides/mini/guide-multiple-modules.html) project.

### Modularity of SHOGun2

Maven is using [POM](http://maven.apache.org/pom.html)s (XML files) to configure the build of a project. Each POM results in a (maven) artifact with some kind of (packaging) type, for example `jar`, `war`, `pom` or `maven-archetype`.

A Maven multi module project is realized by defining a root/super/parent POM (of packaging type `pom`) with a list of modules (which are in fact subfolders with custom POMs). On top of that it is possible that POMs (of modules) inherit (and possibly overwrite) the properties of their parent POM, which makes it easy to maintain a simple and clear project configuration.

The modules of SHOGun2 are structured in the following way:

* **[shogun2](https://github.com/terrestris/shogun2/tree/master/src)** (`pom`, root)
  * **[core](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core)** (`pom`, the core-module, which has submodules again)
    * **[model](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core/shogun2-model)** (`jar`, data models of the core)
    * **[dao](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core/shogun2-dao)** (`jar`, data access objects)
    * **[service](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core/shogun2-service)** (`jar`, service layer with business logic)
  * **[init](https://github.com/terrestris/shogun2/tree/master/src/shogun2-init)** (`jar`, module for content initialization)
  * **[web](https://github.com/terrestris/shogun2/tree/master/src/shogun2-web)** (`jar`, web/controller layer to provide some interface)
  * **[webapp-archetype](https://github.com/terrestris/shogun2/tree/master/src/shogun2-webapp-archetype)** (`maven-archetype`, template artifact for the quick creation of a SHOGun2-based ``war``-artifact, i.e. webapplication)

### ExtDirect

SHOGun2 makes use of the ExtDirect technology. ExtDirect is a technology, that allows you to call backend-methods (in our case JAVA-based) from your frontend (JavaScript).

[[Here|http://www.sencha.com/products/extjs/extdirect]] you will find some general information about ExtDirect.

SHOGun2 uses the [[extdirectspring framework|https://github.com/ralscha/extdirectspring]] to connect the Ext4 frontend with the Java/Spring backend. You will find useful information about this framework in its [[wiki|https://github.com/ralscha/extdirectspring/wiki]].

#### Understanding how ExtDirect works with SHOGun2 and Ext4

Based on a [[SHOGun2-based webapplication, that was built with the shogun2-webapp-archetype|Getting-started#generate-a-shogun2-based-web-application]], we will illustrate how ExtDirect works:

- Have a look at the `web.xml` and keep in mind what you see:

```
<servlet-mapping>
    <servlet-name>{{YOUR SERVLET}}</servlet-name>
    <url-pattern>/action/*</url-pattern>
</servlet-mapping>
```

- Have a look at the `index.html`:

```
<script type="text/javascript" src="action/api.js"></script>
```

- Have a look at this file (use `api-debug.js` here as it is better to read):

```
http://localhost:8080/{{YOUR SERVLET}}/action/api-debug.js
```

This file is provided by a web-controller of the extdirectspring framework. It contains information about backend-methods, that can be used in the frontend. All those methods have an `@ExtDirectSpring` annotation in the Java-Code. Otherwise they won't be published by the api.js. [[Here|https://github.com/ralscha/extdirectspring/wiki/Api]] you will find detailed information about the API.