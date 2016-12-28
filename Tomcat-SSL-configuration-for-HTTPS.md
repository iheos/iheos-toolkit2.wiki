## Configure Application and Tomcat for an HTTPS connection

There is two step in implementing a secured https connection for the application with tomcat, using SSL.

First of all, you need a certificate. The best would be to get a signed certificate from a valid CA (Certificate Authorities) or you can create a self-signed certificate, which are not suited for production purpose.

For a demonstration purpose, we will be using a self-signed certificate.

**Create a self-signed certificate with java keytool:**

`	
$JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA
  -keystore /path/to/my/keystore		
`


The second step is to configure your tomcat server to enable both HTTPS and use the certificate mentioned previously. First, uncomment the "SSL HTTP/1.1 Connector" entry in $CATALINA_BASE/conf/server.xml and modify as follow.

**Define a Java (JSSE) connector:**

    <!-- Enable port redirect from 8080 to 8443 -->
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />

    <!-- Define a SSL/TLS HTTP/1.1 Connector on port 8443
         This connector uses the NIO implementation that requires the JSSE
         style configuration. When using the APR/native implementation, the
         OpenSSL style configuration is required as described in the APR/native
         documentation -->
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" keystoreFile="path/to/your/keystore" keystorePass="changeit"/>


Be careful to change the value of keystoreFile and keystorePass attributes accordingly to your configuration.


In our case, don't forget to also add another connector to handle TLS for the toolkit. As follows for example:

    <Connector port="9443"
           maxThreads="150" minSpareThreads="25" maxSpareThreads="75"
           enableLookups="false" disableUploadTimeout="true"
           acceptCount="100" debug="0" scheme="https" secure="true"
           clientAuth="true" sslProtocol="TLS" SSLEnabled="true"
           ciphers="TLS_RSA_WITH_AES_128_CBC_SHA, SSL_RSA_WITH_3DES_EDE_CBC_SHA"
       keystoreFile="/path/to/your/keystore/keystore"
           keystorePass="changeit" 
       truststoreFile="/path/to/your/keystore/keystore"
           truststorePass="changeit" />

Note that the certificates (keystore) for these two connectors can be but are not necessarily the same.


Finally, the last step is to configure the security constraints for the application (toolkit) in the web.xml file to create an auto-redirect from http to https.

**Security constraints configuration in web.xml:**

    <!-- Require HTTPS for everything except /img (favicon) and /css. -->
    <security-constraint>
        <web-resource-collection>
            <web-resource-name>HTTPSOnly</web-resource-name>
            <url-pattern>/*</url-pattern>
        </web-resource-collection>
        <user-data-constraint>
            <transport-guarantee>CONFIDENTIAL</transport-guarantee>
        </user-data-constraint>
    </security-constraint>
    <security-constraint>
        <web-resource-collection>
            <web-resource-name>HTTPSOrHTTP</web-resource-name>
            <url-pattern>*.ico</url-pattern>
            <url-pattern>/img/*</url-pattern>
            <url-pattern>/css/*</url-pattern>
            <url-pattern>/sim/*</url-pattern>
        </web-resource-collection>
        <user-data-constraint>
            <transport-guarantee>NONE</transport-guarantee>
        </user-data-constraint>
    </security-constraint>

For more informations on any of these steps (for example, on how to import a certificate from a CA) please check the references.

### Important note:

As long as the security constraints are present in the web.xml, the SuperDevMode does not work (in IntelliJ) and this is a normal behavior. Https is just not supported by the GWT SuperDevMode. There is however a solution that's supposed to work with the regular GWT DevMode. The only solutions for us are to also build the war, to comment out the security-constraint all the time except for deployment, or to change the CONFIDENTIAL transport-guarantee to NONE when we don't intend to deploy to production. Another possible solution might be to create a second web.xml.


### References:

How to configure SSL connector in Tomcat: http://tomcat.apache.org/tomcat-6.0-doc/ssl-howto.html#Configuration

Specifying security constraints in J2EE application: https://docs.oracle.com/cd/E19798-01/821-1841/bncbk/index.html