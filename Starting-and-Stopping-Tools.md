These instructions use shell variables described [here](https://github.com/usnistgov/iheos-toolkit2/wiki/Toolkit-Base-%28Tomcat-CATALINA_BASE%29-shell-environment-variables).

## Starting a Toolkit base 
-----------------------
```
export CATALINA_BASE=$XTK_BASE
mkdir $CATALINA_BASE/logs
> $CATALINA_BASE/logs/catalina.out
cd $CATALINA_HOME/bin
./startup.sh
```
## Stopping a Toolkit base
---------------
`./shutdown.sh`

## Starting XDS Toolkit, FHIR Toolkit, and HAPI FHIR server 
`cd $CATALINA_HOME/bin`

`./start.sh` (Java 9 or above)

`./start.sh jre1.8` (jre1.8 is required only if Java 8 is used)

## Stopping all tools
`./stop.sh`
