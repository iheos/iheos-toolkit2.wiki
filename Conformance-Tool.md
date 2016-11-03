The Conformance Test Tool will host all conformance testing in Toolkit. The initial release is part of XDS Toolkit v4.0.0.  New features will be added over time. 

Each Document Sharing actor requires a different collection of supporting actors to support its testing. These actors must be initialized to a known state: configured with endpoints of other actors, IDs, and loaded with appropriate data. These actors and their state are referred to as the Testing Environment.

There are two types of test initiation: tool initiated and SUT initiated. This indicates whether the test tool or the SUT initiates the first transaction of the test.



# Organization

The Conformance Test tool is organized into three area: testing environment setup, initialization, and test operation which are discussed in the following sections.



## Testing Environment Setup

![Conf tool top section](ConfToolTop.png)

The Testing Environment Setup, shown above, starts with the selection of the actor type to be tested.
Once selected the available profile options that affect the testing of this actor will be displayed. The first tab in this collection is always the Required tests for the selected actor type.

## Initialization

Before tests are run the Testing Environment must be initialized. Before this can be done we must indicate the system to be tested, the environment (Toolkit environment, not test environment) to be used and the test session where test results will be stored.  These selections are made using the Test Context editor found in the upper right corner of the tool. This editor is documented separately 
[[here|https://github.com/usnistgov/iheos-toolkit2/wiki/Test-Context-Definition]].

## Test Operation

# Supporting Tools