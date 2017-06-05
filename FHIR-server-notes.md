This FHIR server is based on the HAPI open source server.  These notes discuss how it was modified to link in toolkit and more specifically toolkit simulators.  First the high level view.

HAPI is a FHIR server.  Toolkit is a collection of servers.  We call those individual servers simulators.  They have their own context maintained in the external cache in simdb.  Here we are trying to convert HAPI to serve the same high level structure where the endpoint (URL) has within it coded the simulator identity.  So first a little HAPI.

We start with ExampleRestfulServlet which is, in the HAPI distribution, an example of their RestfulServer which itself extends HttpServlet. (ExampleRestfulServlet extends RestfulServer extends HttpServlet). We have to modify both ExampleRestfulServlet and the base RestfulServer to manage our simulator mappings.

The first issue to overcome is managing the SimId, the identifier for a specific simulator. There is no place in the RestfulServer to hide it.  So we introduce a hack. It is the class

    class SimTracker
        static Map<Long, SimContext> contextMap = new HashMap<Long, SimContext>();
        static public void setContext(SimContext cxt) {
            Long threadId = Thread.currentThread().getId();
            contextMap.put(threadId, cxt);
        }
        static public SimContext getContext() {
            Long threadId = Thread.currentThread().getId();
            return contextMap.get(threadId);
        }

It relies on the fact that each request is managed on its own thread.  A thread has a thread ID which is used as an index above. This is not so different from depending on a Request Context within the servlet standard.  

Nearly the first thing that happens at the start of an incoming request is that 

    ExampleRestfulServlet:initializeRequestHandler(String requestFullPath)

is called.  Here we capture the SimId off the URI and stash it using SimTracker:setContext(SimContext cxt).  SimContext contains the SimId.  Later when we need it we use SimTracker:getContext() to retrieve the SimId.  Obviously this could be used to manage more context than just SimId.

Next we must acknowledge that HAPI has a lot of magic going on related to managing Resource. The short story is that for each resource type managed by the server there is a class which looks like this:
    
    class PatientResourceProvider implements IResourceProvider

this class is linked to a resource type by the overridden method

    	@Override
	public Class<Patient> getResourceType() {
		return Patient.class;
	}

At system startup time HAPI scans known class that implement IResourceProvider, builds an instance and calls this method.  It maintains a table linking the name of the resource (actually the class) to the Provider.  The Provider contains all the actions you ask for on a resource.

So the 

where SimContext is a simple container for the simId. Later in 

    	@Read(version = true)
	public Patient readPatient(@IdParam IdDt theId) {

we

    	SimContext simContext = SimTracker.getContext();
	SimId simId = simContext.getSimId();

to get back the simId.  This could be expanded to carry any additional context (in SimContext).


and

    	@Create()
	public MethodOutcome createPatient(@ResourceParam Patient thePatient) {

and

    	@Search()
	public List<Patient> findPatientsByName(@RequiredParam(name = Patient.SP_FAMILY) StringDt theFamilyName) {

    	/**
	 * The getResourceType method comes from IResourceProvider, and must be overridden to indicate what type of resource this provider supplies.
	 */
	@Override
	public Class<Patient> getResourceType() {
		return Patient.class;
	}

and

    	@Read(version = true)
	public Patient readPatient(@IdParam IdDt theId) {

and

    	@Update()
	public MethodOutcome updatePatient(@IdParam IdDt theId, @ResourceParam Patient thePatient) {


