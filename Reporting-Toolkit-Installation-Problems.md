We develop and test on MAC/OS, Windows, and Linux. Even with this we sometimes get problems with installations.  Most often on Windows machines. If Toolkit will not startup properly on your machine here is what to look for in the logs and what to report to us so we can identify the problem.

We need to know about your environment:  Operating system name and version, version of Tomcat, vendor and version of Java JDK. 

You need to supply us with the Tomcat logs.  These are found inside your Tomcat installation in a directory called *logs*. The details inside the *logs* directory varies by the OS you are running on. But, the files names that are important follow one or more of these naming conventions:

    catalina.out
    catalina.date.out
    localhost.out
    localhost.date.out
    stdout.out
    stdout.date.out

If your system has the versions without dates, please trim them down to just show todays material.  Otherwise they get very large.

Zip up these files and email them directly to me at bmajur@gmail.com.  Please do not send them to the mailing list. They tend to clog inboxes given their size.

## What to look for in the logs

Here are some key entries and what they mean. The examples shown are off my development machine.

    Initializing toolkit in SimServlet
    ...warHome is /Users/bill/Library/Caches/IntelliJIdea2016.2/gwt/toolkit2.f6be686/xdstools2.a2ef4ffe/run/www

Toolkit has started to initialize and location of the (possibly expanded) WAR file is shown.

    Loading toolkit properties from    /Users/bill/Library/Caches/IntelliJIdea2016.2/gwt/toolkit2.f6be686/xdstools2.a2ef4ffe/run/www/WEB-INF/classes/toolkit.properties

Location of toolkit.properties inside the WAR.