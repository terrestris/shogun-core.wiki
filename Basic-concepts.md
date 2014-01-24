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

The modules of SHOGun2 are structured in the following manner:

* **[shogun2](https://github.com/terrestris/shogun2/tree/master/src)** (`pom`, root)
  * **[core](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core)** (`pom`, the core-module, which has submodules again)
    * **[model](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core/shogun2-model)** (`jar`, data models of the core)
    * **[dao](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core/shogun2-dao)** (`jar`, data access objects)
    * **[service](https://github.com/terrestris/shogun2/tree/master/src/shogun2-core/shogun2-service)** (`jar`, service layer with business logic)
  * **[init](https://github.com/terrestris/shogun2/tree/master/src/shogun2-init)** (`jar`, module for content initialization)
  * **[web](https://github.com/terrestris/shogun2/tree/master/src/shogun2-web)** (`jar`, web/controller layer to provide some interface)
  * **[webapp-archetype](https://github.com/terrestris/shogun2/tree/master/src/shogun2-webapp-archetype)** (`maven-archetype`, template artifact for the quick creation of a SHOGun2-based ``war``-artifact, i.e. webapplication)