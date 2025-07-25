# Connectathon Search By Submission Set ID
This page is intended for Connectathon monitors who are instructed to query for and retrieve documents submitted by a Document Source actor.

Some Connectathon tests involving the submission of a document will use the Toolkit to search for and possibly retrieve that document.
The Connectathon tests mention searching by Submission Set ID (SSID) and/or SubmissionSet.uniqueID.
The Connectathon tests often contain these instructions or something similar:
![Connectathon Query by SSID](Connectathon_Query_by_SSID.png)

The Connectathon monitor will need that unique ID and the Document Registry that contains the document metadata.
If the monitor also knows the Document Repository that has stored the document, that information can be cross-checked in the steps below.

## Steps to Search by Submission Set ID

<table>
 <tr>
  <td>The left flap of the NIST Toolkit contains a collection of tools. Select the link for "Connectathon Tools"</td>
  <td><img src="Select_Connectathon_Tools.png" /></td>
 </tr>
</table>

The Toolkit will open a tab in the main panel.
Select the link with the label XDS.b_Doc_Source_Stores_Document.
![XDS.b_Doc_Source_Stores_Document](XDS.b_Doc_Source_Stores_Document.png)

The Toolkit will open another tab in the main panel with the label: Source Stores Document Validation.
![Source_Stores_Document_Validation.png](Source_Stores_Document_Validation.png)

This tool can be invoked with SAML assertions and/or use TLS communication.
Refer to test instructions to determine if those are needed.

1. Enter the value for the Submission Set uniqueID in the text box at the top
2. Select the appropriate Document Registry. The tool does not include a mechanism to search all Document Registry actors for this value.
3. The "Run" button will be enabled. Activate that button to initiate the query.

The screen capture below shows the output when a successful Query Document transaction has been completed followed by a successful Retrieve Document transaction.
The "Inspect Results" button at the top will open another tab that will display even more details and provide other actions.
Other red dots on the screen capture highlight summary information about the query and retrieve results.

![Query-Result.png](Query-Result.png)

The screen capture below shows the further detail that is availabale in the Results Inspector

![InspectResults-QueryRetrieve.png](InspectResults-QueryRetrieve.png)

## Monitor Instructions / Evaluation
1. You should use the tool as described above to search the specified Document Registry by Submission Set uniqueID.
2. If the result shows one Submission Set and the successful retrieve of that document, you will consider this exercise to have worked.
3. Failures include the Document Registry returning zero responses or multiple responses for the Submission Set uniqueID query.
4. The summary page shows that the Toolkit was able to retrieve the document from the Document Repository.
You are welcome to click on the Inspect Results button and use the inspector to view further metadata and/or see the document yourself.

## Participant Instructions
The Connectathon tests should tell you to enter the Submission Set uniqueID value and the name of the Document Registry with the document metadata.
Before submitting the Connectathon test to the monitor, please take a minute and perform the steps that are listed above.
If you are not able to complete the tests, then the monitor will not be able to complete them.
