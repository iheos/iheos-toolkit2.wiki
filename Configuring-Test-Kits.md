The internal Test Kit, as supplied in the Toolkit installation, always matches the codes configuration defined by the Environment named *default*. This note defines how to automatically reconfigure the internal Test Kit for a new codes configuration.

# Default Environment

The default environment is supplied with the Toolkit installation.  It resides in the [[External Cache]] at

    environment/default/

A key element of an environment is the Codes Configuration defined by the file codes.xml

    environment/default/codes.xml

This configuration matches the content of the internal Test Kit, the one located in the WAR file that is supplied with Toolkit.

# Adapting the Test Kit to a different Codes Configuration

If your project uses a different Codes Configuration you can still use Toolkit if you generate a custom Test Kit to match your Codes Configuration.  