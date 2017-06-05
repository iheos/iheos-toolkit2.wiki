ExampleRestfulServlet - the FHIR server

    class ExampleRestfulServlet extends RestfulServer

and

    class RestfulServer extends HttpServlet implements IRestfulServer<ServletRequestDetails>

and
    
    class PatientResourceProvider implements IResourceProvider

Toolkit structure and HAPI structure are quite different.  HAPI is a server.  Toolkit is a collection of servers sitting behind a single servlet.  Each of these servers is called a simulator.  This structure requires more context be carried around than HAPI allows in its structure.  So, a hack is born.  It is the class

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

It relies on the fact that each request is managed on its own thread.  A thread has a thread ID which use as an index above. This is not so different from depending on a Request Context within the servlet standard.  

Our servlet, ExampleRestfulServlet has a method 

    void initializeRequestHandler(String requestFullPath)

which gets called at the start of each request.  After parsing the simulator endpoint, we

    SimTracker.setContext(new SimContext(simId));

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


