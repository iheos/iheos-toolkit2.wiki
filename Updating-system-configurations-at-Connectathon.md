There are two approaches to managing system configurations: Private and Connecatathon.

## Managing system configurations for private testing

Here Private testing means that Gazelle is not being used to manage system configurations.  Pre-Connectathon testing falls into this category.

In this environment the **Systems Configuration** tool is used to enter and maintain your configurations. From this tool you can create, edit and delete a system configuration.

## Managing system configurations at Connectathon

Here is where things get a little more complicated. 

All system configurations are entered into Gazelle before the event. If there are errors in these configurations they are fixed in Gazelle. Toolkit gets these configurations by loading them from Gazelle.  We do not edit system configurations in toolkit at Connectathon.  

If you have to update your system configuration after the start of Connectathon...

1. Edit the configuration in Gazelle
2. Make sure the item is labeled _approved_. Only approved items are loaded into toolkit.
3. In toolkit open the System Configuration tool.
4. Select your system.
5. Click the **Reload from Gazelle** button.
6. Review the log output generated.  If there are errors the fix your configuration in Gazelle and reload again.
7. If your test partner does not see your updated configuration in his view of toolkit, have him use the **Reload systems from server** button.
8. Never press the red button.


## What goes into a System Configuration