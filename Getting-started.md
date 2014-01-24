### Checking out the sources
1. Lorem ipsum dolorem...

### Building with maven

1. Checkout this repository
2. Go to the /src directory, which contains all the SHOGun2-Modules.
3. Execute 'mvn clean install' to install the SHOGun2-artifacts to your local maven repository.

### Using Eclipse IDE

4. Execute 'mvn eclipse:eclipse' to create Eclipse project files.
5. Open Eclipse
6. File -> Import -> Existing Projects into Workspace
7. Select the SHOGun2 directory you just checked out in 1. as the root directory.
8. Finish the import

9. In case of a successful import, dependent modules should reference each other. For example, you could check, if the DAO-Project references the Model-project by right-clicking on the DAO-project -> Properties -> Java Build Path. In the "Projects"-Tab there should be an entry for the "shogun2-model"-project.