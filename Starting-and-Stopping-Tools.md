## Shell variables to be added to the login user shell profile (`~/.bash_profile`):
```
export CATALINA_HOME=/opt/ihe_tools/fhir_toolkit/asbestos/tomcat
export HAPIFHIR_BASE=$CATALINA_HOME/HapiFhir/base
export XTK_BASE=$CATALINA_HOME/Toolkits/XdsToolkit
export FTK_BASE=$CATALINA_HOME/Toolkits/FhirToolkit
export EC_DIR=$CATALINA_HOME/Toolkits/ExternalCache 
```

## Starting a toolkit base 
-----------------------
```
export CATALINA_BASE=$XTK_BASE
mkdir $CATALINA_BASE/logs
> $CATALINA_BASE/logs/catalina.out
cd $CATALINA_HOME/bin
./startup.sh
```
## Stopping Tomcat
---------------
`./shutdown.sh`
