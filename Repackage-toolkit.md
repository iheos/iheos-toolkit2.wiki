This page is my notes about breaking up toolkit into several WAR files.  At the moment they are to be:

Admin    
testclient    
simulator support    
simulators    
query/retrieve    
submissions    

Each part, what I'm calling assemblies for the moment, will be a separate build generating a separate WAR file.  I'm still looking at what mechanism to use for communication between.  The motivation is two-fold: modularization and build time.  The overall build time has gotten too big and I want to be able to build a part of toolkit on its own in development.  Deployment will likely continue to be in a single huge WAR.  We will see.  The build time killer is the compiling of GWT code into Javascript.  Each assembly will have its own UI parts in its build.

Each assembly will have its own maven build. There will be two master builds - one that builds all the assemblies an a second that builds one big WAR.

## Reorganizing the code base
I just committed a bunch of changes that include restructuring a lot of dependencies.  For the first time we have a simple dependency graph which is below.  

What is not shown is the collection of modules I think of a _supporting_ modules, things that everybody needs.  They are

    configDatatypes
    docref
    http
    installation
    tk
    utilities
    xdsexception

It may be useful to combine these into a single module but I have no plans at the moment.

Also there are a collection of modules which are empty are not useful any more.  They are not in the maven build and will be deleted at some time. There are 30 of them.  I won't bother listing them here.

In the diagram below, notice that simulators depends on testengine.  This is because a server (simulator) after it receives a transaction frequently needs to send a secondary transaction so someone else.  

![](Toolkit_packages.png)




