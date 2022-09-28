# CAT specific configuration 
## XDS Toolkit
1. Comment off XDS-I actors from the standard XDS Toolkit conformance tab configuration file:
`/asbestos/tomcat/Toolkits/XdsToolkit/webapps/xdstools/toolkitx/tool-tab-configs/ConfTestsTabs.xml`

2. Create the `cat` test session using the following command (Toolkit must be started the first time to create the default test session)
`cp -r $EC_DIR/TestSessionMgmt/default $EC_DIR/TestSessionMgmt/precat`


## FHIR Toolkit (FTK)
1. Create the `cat` test session using the user interface
2. Lock the default test session and the default self-test channels using the `config.js` file by following instructions in the FTK home page 
3. Update the `service.properties` with the XDS Simulator API web address
4. Enable `patientServerBase` property and set it to the FHIR_RW server FHIR base, in service.properties
5. Run Test_Patients test collection against Default channel
6. Run Test_Patients_CAT test collection against the default__external_patient channel

# Publish Testing Tool URLs
## XDS Toolkit 
1. The responding gateway (registry repository) simulator endpoints should be published on the XDS Toolkit Home page:
Example:
`http://nist0.ihe-europe.net:8080/Xdstools2.html#Tool:toolId=SimConfig;env=default;testSession=cat;systemId=regreprg;`

2. Simulator log page bookmark link: (general page)
`http://nist0.ihe-europe.net:8080/xdstools/Xdstools2.html#Tool:toolId=New%20Simulator%20Logs;env=default;testSession=cat`

3. Edit the CAT tool links wiki page here: https://github.com/usnistgov/asbestos/wiki/CAT-Home
