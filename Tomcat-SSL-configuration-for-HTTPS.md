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

    <!-- Define a SSL/TLS HTTP/1.1 Connector on port 8443
         This connector uses the NIO implementation that requires the JSSE
         style configuration. When using the APR/native implementation, the
         OpenSSL style configuration is required as described in the APR/native
         documentation -->
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" keystoreFile="conf/keystore" keystorePass="changeit"/>

Be careful to change the value of keystoreFile and keystorePass attributes accordingly to your configuration.

In our case, don't forget to add another connector to handle TLS for the toolkit. As follows for example:

    <Connector port="9443"
           maxThreads="150" minSpareThreads="25" maxSpareThreads="75"
           enableLookups="false" disableUploadTimeout="true"
           acceptCount="100" debug="0" scheme="https" secure="true"
           clientAuth="true" sslProtocol="TLS" SSLEnabled="true"
           ciphers="TLS_RSA_WITH_AES_128_CBC_SHA, SSL_RSA_WITH_3DES_EDE_CBC_SHA"
       keystoreFile="/Users/onh2/external_cache/environment/default/keystore/keystore"
           keystorePass="changeit" 
       truststoreFile="/Users/onh2/external_cache/environment/default/keystore/keystore"
           truststorePass="changeit" />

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