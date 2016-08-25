There are several areas of development that are coming together to support Conformance testing.  This article discusses the use cases and how these technologies can be integrated.

## Use cases

There a collection of use cases driving this work:

* New UI for conformance testing
* This UI is state-full - you can review logs in the tool that runs the tests 
* Many tests require some form of orchestration
* Ability to launch a specific test against a specific SUT from a URL.

## What is orchestration

The definition we started with half a year ago when developing the XCA test suite was a UI driven script that composed simulators and preloaded them with test data.  This was used to establish a test environment for an SUT that required a complex testing environment.  We have successfully built tests for XCA and On-Demand in this way.

