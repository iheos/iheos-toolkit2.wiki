# Creating a custom Conformance Tool

The Actor types that are configured into the Conformance Tool are build strictly in Java code and take considerable work to alter.  The work is in the design and implementation of the orchestration - the initialization of the test environment. This is custom code on both the UI and server side.

Tests within an actor type are relatively easy to manipulate.  An example is the creation of a custom tooling scenario with a subset of the publicly offered tests where no orchestration updates are required.  Before discussing the changes necessary we will outline the test load procedure to provide some background.