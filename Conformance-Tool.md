The Conformance Test Tool will host all conformance testing in Toolkit. The initial release is part of XDS Toolkit v4.0.0.  New features will be added over time. 

Each Document Sharing actor requires a vastly different collection of supporting actors to support its testing. These actors must be initialized to a known state: configured with endpoints of other actors, IDs, and loaded with appropriate data. For some tests a part of toolkit initiates the first transaction.  For other tests the system under test (SUT) initiates the first transaction.



# Organization

The Conformance Test tool is organized into three sections: test environment setup, initialization, and test operation. 


![Conf tool top section](ConfToolTop.png)

# Supporting Tools