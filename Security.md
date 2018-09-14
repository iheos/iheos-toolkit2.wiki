# Protocol Summary
XDS Toolkit supports three types of IHE transactions. We list two HTTP based protocols separately because the Toolkit software implementation differs.
* HTTP(S) / SOAP transactions that support IHE XDS
* HTTP(S) / simple GET transactions that support DICOM WADO
* HL7 Minimum Lower Layer Protocol (MLLP) to send/receive HL7 V2 ADT messages.

The two HTTP based transactions can be tested in toolkit using plain HTTP as well as HTTPS. The HL7 MLLP transactions are only supported using straight TCP. There is no TLS implementation included for HL7 V2 transactions.

# Socket Level Security

## Implementation Overview

Toolkit is designed to both initiate and accept HTTPS transactions. Inbound HTTP and HTTPS transactions are sent to the Tomcat servlet container and then delivered to the Toolkit software. That means that all HTTPS handshaking is managed by the Tomcat server and is not directly controlled by Toolkit software.

Outbound HTTP and HTTPS transactions are initiated by Toolkit using Java code. That Java code uses different methods of creating the HTTPS connection internally, but the configuration remains the same. The internal differences are due to the library used to manage SOAP connections that is not used for the WADO transactions. As mentioned, both types of outbound HTTPS connections use the same configuration mechanism to control TLS socket parameters.

## Configuration Overview
SSL/TLS configuration for Tomcat is found in the Tomcat conf/server.xml file. There is a <Connector> element that has a number of attributes for configuring an inbound connection. An abbreviated example is:
`<Connector port="8483" maxThreads="150" ...../>`

The attributes that are of interest and need to be configured are:

| Attribute | Value | Comment |
|-----------|-------|---------|
|scheme     |https  |         |
|secure     | true  |         |
| clientAuth | true |         |
| SSLEnabled | true |         |


## Tomcat HTTPS Configuration Sidenotes