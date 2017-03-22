# Overview
You or someone else has installed and configured the xdstools software on a system for your use. You will use the web interface to test one or more actors in one or more domains, but there are some configuration items and directory structures to understand that will make you more efficient.

# Toolkit Properties
## Basic Access
The toolkit stores a number of properties in a file called toolkit.properties. These properties are available to you through the user interface.
1. Browse to the XDSTools web application. The URL will look something like this:
`http://hostname.org:port/xdstools4`
1. Select the toolkit configuration link (upper left corner) to view the toolkit properties:
[[figures/toolkit_configuration.png]]

1. When prompted for a password, the default password shipped with the xdstools software is "easy" (no quotes). Try that first. If that password works, you are done with this subsection.
1. If the default password does not work
   * Login to the server using ssh and a unix account:`ssh xxx@hostname.org`
   * Find the tomcat folder that is hosting the toolkit. Maybe just search for `xdstools4.war`
   * Examine the toolkit properties file: `webapps/xdstools4/WEB-INF/classes/toolkit.properties`
   * Find the entry for Admin_password. That should be the admin password for the xdstools software.
   * Use that password in the web user interface to open the properties. You should see the password in plain text in the user interface.

## Toolkit Properties Review
You will eventually want to understand all of the properties and review all of them. I am going to highlight some of the major values and what you should understand about them.

| Property         | Comment |
|------------------|---------|
| External Cache   | A folder on the server with data used and produced by toolkit. Separate explanation below. **Make sure this folder exists on the server.** |
| Toolkit Host     | This hostname is used when the toolkit builds URLs to publish as endpoints for services. It should match the hostname as known by the users of the toolkit. If this is an Internet resource, it needs to be a fully qualified domain name. For internal testing, advanced users may be able to use a simple host name. **Make sure the hostnames are consistent.** |
| Toolkit Port     | This is the port that Tomcat uses to run the application. Default Tomcat port is 8080, but you can use other values. You just have to match the Tomcat configuration and this value. This is the same port that will be part of the URL for simulator endpoints. That is, users will send SOAP and other HTTP based messages to this port. **Make sure the port listed in this field matches the Tomcat port.  If you are seeing the xdstools page through an Apache redirect, you have some additional work to do.** |
| Toolkit TLS Port | This is the TLS equivalent of Toolkit Port. **Validate this port.** |
| Default Environment | The toolkit supports multiple environments. That means different codes.xml tables and different certificates. This value gives the default value when toolkit is accessed through the web. There is a more complete explanation below. **Check that this folder exists in the $EXTERNAL_CACHE/environment.** |
| Listener Port Range | This is a range of TCP ports used for toolkit HL7 receivers. For example, a toolkit XDS Registry simulator includes an HL7 receiver to accept HL7 V2 ADT messages. As simulators are created, they take the next available port from this range. If you intend to have a lot of simulators on the system, you can increase the range. You also need to open firewall rules for these ports. |

# Folder Structure
The toolkit uses an external cache (mentioned above). If some of the folders/data do not exist when the toolkit starts, the software will create those. Verify that these exist in the external cache folder:
* ImageCache: Only needed if imaging tests are desired. Can be omitted if just doing standard XDS, XCA...
* TestLogCache: This folder will be used to store test results. Results are accessible through the web interface, but you can extract data from this area for issue tracking, history, ...
* actors: This folder is used to hold configuration information for each system under test. Each system under test will have a file that describes the configuration parameters for that system (endpoints for transactions).
* environment: This contains folders for different environment settings. When toolkit starts, it will create the folder **default** which is as the name implies. Most users will stick with this option. Other folders can be used to have separate environments. That implies a separate copy of codes.xml and separate certificates.
* simdb: The folder that contains data files for the simulators. Each folder under this heading contains data for a single simulator. Naming convention will be discussed later as part of an exercise.



