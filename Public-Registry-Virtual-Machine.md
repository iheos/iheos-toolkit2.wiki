This document describes how to setup and use the copy of the Public Registry that is delivered as a Virtual Machine.  

At Connectathons I bring a small server running VMWare.  Under VMWare is three virtual machines called Red, Green, and Blue.  These are identical VMs that contain the Public Registry code and a current copy of XDS Toolkit. When I say identical I mean that Green and Blue were created by cloning Red which is always the master copy. 

## Download

The download is found [[here|http://ihexds.nist.gov/XdsDocs/vmware/]].

For now the only format offered is a raw copy (zipped) of the VMWare Fusion version 8.1 virtual machine.

## Installation

Unzip the download on your MAC.  Go VMWare Fusion, open the File menu -> Open  and select the PubReg.vmwarevm file.  You should be able to start the VM from the VMWare management window.

The primary account name on the VM is bill (password is gaithersburg) and the home directory for this user holds many useful items:

bin - collection of shell scripts for starting/terminating key services

tomcat7 - tomcat which runs XDS Toolkit and the front half of the Public Registry

tomcat2 - tomcat which runs the back half of the Public Registry.

tmp/toolkit2 - external cache (supports Toolkit)

tomcat7/webapps/ROOT/index.html - this is the server home page.  It resides at http://localhost:9080.  I will need to be updated for local events.  

# How To

## Configure network

This VM is Ubuntu Linux so there are many online guides for managing the system.  The network configuration is kept in the file /etc/network/interfaces.  As delivered it is configured with a static IP address which is appropriate given that it is a server. After network configuration changes the system should be rebooted to make changes take affect (sudo shutdown -r now)

## Start server

    cd ~/bin
    ./prup

## Stop server

    cd ~/bin
    ./prup

