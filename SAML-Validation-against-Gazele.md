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

All Simulators corresponding to SOAP messages will have added a new configuration parameter, SAML_Required.  If true and no SAML header is present then an error is returned. The default value of this configuration parameter is false.

