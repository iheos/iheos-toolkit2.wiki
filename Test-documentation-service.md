The documentation for each test is maintained with the source of the test in the GitHub repository.  There are two ways to display test documentation: within the Conformance Tool and on a static web page.  This note describes the static web page view.

## Test kits

An instance of toolkit can contain any number of distinct test kits.  A test kit is simply a collection of tests.

Toolkit ships with an internal test kit that is always available.

There can be a collection of test kits stored in the [[External Cache]]. Within each environment there is a default test kit. An environment can also contain test session specific test kits.

The collection of test kits are arranged in a well defined order that makes up a search path similar to the command PATH in Linux or the Classpath in Java.

The last test kit in the search path is the internal one that ships with toolkit.

Prior to that in the search path is the default area of the currently selected environment.

Prior to that in the search path is the area named for the current test session (within the current environment). 

So, assuming that all these optional test kits are populated, there are three test kits in the search path.

## Documentation formatting

The tool scans the test kits, the internal-to-toolkit test kit, the shared test kit in the external cache, and the private test kit in the external cache (private/shared from the point of view of an individual test session) as a collection of browsable web pages.  The content, in real time, is pulled from the test definitions.  That way it is always up to date with the service.

The service pulls content from the test-specific readme.txt, the section-specific readme.txt, and the Goals part of the testplan files and generates the formatted HTML output. BTW, the readme.TXT files can be text/plain or text/html.  It looks nicer if they are text/html.

## Test documentation service

We will assume that toolkit is running on the URL http://myhost:8080/xdstools4.  So then the following URLs are defined.

http://myhost:8080/xdstools4/testdoc - will display the index of all tests in the default environment and default test session

http://myhost:8080/xdstools4/testdoc/11999 - will display the documentation for test 11999 in the default environment and default test session

http://myhost:8080/xdstools4/testdoc/myenvironment/mytestsession - will display the index of all tests in the myenvironment environment and mytestsession test session

http://myhost:8080/xdstools4/testdoc/myenvironment/mytestsession/11999 - will display the documentation for test 11999 in the myenvironment environment and mytestsession test session

If the parameters on the URL cannot be adequately understood it will navigate to the index of the default environment and default test session.