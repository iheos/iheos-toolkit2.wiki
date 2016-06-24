# Building Toolkit

These instructions were developed and are used on Mac OS/X 10.10.

## Tools you will need

Java (we develop on Java 8, Java 7 is also acceptable)

Git (to pull the sources off GitHub) or they can be downloaded in tar or zip format instead

Maven build system

Tomcat for running toolkit.

## Installing Java

You will need the full JDK.  On a Mac by typing java at the command prompt it will open a dialog leading you to download and install Java.  On other systems...

## Installing Git (or not)

[https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) offers good instruction on the installation. If you don't want to install Git I'll cover that below.

## Getting the sources via Git

From a *nix command line:

    git clone https://github.com/usnistgov/iheos-toolkit2.git toolkit

where toolkit is a local directory that will be created on your machine. 

## Getting the sources without using Git

If you just want the sources without all the fuss the raw sources can be downloaded from the releases section of the GitHub project [here](https://github.com/usnistgov/iheos-toolkit2/releases). The latest release is highlighted in bright green.

## Installing maven

Google install maven and follow the directions for your machine type. You need version 3.3.1 or later.

## Installing Tomcat

This is optional since you may have Tomcat on another machine.  If you need it start with Google to find a convenient installer.

## How we define versions

The default branch is maintained as a release (non-SNAPSHOT -maven terminology). All releases are cut from this branch are are identified by tags. See tags part of download page. These are stable versions. The develop branch is the primary development branch and is always required to build and pass both unit and integration tests. Releases, on the default branch, are created by merging from the develop branch.  

## Building

Once you have all the parts, move into the toolkit directory (or what ever you called it on the Mercurial clone command) and...

    mvn clean package

This will build the WAR file after downloading a lot of components into your Maven repository. The first time you run this it will take a long time because of all the downloading that has to happen.  The second time you run the build these dependencies will be resident on your machine so it will ONLY do the build.

The WAR file will be found in xdstools2/target/xdstools2-2.202.0-SNAPSHOT.war

NOTE: This build depends on the Gazelle Nexus server. As of January 2016 this server offers only HTTPS service. Its certificate is not from a well known CA so you might have problems when your Java environment hits this server.  There is a separate blog article describing how to install this cert in your Java environment so that Maven can pull from the Gazelle Nexus.

## Verifing

The above builds a final WAR file but does not run the Integration Tests that we provide to ensure correctness. To run the
Integration Tests:

    mvn verify


Note that you can combine all of this into a single command:

    mvn clean verify

but many times you want to skip the Integration Tests because they take additional time.


