**Configuration Mule**

Docker Image packaging for MuleESB http://www.mulesoft.org
Version: 3.81 

**How to use**

docker pull sciensa2/mule

**Usage**
For a simple application using 8081 port as HTTP

docker run -d -name myMuleInstance -P -v ~/myAppsDir:/opt/mule/apps -v ~/myLogsDir:/opt/mule/logs sciensa2/mule

**Noteworthy mount points**

Mount point	Description
/opt/mule/apps	Mule Application deployment directory
/opt/mule/domains	Mule Domains deployment directory
/opt/mule/conf	Configuration directory
/opt/mule/logs	Logs directory

**Exposed ports**

Port	Description
8081	Default HTTP port

This means only exposed port is 8081
