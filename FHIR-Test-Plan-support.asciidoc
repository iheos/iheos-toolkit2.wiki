= FHIR Test Plan Support
:toc:

The test client FHIR support includes transaction for CREATE, READ, and SEARCH. Here we show the support code and examples.

== CREATE

=== TestPlan

A FHIR CREATE testplan looks like

[source,xml]
----
    <TestPlan>
      <Test>FhirTestClientCreate/create</Test>
      <TestStep id="create">
        <ExpectedStatus>Success</ExpectedStatus>
        <FhirCreateTransaction>
            <ResourceFile>patient.json</ResourceFile>
            <UrlExtension>/Patient</UrlExtension>
        </FhirCreateTransaction>
      </TestStep>
  </TestPlan>
----

* Test element - the value MUST be test-name/section-name
* FHirCreateTransaction - this runs the FHIR CREATE transaction
* ResourceFile - a JSON coded resource in the section directory (same directory as the testplan.xml file shown).  The CREATE operation can only encode a single resource so there is only one file and it only contains a single resource.  At the moment we only support JSON coding.
* UrlExtension - the FHIR server URL is composed of two parts - the Base Url (for the entire server) followed by a slash ('/') and then then name of the resource type (Patient).  UrlExtension is appended to the Base Url when creating the URL to use in the request.

=== Log File

log.xml looks like

[source,xml]
----
<TestResults status="Pass">
   <Time>20170711134519.861</Time>
   <Site>bill__myfhirsys</Site>
   <Xdstest2_version/>
   <Xdstest2_args/>
   <testkit_version/>
   <Test>FhirTestClientCreate/create</Test>
   <TestStep id="create" status="Pass">
      <ExpectedStatus>Success</ExpectedStatus>
      <FhirCreateTransaction step="create">
         <ResourceFile>/Users/bill/git/iheos-toolkit2/it-tests/target/test-classes/war/toolkitx/testkit/tests/FhirTestClientCreate/create/patient.json</ResourceFile>
         <Endpoint>http://localhost:8889/xdstools2/fsim/bill__myfhirsys</Endpoint>
         <AssignedPatientId/>
         <AssignedUids/>
         <AssignedSourceId/>
         <Reports>
            <Report name="Url">http://localhost:8889/xdstools2/fsim/bill__myfhirsys/Patient</Report>
            <Report name="FhirId">Patient/50c105f4-de23-4f01-9102-eb35cad4466f</Report>
            <Report name="Ref">http://localhost:8889/xdstools2/fsim/bill__myfhirsys/Patient/50c105f4-de23-4f01-9102-eb35cad4466f</Report>
         </Reports>
      </FhirCreateTransaction>
      <Assertions>
         <CompiledAssertion>[]</CompiledAssertion>
         <RawAssertionData>
            <Data/>
         </RawAssertionData>
         <AssertionCount>0</AssertionCount>
      </Assertions>
   </TestStep>
</TestResults>
----

* Endpoint - the FHIR Server Base URL used
* Report Url - the URL the request was sent to
* Report FhirId - the ID returned from the FHIR server - this is the ID that was assigned to the resource by the server
* Report Ref - URL reference to the resource on the FHIR server.  This is the value returned by the CREATE operation in the Location Header with the version information, if present, removed. This value can be used in an HTTP GET to retrieve the contents of the resource.
