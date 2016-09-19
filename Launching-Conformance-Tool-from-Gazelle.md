The Conformance Test tool can be launched via URL.  This is intended to be used by Gazelle to coordinate the tool operation for the CAS environment.

In the URL is specified:

* Environment
* Test Session
* Actor Type

These concepts are nested.  Test Session is defined within the context of an Environment and an Actor implementation is tested within a Test Session. 

The Environment contains the code set used by Document Sharing metadata, aka the Affinity Domain design. The Environment also contains the certificate used when the toolkit represents a client actor such as Document Source.

The Test Session maps, for the purpose of CAS testing, to a session in Gazelle.  In toolkit a Test Session is a container for test results.  

The Actor Type specifies the tests to be presented to the user.  Once presented one or all of the tests may be run. Once the Conformance Tool is launched it operates independently of Gazelle although Gazelle can collect test results at a later time.

The values for Actor Type, taken from ActorType.java in toolkit are:

* xdrsrc - XDR Document Source
* reg - XDS Document Registry
* rep - XDS Document Repository
* odds - On Demand Document Source
* rec - XDR Document Recipient
* rg - XCA Responding Gateway
* ig - XCA Initiating Gateway
* cons - XDS Document Consumer
* ids - XDS-I Imaging Document Source
* rig - XCA-I Responding Imaging Gateway
* idc - XDS-I Imaging Document Consumer



Toolkit is launched and instead of the Home Tab being presented the Conformance Test Tool is displayed.  

What is left is the selection of the site/system under test.  I am assuming that its configurations have been loaded into toolkit so the issue is selection.

There are two approaches possible:

1) When the tool launch occurs, first time testing with this test session, no test session has been selected so the tool will prompt for it.  You can select it and continue.

2) Gazelle is instructed to tell toolkit via a REST call ahead of time what the system under test is for this test session.

I am tempted to do #1 for now and see if anyone complains. The REST thing just seems too ugly to use now that I'm this close.

Any opinions?

BTW, the syntax for the conformance tool launch is:

http://127.0.0.1:8888/Xdstools2.html#ConfActor:default/42/rep

Every thing before the # is the location of toolkit.

ConfActor is a keyword telling toolkit to launch the Conformance test tool and organize the test display by Actor (all tests for that actor are displayed.  None are selected. This was the closest thing to consensus last week.)

default is the Environment selection - must be configured into toolkit

42 is the Test Session which maps to the Gazelle Test Session per discussion last week.
rep is the code word for Document Repository.  This comes from ActorType.java of course.