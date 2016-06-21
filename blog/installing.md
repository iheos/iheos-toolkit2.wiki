# Installing Toolkit

## Download

The downloads are found [here](http://ihexds.nist.gov/downloads.html). Grab the most recent.

## System set up

You will need Java version 7 or later and Tomcat version 7 or later.

## Install the WAR

The above download is for the WAR file for toolkit.  This should be installed in Tomcat by copying it to the webapps directory. Tomcat should open it immediately.  If not then restart Tomcat.

## Create the External Cache

The External Cache is an area on local disk that Toolkit uses for saving generated data.  This is a directory on the same machine as Toolkit.  The path to this directory should not contain any spaces or special characters. Create this directory now.  You will configure toolkit to use it in a later step.

## Launch Toolkit

If you just installed Tomcat for the first time and are running it on your desktop then the URL will be 

    http://localhost:8080/xdstools2

Host name and port may have to be adjusted if you have done something more elaborate.

When toolkit is opened it will complain about not finding the External Cache.  That gets configured next.

## Configure

At the top of the window is a link labeled Toolkit Configuration.  Open it.  It will challenge you for a password.  It is easy.  At a minimum you need to enter your local value for the path to the External Cache. If you type it wrong the Save button will verify so you will get feedback.

Other things you may want to configure...

If you are going to use simulators then you will need to enter a real hostname and port number where toolkit is running.  These get configured into the endpoints for simulators.

If you are going to use a Registry or Recipient simulator then you will need to allocate a few ports for Patient Identity Feed listener to use.  These are listed as Listener Port Range.

TLS configuration will be discussed separately.  It is a little more involved.
