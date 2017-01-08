This test has been redesigned to use the XDS Toolkit instead of the Public Registry.  The vendor requirements are unchanged.

## Background

This is a no-peer test to run once against the NIST XDS Toolkit.

This test applies to both Document Consumer actors in the XDS.b profile and to Imaging Document Consumer actors in the XCA-I profile.  Either your XDS.b Consumer OR XCA-I Img Doc Consumer runs this test against the NIST XDS Toolkit.

The generic term "Doc Consumer" is used below to apply to both actors.

This tests the Doc Consumer's handling of homeCommunityID (see ITI TF-2:3.18.4.1.2.3.8 (for Stored Query) and 2.43.4.1.2 (for Retrieve Doc Set-b)). A Document Consumer can be configured to point to an Initiating (Imaging) Gateway instead of a Document Registry. 

### Query

Primary queries (that have Patient ID as a parameter such as FindDocuments) do not include homeCommunityId but the response will include homeCommunityId. Secondary queries (that do not include Patient ID such as GetDocuments) are required to include homeCommunityId as a parameter. If your Document Consumer uses GetDocuments then the homeCommunityId returned in FindDocuments must be present in the GetDocuments request.

### Retrieve 

If the query returned homeCommunityId in metadata then the Retrieve Document Set transaction must be issued to the Initiating (Imaging) Gateway for routing to the appropriate community. This is confusing in a Connectathon environment since the target Repository is directly available. The target community behind the Responding Gateway may be an XDS Affinity Domain or not.

## Instructions

You will test against two specific endpoints listed below. You can use either TLS or non-TLS for this test. These two endpoints represent an Initiating Gateway simulator running the the NIST XDS Toolkit.

You must execute one of the two options below.

### Option 1 - FindDocuments returning ObjectRef

1. Send FindDocuments Stored Query for ObjectRef to the Stored Query endpoint below. The ObjectRef will include the home attribute.
2. Send GetDocuments Stored Query for one of the returned ObjectRefs and include the home attribute (homeCommunityId) in the query.
3. Send Retrieve request including the home attribute in the request.
4. Find your GetDocuments event and your Retrieve event in the simulator log [here](http://xdstoolkit:9080/toolkit/Xdstools2.html#SimLog:cat__rg1/rep/ret/all). Once you have selected the event its URL will display at the top of the tool.
5. Copy the URL for the GetDocuments event and the Retrieve event into the Gazelle chat window labeling them (one query the other retrieve).


### Option 2 - FindDocuments returning LeafClass

1. Send FindDocuments Stored Query for LeafClass to the Stored Query endpoint below. The ExtrinsicObject returned will include the home attribute.
2. Send Retrieve request including the home attribute in the request.
3. Find your FindDocuments event and your Retrieve event in the simulator log [here](http://xdstoolkit:9080/toolkit/Xdstools2.html#SimLog:cat__rg1/rep/ret/all). Once you have selected the event its URL will display at the top of the tool.
4. Copy the URL for the FindDocuments event and the Retrieve event into the Gazelle chat window labeling them (one query the other retrieve).

## Endpoints

Stored Query endpoints

    http://xdstoolkit:9080/toolkit/sim/cat__ig/ig/igq
    https://xdstoolkit:9085/toolkit/sim/cat__ig/ig/igq

Retrieve Document Set endpoints

    http://xdstoolkit:9080/toolkit/sim/cat__ig/ig/igr
    https://xdstoolkit:9085/toolkit/sim/cat__ig/ig/igr

Test with this patient ID:   

    P20170106143728.2^^^&1.3.6.1.4.1.21367.2005.13.20.1000&ISO

Test participants:  After executing the test, use the Simulator Logs tool for the Initiating Gateway simulator [here](http://xdstoolkit:9080/toolkit/Xdstools2.html#SimLog:cat__rg1/rep/ret/all) :

    http://xdstoolkit:9080/toolkit/Xdstools2.html#SimLog:cat__rg1/rep/ret/all  

to find your queries (either FindDocuments for ObjectRef or FindDocumets followed by GetDocuments for LeafClass) and your Retrieve.  Once you select your message from the Messasge list, the permanent URL for this log will be displayed at the top of the tool. 

You can use the message filter to help find your messages. Enter your Document Consumer IP address into the box and hit _Filter_. 

Copy this URL into the Gazelle chat window for this test so the monitor can recall your log entry for review.

