### How to build

- have ANT and GIT installed
- edit the build.properties and configure the EXIST_HOME location. The directory 
must contain a compiled instance of eXist-db.

```
  # clone from github
  git clone git@github.com:eXist-db/messaging-replication.git
  
  # download ivy dependency manager
  ant setup
  
  # download dependancies, build jar
  # create two xar files
  ant
```

### How to install
The extension can be installed in three different ways (use one only!):

1. upload the generated XAR files into eXist-db using the 'Package Manager'
1. extract the jar files from the XAR file into `${exist.dir}/lib/user`
1. install all required jar using Ant (see 'how to build'):
```
  # install all jars into EXIST_HOME
  ant install
```

Note: for the replication feature only the second and third route (install jar files) can be used.

### Available build targets

```
ant -projecthelp
Buildfile: ....../messaging-replication/build.xml
Build descriptor for the messaging-replication extension of eXist-db
Main targets:

 clean      Clean up all generated files
 clean-all  Reset to clean state
 compile    Compile java sources
 download   Download 3d party JAR files
 install    Install jar files into ${exist.dir}/lib/extensions
 jar        Create JAR file
 prepare    Create empty directories
 setup      Download the Ivy dependency manager
 xar        Create XAR files
Default target: xar
```