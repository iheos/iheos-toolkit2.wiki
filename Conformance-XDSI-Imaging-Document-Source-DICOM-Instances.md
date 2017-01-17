## Background
This page describes IHE conformance tests for the Imaging Document Source actor in the XDS-I.b Integration Profile.
The tests on this page only cover the DICOM Instances option.
Further, the tests are limited to retrieval of images from the Imaging Document Source using the RAD-55 (WADO) and RAD-69 (SOAP) transactions. Traditional DICOM Query/Retrieve transactions are not included.

## Test Overview
There are two classes of tests. Both submission tests and retrieval tests are described below.

### Submission Tests
The Imaging Document Source is given multiple imaging studies and asked to create and submit the DICOM KOS object for each imaging study. The tests require that one KOS object is submitted per imaging study. Once the KOS objects are submitted, the validation software reviews the submitted files and tests both the XDS.b metadata associated with each file as well as the content of the KOS objects themselves.

### Retrieval Tests

## Instructions

### Patient Identifiers

### Before Test Execution

### Test Execution

## Endpoints

  


