## Shell variables to be added to the login user shell profile (`~/.bash_profile`):
```
export CATALINA_HOME=/opt/ihe_tools/fhir_toolkit/asbestos/tomcat
export HAPIFHIR_BASE=$CATALINA_HOME/HapiFhir/base
export XTK_BASE=$CATALINA_HOME/Toolkits/XdsToolkit
export FTK_BASE=$CATALINA_HOME/Toolkits/FhirToolkit
export EC_DIR=$CATALINA_HOME/Toolkits/ExternalCache 
```

## Starting a toolkit Tomcat base 
-----------------------
```
export CATALINA_BASE=$XTK_BASE
mkdir $CATALINA_BASE/logs
> $CATALINA_BASE/logs/catalina.out
cd $CATALINA_HOME/bin
./startup.sh
```
## Stopping a toolkit Tomcat base
---------------
`./shutdown.sh`

## Starting XDS Toolkit, FHIR Toolkit, and HAPI FHIR server 
`cd $CATALINA_HOME/bin`
`./start.sh jre1.8` (jre1.8 is required only if Java 8 is used)

## Stopping all tools
`./stop.sh`
