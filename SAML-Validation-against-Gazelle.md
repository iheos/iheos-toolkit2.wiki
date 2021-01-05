# SAML Support

Toolkit incorporates SAML testing by integrating with Gazelle Secure Token Service (STS). Toolkit is configured with the necessary Gazelle URLs and makes remote calls to Gazelle as necessary.

This service is available in the Conformance Tool and specific function tools such as FindDocuments.  These two tool groups offer slightly different services.

Function tools such as FindDocuments and Submit Provide and Register offer a SAML dropdown where the level and type of SAML support can be chosen.  The selections are No SAML or the type of SAML to be included. If something other than No SAML is selected then a SAML header will be sent in the transaction. The selection then controls the type of SAML header that will be sent.  The choices are documented [[here|https://docs.google.com/spreadsheets/d/18dG9yKJizxOBQl8JKiTr2_OPHGhgRd-4Ue0NBNHWC60/edit#gid=0]].

![SAML Types](SAMLTypes.png)

The Conformance Tool offers a SAML checkbox. If checked a good SAML assertion is obtained from the STS and is included in the message to the system under test.

![SAML Conf Tool](SAMLConfTool.png)

Conformance Tool support for bad SAML assertions is isolated to a separate group of tests offered for each actor type. The group of tests holds a test for each type of bad assertion offered by the STS. (note this feature not available until the 4.1.0 release).

## Configuration

### Toolkit properties 

Toolkit properties (editable via the tool Toolkit Configuration) contains two properties that control SAML operation.

* Enable SAML (true/false) - if false all SAML controls and operations will be hidden.
* Gazelle Assertions for Connectathon URL (URL) - link to SAML assertion documentation page (supported by Gazelle developers)

![SAML config](SAMLConfig.png)

### GazelleSts system

Included with the Toolkit installation is a system configuration (site) named GazelleSts which holds the Gazelle endpoints for operation of the service. At Toolkit startup this system is installed if it is not already present. These can be edited to point to a different server. To restore the default settings, delete the system and restart toolkit.

## Operations

Toolkit supports two STS operations: generate and validate.

When sending a transaction that includes a SAML header, Toolkit will first send a transaction to the STS to retrieve a SAML Assertion of the requested type. That assertion is inserted into the Document Sharing transaction.

When a Toolkit simulator is configured to require SAML and no SAML assertion is included then a SOAP Fault is returned.

When a Toolkit simulator receives a SAML assertion it forwards the assertion to Gazelle STS for validation. If validation fails then a SOAP fault is returned to the simulator caller.  If validation does not fail then processing of the transaction proceeds.

![SAML Sim Config](SAMLSimConfig.png)

# Developer Notes

## Gazelle Endpoint
https://gazelle.ihe.net/picketlink-sts?wsdl

There are different queries you can do (with links to samples) : 

* <a href="saml-cancel.xml">Issue</a>
* <a href="saml-renew.xml">Renew</a>
* <a href="saml-validate.xml">Validate</a> 
* <a href="saml-cancel.xml">Cancel</a>

The username field is linked to the type of SAML header that you get.

## Design - Test Client

The inclusion of a SAML header in a request message sent by the test client is triggered by the parameter $saml-type$. If this parameter is missing or has null or "" value then no SAML header is generated.  If it is present it shall have the value of one of the usernames defined in the Gazelle STS service.

If a SAML header type is specified, then:

* a SAML header will be fetched from the STS service
* the SAML header is inserted in the SOAP header
* the transaction is sent

## Design - Simulator

If a SAML header is received in the SOAP header of a transaction the STS service will be called to validate it.  If the validation fails then the transaction fails.  We need to look up whether a failure is reported in a SOAP Fault or a RegistryResponse (I think it is a SOAP Fault).

All Simulators corresponding to SOAP messages will have added a new configuration parameter, _SAML_Required_.  If true and no SAML header is present then an error is returned. The default value of this configuration parameter is false.

## Communicating with Gazelle STS

The Gazelle STS service endpoint certificate is required to be trusted by Toolkit for the SAML Assertion feature to be functional. A copy of the truststore that ships with toolkit is located in <xdstoolkit-webapp-dir>\WEB-INF\classes\gazelle\gazelle_sts_cert_truststore.jks. By default, the store password is "changeit" and it contains the certificate of the Gazelle STS service that is to be used at a Connectathon. Another alternative is to use the -Djavax.net.ssl.trustStore Java system property that points to a truststore of your choice.

Gazelle offers a Web Service (SOAP) interface for requesting/validating SAML Assertions.  We will not be using Axis2 for this.  Instead we will use raw HTTP but include the necessary SOAP stuff as content in the HTTP request. 

There is currently in the test client a StsTransaction test step instruction, essentially a HttpTransaction class under the covers, that can be configured in a test plan.  An example of its use can be found in <a href="https://github.com/usnistgov/iheos-toolkit2/tree/develop/xdstools2/src/main/webapp/toolkitx/testkit/examples/GazelleSts">https://github.com/usnistgov/iheos-toolkit2/tree/develop/xdstools2/src/main/webapp/toolkitx/testkit/examples/GazelleSts</a>.

This test plan contains two sections. The "samlassertion-issue" section should be used to initiate the request to Gazelle from the test client.  To validate an assertion, use the "samlassertion-validate" section. For more guidance, you may refer to the Spock test specification: https://github.com/usnistgov/iheos-toolkit2/blob/develop/it-tests/src/test/groovy/gov/nist/toolkit/itTests/xds/saml/StsSamlAssertionSpec.groovy.

## Additional Gazelle Documentation

<a href="https://gazelle.ihe.net/content/sts">https://gazelle.ihe.net/content/sts</a>

<a href="https://docs.google.com/spreadsheets/d/18dG9yKJizxOBQl8JKiTr2_OPHGhgRd-4Ue0NBNHWC60/edit#gid=0">https://docs.google.com/spreadsheets/d/18dG9yKJizxOBQl8JKiTr2_OPHGhgRd-4Ue0NBNHWC60/edit#gid=0</a>
