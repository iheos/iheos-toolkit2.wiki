This guide describes how to develop tests for the Conformance Test tool. 

Test development and management is organized into two levels.  The low level is the writing of test plans, detailed scripts for exercising the System Under Test. The upper level is the organizing of these test plans into a testing environment.  This upper level is the focus of the Conformance Test tool. 

Test plans are grouped into test collections - simple ordered lists of tests. Within the Conformance tool there is a hierarchical organization:

    Conformance tool
      Actor type
        Required and optional test collections 

Each Actor type is supported by an orchestration module that creates the testing environment need to support the included tests. In the future each test collection could have its own orchestration module but this approach has not yet been used.

Orchestration refers to the creation of the environment that supports a collection of tests. Orchestration can include building and configuring supporting simulators and loading simulators or the system under test with data.

## Orchestration

Orchestration is a process with several distinct steps.

### Establish Test Context

### Initialize Testing Environment

### User configuration of System Under Test

