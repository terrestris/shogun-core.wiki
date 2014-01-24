This page explains the basic concepts of the SHOGun2 software design.

### Goals of the SHOGun2 software design

SHOGun2 is intended to be

  * Reusable
  * Extendable
  * Maintainable

Therefore SHOGun2 shall consist of (preferably independent) modules. To achieve this, SHOGun2 is organized as a [Maven Multi Module](http://maven.apache.org/guides/mini/guide-multiple-modules.html) project.

### Modularity of SHOGun2

Maven is using [POM](http://maven.apache.org/pom.html)s (XML files) to configure the build of a project. Each POM results in a (maven) artifact with some kind of (packaging) type, for example `jar`, `war`, `pom` or `maven-archetype`.

A Maven multi module project is realized by defining a root/super/parent POM (of packaging type `pom`) with a list of (sub-)modules (which are in fact subfolders with custom POMs). On top of that it is possible that the POMs of the modules inherit the properties of their parent POM, which makes it easy to maintain a simple and clear project configuration.

The modules of SHOGun2 are currently structured in the following manner:

* shogun2 (`pom`)
  * core (`pom`)
    * model (`jar`)
    * dao (`jar`)
    * service (`jar`)
  * init (`jar`)
  * web (`jar`)
  * webapp-archetype (`maven-archetype`)