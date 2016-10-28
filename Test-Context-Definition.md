The Test Context describes the environment that Conformance Tests run in.  It is managed by the Conformance Test Tool via the blue box on the right side of the screen. Changes can be made to the Test Context by clicking on the blue box.

All elements of the Test Context are managed in the Toolkit External Cache.  In the documentation that follows the location in the External Cache of the relevant element is labeled as ExternalCache:element (ExternalCache:TestLogCache for example where TestLogCache is a directory in the External Cache). The External Cache itself is a file system directory where Toolkit data and configurations are managed. 

### Environment
The Environment manages the codes configurations and client certificates. The codes configuration (codes.xml) (ExternalCache:environment/<environment-name>/codes.xml)

Toolkit can manage multiple environments. There is always a 'current environment' selected.  By default the environment name is 'default' which is automatically installed when Toolkit is started. The default environment contains the codes configuration used at IHE Connectathons, no client certificates, and no testkits.
