This document describes how to setup and use the copy of the Public Registry that is delivered as a Virtual Machine.  

At Connectathons I bring a small server running VMWare.  Under VMWare is three virtual machines called Red, Green, and Blue.  These are identical VMs that contain the Public Registry code and a current copy of XDS Toolkit. When I say identical I mean that Green and Blue were created by cloning Red which is always the master copy. 

The primary account name on the VM is bill and the home directory for this user holds most useful items:

bin - collection of shell scripts for starting/terminating key services

tomcat7 - tomcat which runs XDS Toolkit and the front half of the Public Registry

tomcat2 - tomcat which runs the back half of the Public Registry.

tmp/toolkit2 - 