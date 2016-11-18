The internal Test Kit, as supplied in the Toolkit installation, always matches the codes configuration defined by the Environment named *default*. This note defines how to automatically reconfigure the internal Test Kit for a new codes configuration.

# Default Environment

The default environment is supplied with the Toolkit installation.  It resides in the [[External Cache]] at

    environment/default/

A key element of an environment is the Codes Configuration defined by the file codes.xml

    environment/default/codes.xml

This configuration matches the content of the internal Test Kit, the one located in the WAR file that is supplied with Toolkit.

# Adapting the Test Kit to a different Codes Configuration

If your project uses a different Codes Configuration you can still use Toolkit if you generate a custom Test Kit to match your Codes Configuration. 

A Test Kit is a collection of tests.  A test contains one or more message templates. Message templates can include Document Sharing metadata and that metadata contains codes out of the default Codes Configuration.  To use these message templates they must be updated to match the Codes Configuration you are using.

A tool is included in Toolkit that does these things:

1. Makes a copy of the internal Test Kit
2. Updates the codes used in its message templates to match those defined in a selected Environment
3. Stores the updated Test Kit in the Environment 
4. This Test Kit is now found in your Test Search Path according to the rules defined in [[Managing Multiple Test Kits]].

More specifically the updated Test Kit is found as the default Test Kit in the selected Environment.

# Using the tool

Open the Toolkit Configuration tool

![Menu Toolkit Configuration](Menu-Toolkit-configuration.png)

At the bottom of the page you will find
 
![Configure Testkit](Configure-Testkit.png)

Select the Environment you wish to update and hit Run.  This will take a few minutes.  When it is done a list of messages will be displayed about the process.  If there are problems they will be noted in this list.

The *Reindex Test Kits* button updates the indexes used to find tests and associated them with Actors and Options.  If you create a new test in a private/external Test Kit and it does not show up where you expect it to use this button to rebuild the index. Unlike the red button in the movie Men in Black, it is always safe to push this button.