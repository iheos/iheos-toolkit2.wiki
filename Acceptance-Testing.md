# Introduction
After installation and configuration of XDSTools in a tomcat environment, these are tests to run to check the configuration.

# Port Tests
## Web Server Port
Tomcat is configured to run at some port. The default port is 8080. The toolkit properties as an entry for that port number that needs to match the tomcat configuration. In addition, any firewall settings need to allow external systems to connect to that port.
1. Make sure the tomcat port and xdstools configuration port are using the same value.
In some settings, the tomcat port is obscured by an Apache front end/redirect. In order to check the tomcat port, you can point your web browser directly to the proper port. For example, this could be: `http://host:8080/xdstools4`.
   * If you are unsure if tomcat is listening on a particular port, use telnet on the server itself: `telnet localhost 8080`. If telnet makes a connection, you at least know that something is listening on that port.
2. Make sure that external systems can reach the specified port. This means you are checking both local firewall rules on the server and firewall rules established by the organization hosting the server. The best check for this is to use a web browser outside the server's network (i.e., from your own office) and connect to `http://host:port/xdstools4`. If this does not work, try the telnet trick listed above.

If you are not able to connect directly to the published port, this might be a security feature implemented by the organization hosting the tomcat server. Direct access to that port might allow someone to connect to `http://host:port` which would give them access to the tomcat console. The organization might only open `host:port` to specific IP addresses that are vetted for testing and not from your system.

## HL7 Listener Port
Each Document Registry simulator has an HL7 V2 listener. Each listener is created on a separate port. Port numbers are configured in the Toolkit Properties.
1. Use the web user interface to create a Test Session (say hl7).
1. In your Test Session, create a Document Registry simulator; use the value "reg" for Simulator ID.
1. Open the configuration for the new Registry simulator and make a note of the port for the HL7 listener.
1. Use telnet to connect to that port from the server itself (see syntax above). This will ensure that the HL7 listeners are started and the port is ready to accept a connection.

There should be no reason for the XDSTools software to receive an external HL7 V2 feed. There are no tests for Patient Identifier Sources. Therefore, there is no need to test the connection to the HL7 V2 listener from outside the server's firewall environment.

# Conformance Tests Runs
## Document Registry
1. Create a Test Session (alpha).
1. In that Test Session, create a Document Registry simulator. Use the value "sim-rr" for Simulator ID. The simulator name will be "alpha__sim-rr".
1. Select the Conformance Tests control and then Document Registry from the pane that is displayed.
1. Inside the Document Registry pane, activate the button to initialize the test environment.
1. Open the Test Context box. Make sure the proper Test Session (alpha) is selected. For the System Under test, select the Registry simulator you created above (alpha__sim-rr).
   * I have had some issues with the tools just after this step. I recommend you close the ConfTests tab at this point and then select the Conformance Tests control again.
1. Run the first Document Registry conformance test. That test should complete successfully and the test line turn green.
1. Assuming the step above worked, activate the button to run all of the tests. Each test will run in succession and the status should be green for each one.
1. Cleanup after the tests are completed:
   * Delete the registry simulator you created (alpha__sim-rr). You should use the Simulator Manager in the toolkit.
   * Delete the test logs for the registry tests. You will have to do this from the command line on the VM. Look in the TestLogCache folder in the XDSTools external cache. There will be a folder with the name of the test session you created (alpha). Remove that folder and everything under it. Note that the XDSTools software may create an empty session folder (alpha) because it has that context. To really remove that folder, you will need to stop tomcat, remove the folder, and restart tomcat.

## Document Repository
1. Create a Test Session (beta).
1. In that Test Session, create a Document Repository simulator. Use the value "sim-rep" for Simulator ID. The simulator name will be "beta__sim-rep".
1. Select the Conformance Tests control and then Document Repository from the pane that is displayed.
   * The system will open a window to ask you to enter Test Context. Select the repository simulator you created as the system under test. Make sure the proper test session is selected.
1. Inside the Document Repository pane, activate the button to initialize the test environment. Make sure you have the Reset option checked. This will direct the tools to send ADT messages to the supporting registry simulator. These ADT messages are needed for the test procedure.
1. Configure the Document Repository simulator you created to use the Document Registry simulator created when you initialized the test environment.
   * In the simulator tab, edit the Document Registry simulator and copy the HTTP URL for the **Register endpoint**.
   * Edit the Document Repository simulator; paste the value you just copied into the **Register endpoint** for this repository simulator.
1. Run the first Document Repository conformance test. That test should complete successfully and the test line turn green.
1. Assuming the step above worked, activate the button to run all of the tests. Each test will run in succession and the status should be green for each one.
1. Cleanup after the tests are completed:
   * Delete the repository simulator you created (beta__sim-rep). You should use the Simulator Manager in the toolkit.
   * Delete the test logs for the registry tests. You will have to do this from the command line on the VM. Look in the TestLogCache folder in the XDSTools external cache. There will be a folder with the name of the test session you created (beta). Remove that folder and everything under it. Note that the XDSTools software may create an empty session folder (beta) because it has that context. To really remove that folder, you will need to stop tomcat, remove the folder, and restart tomcat.

## Initiating Gateway
1. Create a Test Session (gamma).

## Responding Gateway
1. Create a Test Session (delta).

## Imaging Document Consumer (theta)
1. Create a Test Session (theta).
   * Do not create any simulators by hand.
   * Do create a system using the xdstools software. Call it theta_idc_sut.
1. Select the Conformance Tests control. Do not open the Imaging Document Consumer tab yet.
1. Open the Test Context box (upper right). Make sure the proper test session (theta) is selected. More importantly, select theta_idc_sut as the system under test. Click on the Assign button and then close the window.
1. Open the Imaging Document Consumer tab. This action will direct the software to automatically create the orchestrated environment, including send KOS objects to the Document Repository/Registry simulator.
1. You will now simulate the Imaging Document Consumer performing retrieve functions.
1. Perform queries needed for test 4831.
   * Select "Find Documents" under Queries & Retrieves.
   * In that pane, select the Document Registry that was created as part of the environment (theta_rr).
   * Paste this value in for patient ID: IDCAD001-a^^^&1.3.6.1.4.1.21367.2005.13.20.1000&ISO
   * Activate the Run button. That will send a stored query with this patient identifier.
   * Select Inspect Results after the query is complete. That will open the Inspector pane for this query.
   * Select "Action: Get Full Metadata for next 1". If this shows more than one document, an error has occurred during the orchestration step. There should be a single KOS object for this patient ID.
   * Expand "Documents" and then "DocumentEntry" and then retrieve the document (KOS).
## Imaging Document Source
1. This first step will require you to restart the Tomcat server that is hosting the XDSTools software. This is needed to signal the toolkit to read a folder with repository data that simulates the Imaging Document Source sending KOS objects to the repository simulator.
   * The file IDS-SelfTest.zip (look in /opt/Steve-files) contains KOS files and submission set data for two imaging studies.
   * In the Tomcat server, find the folder webapps/xdstools4/toolkitx/testkit/testdata-repository. Unzip IDS-SelfTest.zip here. It should create a folder named IDS-SelfTest.
   * Stop/restart the Tomcat server. The toolkit will locate this folder and allow you to use it to send test data to the Document Repository simulator.
1. Create a Test Session (epsilon).
   * Do not create any simulators by hand.
1. Select the Conformance Tests control and then Imaging Document Source from the pane that is displayed.
1. Inside the Initiating Imaging Document Source pane, activate the button to initialize the test environment.
   * The system will open a window to ask you to enter Test Context. Close that window without selecting anything. You will select context later.
1. Open the Test Context box. Make sure the proper Test Session (epsilon) is selected.
   * When the testing environment is created, an IDS simulator is automatically created. The name is $session__simulator_ids.
   * For the System Under test, select the IDS simulator that was automatically created (e.g., epsilon__simulator_ids).
   * Close the ConfTests tab.
1. You now have to simulate having an Imaging Document Source submit KOS objects for two separate imaging studies. This is where you will use the files extracted into the testdata-repository folder:
   * In the left flap of toolkit, select XDS Provide & Register.
   * When you are presented with the RepData tab:
      * Select Test Data Set: IDS-SelfTest
      * Patient ID: Enter X. The value is ignored.
      * SAML: Off.
      * use TLS: Not enabled.
      * Document Repository: Choose the simulator for your testing. This should be epsilon_rr.
   * Activate the Run button. You should see that this runs to success.
1. You should have closed the Conformance Tests tab in one of the steps above. Select that function again (Conformance Tests in the lower left flap) and then select Imaging Document Source. Do not perform any resets or initialize the testing environment; that would delete the contents of the Document Repository, including the KOS objects you sent.
1. Run Imaging Document Source conformance test 4801. The step Validate KOS should succeed, and the step Validate Metadata should fail. Click on the (red) assertions link for this test and examine the assertion details. The one assertion that fails should complain with a message like this:

   ```error KOS Metadata: incorrect Unique ID value found-[1.42.20170619222448.2] expected-[2.25.88856373888700706054397126014870969868] (stepId=ValidateMetadata)```  

   That means that the Imaging Document Source is supposed to use the DICOM SOP Instance UID of the KOS as the Unique Id in the metadata for the KOS. In the case of our example, we did not do that.  
1. Assuming that you see only a single error for test 4801, run test 4802 in the same fashion and examine the results. You should see a single error.
1. Assuming the step above worked, activate the button to run all of the tests. Each test will run in succession. Tests 4801 and 4802 will indicate errors; all other tests should run successfully and show a green bar.
1. After completing these tests, you should remove the report test data you added above. If this data is exposed to someone using the system, they could in theory use that data and claim that they sent it.
   * In the Tomcat server, find the folder webapps/xdstools4/toolkitx/testkit/testdata-repository.
   * Remove the folder named IDS-SelfTest.
   * Stop/restart the Tomcat server; I do this by rebooting the VM.

## Initiating Imaging Gateway
1. Create a Test Session (zeta).
   * Do not create any simulators by hand.
1. Select the Conformance Tests control and then Initiating Imaging Gateway from the pane that is displayed.
1. Inside the Initiating Imaging Gateway pane, activate the button to initialize the test environment.
   * The system will open a window to ask you to enter Test Context. Close that window without selecting anything. You will select context later.
1. Open the Test Context box. Make sure the proper Test Session (zeta) is selected.
   * When the testing environment is created, an IIG simulator is automatically created. The name is $session__simulator-iig.
   * For the System Under test, select the IIG simulator that was automatically created (e.g., zeta__simulator-iig).
   * I have had some issues with the tools just after this step. I recommend you close the ConfTests tab at this point and then select the Conformance Tests control again.
1. Run the first Initiating Imaging Gateway conformance test. That test should complete successfully and the test line turn green.
1. Assuming the step above worked, activate the button to run all of the tests. Each test will run in succession and the status should be green for each one.

## Responding Imaging Gateway
1. Create a Test Session (eta).
   * Do not create any simulators by hand.
1. Select the Conformance Tests control and then Responding Imaging Gateway from the pane that is displayed.
1. Inside the Responding Imaging Gateway pane, activate the button to initialize the test environment.
1. Open the Test Context box. Make sure the proper Test Session (eta) is selected.
   * When the testing environment is created, an RIG simulator is automatically created. The name is $session__simulator-rig.
   * For the System Under test, select the RIG simulator that was automatically created (e.g., eta__simulator-rig).
   * I have had some issues with the tools just after this step. I recommend you close the ConfTests tab at this point and then select the Conformance Tests control again.
1. Run the first Responding Imaging Gateway conformance test. That test should complete successfully and the test line turn green.
1. Assuming that test runs successfully, activate the button to run all of the tests. Each test will run in succession, and the results should show green bars for each test.
