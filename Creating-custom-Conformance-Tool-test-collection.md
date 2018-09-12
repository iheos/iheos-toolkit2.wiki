# Creating a custom Conformance Tool

The Actor types that are configured into the Conformance Tool are build strictly in Java code and take considerable work to alter.  The work is in the design and implementation of the orchestration - the initialization of the test environment. This is custom code on both the UI and server side.

Tests within an actor type are relatively easy to manipulate.  An example is the creation of a custom tooling scenario with a subset of the publicly offered tests where no orchestration updates are required.  Before discussing the changes necessary we will outline the test load procedure to provide some background.

## Test loading

Tests are collected into one or more testkits.  One testkit is delivered with Toolkit while the rest are configured locally in the External Cache.  The process being discussed here is independent of the testkit(s) used.

Each test definition is a directory where the test name is the directory name.  Within the directory is a file collections.txt.  This file contains a collection of test labels, one per line. These labels can associate a test with a particular profile/actor/option as discussed in [[Test collections and Conformance tool tabs]].

A configuration file 

----
toolkitx/tool-tab-configs/ConfTestsTabs.xml
----

builds the tab organization in the Conformance tool.  This is also documented in [[Test collections and Conformance tool tabs]]. 

## Modification history

To make a set of modifications you have a choice.  Modify the core Toolkit WAR.  These modifications will be lost each time you install a new release. The other option is to restrict modifications to the contents of the External Cache which you control. Either way this is a bit tricky.

## The bits

All of this centers around the coding of what ConfTestsTabs.xml refers to as tcCode.  In the per-test labeling in collections.txt there is the syntax

----
actor(profile)_option
----

as documented in [[Test collections and Conformance tool tabs]]. 