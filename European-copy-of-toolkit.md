There is now a European copy of Toolkit available for TLS testing.  Thank you to the Gazelle team for installing this.

Toolkit is located at: [http://nist-toolkit.ihe-europe.net:8080/xdstools4/](http://nist-toolkit.ihe-europe.net:8080/xdstools4/) 

I have created an Repository/Registry simulator (similar to the functionality of the Public Registry server).  The details are:

V2 Patient Id listener (non-TLS)  

    host: nist-toolkit.ihe-europe.net  port: 5000

Provide and Register  

    https://nist-toolkit.ihe-europe.net:8443/xdstools4/sim/default__regrep/rep/prb
    http://nist-toolkit.ihe-europe.net:8080/xdstools4/sim/default__regrep/rep/prb

Register 

    https://nist-toolkit.ihe-europe.net:8443/xdstools4/sim/default__regrep/reg/rb
    http://nist-toolkit.ihe-europe.net:8080/xdstools4/sim/default__regrep/reg/rb

Retrieve

    https://nist-toolkit.ihe-europe.net:8443/xdstools4/sim/default__regrep/rep/ret
    http://nist-toolkit.ihe-europe.net:8080/xdstools4/sim/default__regrep/rep/ret

Stored Query 

    https://nist-toolkit.ihe-europe.net:8443/xdstools4/sim/default__regrep/reg/sq
    http://nist-toolkit.ihe-europe.net:8080/xdstools4/sim/default__regrep/reg/sq

repositoryUniqueId  

    1.1.4567332.1.2

The Registry does require a V2 Patient Identity Feed.  You can send it through your software or use the 
**Manage Patient IDs** tool.  If you use the tool, the registry name is *default__regrep*.

To view the logs for this simulator, open the **Simulator Logs** tool and select the *default__regrep* simulator.

## Data

I have loaded a single DocumentEntry to support simple tests.  The Patient ID is 

    P20170320002451.2^^^&1.3.6.1.4.1.21367.2005.13.20.1000&ISO

You may add others as you need to.
