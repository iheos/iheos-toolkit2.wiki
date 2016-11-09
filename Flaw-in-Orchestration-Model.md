I have found what I believe to be a flaw in model for coordination of testing between orchestration and the tests it supports

First the example.

The Registry tests have 6 "tests" used to initialize the orchestration.  Four of them send Patient Identity Feeds. The last two initialize the Registry with test data to support Stored Query testing. Once this "setup" is done then the real tests can be executed without concern.

The flaw.

The 6 initialization tests are actually tests themselves.  I have been calling them "initializations" but in fact they are testing the Registry implementation.  

In the past I have handed implementers a bag of tests and said go forth and do good things.  They made their own plan for the order of testing.  Given the additional automation in this tool we as tool developers have accepted some of the planning responsibility.

The initialization assumes that the Registry implementation can correctly process Patient Identify Feed and Register transactions.  Furthermore, if SAML and/or TLS are required (think Sequoia) then the initialization would be run with these features, possibly before the basics in these areas have been checked out.

The overall conformance tool is designed around a two stage testing approach: initialize and test.  What is missing is a third stage where the most primitive operations are verified. Of course this stage should be first.

If I were to rethink this today I would add these operations into this first stage for the Registry actor:

1. Send Patient Identity Feed
2. Send Register with the most simple content
3. Verify the registry content with a Stored query using only the simplest query (FindDocuments with minimal parameters).

The next change I would make would be to classify the rest of the tests in to further testing stages.  Each stage building upon the previous. This would require a new feature - the ability to declare test dependencies (we actually have that now) and to order the tests based on these dependencies (we don't have this now).  The current order of display is alphabetical which means it is consistent but slightly useless.

This brings up the wider discussion of how should we view conformance testing vs certification.  Certainly a different testing strategy is appropriate for each.  The new tool certainly targets certification and regression testing with its automation.  And, of course, a developer can still operate it manually for more refined operational control.

I am not planning any work around this set of ideas but discussion would be good.

