Adding a transaction to toolkit involves the following steps. When a transaction gets added it is added to the test client so it can be generated towards a SUT. Next support for the transaction is added to the appropriate simulator on the server side.  This may include creating a new simulator if it does not already exist.  Note that the test client is not organized around actors, just transactions.  A test scenario might include the test client acting as several actors to accomplish the testing so any actor support in coded into the testplans.

Since this article is being written to support a developer building XCPD support, there are some extra hints in that direction.

## Build the Transaction definition
The transaction definition tells the test client how to code the transaction for sending and how the parameters the transaction can accept in the testplan.

Start by creating a transaction class (named *Transaction where * is your transaction name or acronym) in the package gov.nist.toolkit.testengine.transactions.  For XCPD this would be XcpdTransaction.  Since this is a query, the class should extend the class QueryTransaction.  Normally it would extend BasicTransaction. Look at the sourced for QueryTransaction to see the small extensions it makes.

BasicTransaction is an abstract which includes these abstract methods which must be defined:

    protected abstract String getRequestAction();
    protected abstract String getBasicTransactionName();
    protected abstract void parseInstruction(OMElement part) throws XdsInternalException, MetadataException;
    protected abstract void run(OMElement request) throws Exception;

### getRequestAction()

This defines the SOAP Action to be included in the SOAP header in the request.  

    protected String getRequestAction() {
        return "urn:ihe:iti:2007:RegistryStoredQuery";
    }

Obviously this example is taken from Stored Query.

### getBasicTransactionName()

This defines the transaction code - a concept only within toolkit.

    protected String getBasicTransactionName() {
	return "sq";
    }

Each transaction supported has a unique transaction code which is defined in two places, here in the test client and in the global enum TransactionType.  They must match. For details on building the new TransactionType entry see dedicated to that topic below.

### parseInstruction(OMElement part)


## Registering the test client implementation of the transaction

## Building the TransactionType enum entry

