# ACP Workflow

It is likely the reader already understand the ACP workflow.
I am writing the sequence here as much as a check on our understanding.
If we have the worklow wrong, the test procedure will be wrong.

1. A client system, nominally the SSA, sends an XCPD query to a Responding Gateway (RG).
That XCPD query contains extra data in the SAML assertions that identifies one or more policies / consent documents that indicates the SSA has the right to retrieve data for the patient in queston.

2. That socket connection remains open.

3. The RG retrieves the policy / consent documents referenced in the XCPD request.
The RG uses some internal process to determine that the client (SSA) has the right to make this request.
If permission is denied, the RG will respond to the original request on that open socket with zero matching records.

4. In the case that permission is granted, the RG will respond to the original request on the original open socket with the patient record or records that match the XCPD parameters.

5. The same process repeats for the Document Query request that will follow.

6. The same process repeats for the Documment Retrieve request that will follow the Document Query.

## Items to Resolve
* The language above concerning the policy/consent documents is sloppy and needs to be cleaned up.

* I'm not sure I understand how the Responding Gateway that receives a Document Retrieve request will link that request to the right patient
The Document Retrieve request has one or more document IDs, but no patient IDs.
I will assume that is the problem of the RG and not something the testers need to resolve.

## Testing Issues
1. When Toolkit sends a request to a Responding Gateway, you could imagine that the RG may take some time to review the policy/consent documents before responding.
We have to be mindful of timeout issues.

# Toolkit Tests for ACP Workflow (Server Tests)
This is a general description.

1. For a given test patient, a Toolkit will be seeded policy/consent documents.
The endpoint for retrieving the document is made known to the test delegate, but the document identifiers do not need to be published in advance.
It would make some sense to provide the documents in advance so the test delegate could review them and configure the RG under test to accept them.

2. The Toolkit sends three requests to the RG.
Each request contains the reference information for the policy/consent documents.
These requets are:
   * XCPD
   * Query Document
   * Retrieve Document

3. The Toolkit will evaluate the responses to these transactions using normal Toolkit logic.
See details below.

4. The Toolkit then reviews the logs of the simulator that provides the policy/consent documents.
It needs to find at least one request for at least one of the documents (Retrieve Document).
Furthermore, the timestamp on the Retrieve Request has to be after the timestamp of the original XCPD transaction sent by the toolkit.
A Retrieve Document transaction that is before the XCPD transaction either came from an earlier test round (most likely) or from someone doing the retrieve by hand.

## Notes on Evaluation of RG Responses
1. The Toolkit now has the ability to use the Gazelle EVS to check the format of the XCPD response.