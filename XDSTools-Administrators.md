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

