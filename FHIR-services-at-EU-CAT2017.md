I have a very simple FHIR service running for CAT2017.

I have a simple FHIR server running at

    http://172.16.0.123:9080/ftoolkit/fhir/fsim/nouser__cat/fhir/put

with a single capability - retrieve of Patient resources.  The following Patient resources are loaded

    1 Peter James Chalmers Identifier  system urn:oid:1.2.36.146.595.217.0.1 value 12345

which can of course be retrieved from 

    http://172.16.0.123:9080/ftoolkit/fhir/fsim/nouser__cat/fhir/put/Patient/1

There is no facility (yet) for search or storing of new patients over the FHIR interface.  I can load Patient resources manually.