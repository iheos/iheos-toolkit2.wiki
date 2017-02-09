This guide describes how to develop tests for the Conformance Test tool. 

Test development and management is organized into two levels.  The low level is the writing of test plans, detailed scripts for exercising the System Under Test. The upper level is the organizing of these test plans into a testing environment.  This upper level is the focus of the Conformance Test tool. 

Test plans are grouped into test collections - simple ordered lists of tests. Within the Conformance tool there is a hierarchical organization:

    Conformance tool
      Actor type
        Required and optional test collections 