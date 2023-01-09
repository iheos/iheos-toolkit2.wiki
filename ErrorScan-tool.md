Use the gov.nist.toolkit.testengine.engine.ErrorScan Java class main method to identify metadata schema validator issues or testplan errors. Program may require some static variable adjustments to limit the scope of the tool.

The tool is run from a IJ IDE run configuration with the xdstools2 module as its classpath.

## Program arguments

### Testkit path 
Example \iheos-toolkit2\xdstools2\src\main\webapp\toolkitx\testkit 

### Stop after N failures 
-1 No limit

### Stop after N successes 
-1 No limit

### Transaction
Select one transaction:
ImagingDocSetRetrieveTransaction,FhirCreatePatientTransaction,HttpTransaction,WADOTransaction,XmlDetailTransaction,FhirReadTransaction,DirectTransaction,RmuTransaction,RdTransaction,IGRTransaction,RegisterODDETransaction,NullTransaction,XCRmuTransaction,GenericTransaction,MuTransaction,ProvideDocumentBundleTransaction,ImgDetailTransaction,MPQTransaction,FhirCreateTransaction,ImagingDocSetRigRetrieveTransaction,PatientMoveTransaction,PatientIdentityFeedTransaction,RemoveMetadataTransaction,ImagingDocSetIigRetrieveTransaction,XcpdTransaction,SimpleTransaction,RegisterTransaction,XCRTransaction,XDRProvideAndRegisterTransaction,StoredQueryTransaction,RetrieveTransaction,ProvideAndRegisterTransaction,StsTransaction,IGQTransaction,XCQTransaction,MhdClientTransaction

### Create input file for the MetadataCollectionToMetadata with program parameters 
\temp\bulkParameters.txt

Metadata files that have schema problems can be fixed using the [gov.nist.toolkit.xdstools2.server.MetadataCollectionToMetadata main method tool](https://github.com/usnistgov/iheos-toolkit2/wiki/MetadataCollectionToMetadata-tool---Convert-Testkit-Metadata-files-from-v2.1-to-v3) supplying this file as its input parameters.