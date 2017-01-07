This test has been redesigned to use the XDS Toolkit instead of the Public Registry.  The vendor requirements are unchanged.

## Special Instructions

This is a no-peer test to run once against the NIST Public Registry (local copy at Connectathon).

This test applies to both Document Consumer actors in the XDS.b profile and to Imaging Document Consumer actors in the XCA-I profile.  Either your XDS.b Consumer OR XCA-I Img Doc Consumer runs this test against the NIST Registry.

The generic term "Doc Consumer" is used below to apply to both actors.

This tests the Doc Consumer's handling of homeCommunityID (see ITI TF-2:3.18.4.1.2.3.8 (for Stored Query) and 2.43.4.1.2 (for Retrieve Doc Set-b)). A Document Consumer can be configured to point to an Initiating (Imaging) Gateway instead of a Document Registry. Primary queries (that have Patient ID as parameter such as FindDocuments) do not include homeCommunityId but response will include homeCommunityId. Secondary queries (that do not include Patient ID such as GetDocuments) are required to include homeCommunityId as a parameter. If your Document Consumer uses GetDocuments then the homeCommunityId returned in FindDocuments must be present in the GetDocuments request.

If the query returned homeCommunityId in metadata then the Retrieve Document Set transaction must be issued to the Initiating (Imaging) Gateway for routing to the appropriate community. This is confusing in a Connectathon environment since the target Repository is directly available. The target community behind the Responding Gateway may be an XDS Affinity Domain or not.

## Description

You will test against two specific endpoints. You can use either TLS or non-TLS for this test. These two endpoints represent an Initiating Gateway simulator running the the NIST XDS Toolkit.  

Stored Query

http://nist1:9080/tf6/services/xcaregistry
https://nist1:9085/tf6/services/xcaregistry
Retrieve Document Set
http://nist1:9080/tf6/services/xcarepository
https://nist1:9085/tf6/services/xcarepository
Test with this patient ID: NA and EU 2016 Connectathons:  

Patient ID:  P20170106143728.2^^^&1.3.6.1.4.1.21367.2005.13.20.1000&ISO

