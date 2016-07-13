## Accessing the Gazelle Nexus server

Components of toolkit are kept in the Gazelle Nexus server and this server is in the build configuration for toolkit. 

The server runs on https.  It can be browsed at 
[https://gazelle.ihe.net/nexus/#view-repositories;snapshots~browseindex](https://gazelle.ihe.net/nexus/#view-repositories;snapshots~browseindex)

This works because your browser will ask you whether you trust this server and if you do it will save the server's cert in your browser trust store. To access Nexus from Java requires that your Java installation also trust the certificate on this server.  To add this certificate to your Java truststore (aka cacerts) use the following command line commands (Linux or Mac - I tested them on a Mac.  I cannot help with Windows).

Gazelle Nexus server has a cert issued by Let's Encrypt which is updated frequently.  If we set up the trust referencing this cert we would have to update every 3 months.  Instead we trust the the Let's Encrypt intermediate certificate.  For more information on this see the Let's Encrypt site [here](https://letsencrypt.org/certificates/).

    #!/bin/bash
    # Update cacerts so maven builds using gazelle.net will work
    
    export JAVA_HOME=$(/usr/libexec/java_home)
    export JRE_LIB=$JAVA_HOME/jre
    
    # grab the Let's Encrypt intermediate certificate
    curl https://letsencrypt.org/certs/lets-encrypt-x3-cross-signed.pem > gazelle.pem
    #keytool -printcert -rfc -sslserver gazelle.ihe.net > gazelle.pem
    
    # insert it in the Java trust store
    # this step will challenge you for a password.  The keystore (cacerts) uses the 
    # default password   -   changeit.
    sudo keytool -importcert -file ./gazelle.pem -keystore $JRE_LIB/lib/security/cacerts
    
    # delete the cert from the file system
    rm gazelle.pem
 
