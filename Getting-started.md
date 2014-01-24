This page describes how you get started with the development of SHOGun2.

It is assumed that you know the [basic concepts of this projects design](Basic-concepts) and you are using a Linux-based operating system with a command line interface (CLI). Furthermore, we illustrate the usage of [Eclipse](http://www.eclipse.org/) with an integrated [Tomcat](http://tomcat.apache.org/) servlet container.

### Checking out the sources
At first, you have to check out [the sources of SHOGun2](https://github.com/terrestris/shogun2):

Go to your (Eclipse-)workspace directory...

```
$ cd /your/workspace/directory
```

... and checkout the sources from github:

```
$ git clone https://github.com/terrestris/shogun2.git
```

A new folder `shogun2` should have been created. Enter this directory:

```
$ cd shogun2
```

### Building with maven

1. Checkout this repository
2. Go to the /src directory, which contains all the SHOGun2-Modules.
3. Execute 'mvn clean install' to install the SHOGun2-artifacts to your local maven repository.

### Using Eclipse with integrated Tomcat

4. Execute 'mvn eclipse:eclipse' to create Eclipse project files.
5. Open Eclipse
6. File -> Import -> Existing Projects into Workspace
7. Select the SHOGun2 directory you just checked out in 1. as the root directory.
8. Finish the import

9. In case of a successful import, dependent modules should reference each other. For example, you could check, if the DAO-Project references the Model-project by right-clicking on the DAO-project -> Properties -> Java Build Path. In the "Projects"-Tab there should be an entry for the "shogun2-model"-project.