---
date: 2025-05-08 14:19:51
created: 2025-05-08 14:19:41
categories:
- WebSphere / Server Build / Common Configuration / Application Servers
---

## JDBC Entries

Login to the ISC

Navigate to Resources -> JDBC -> JDBC providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Add Oracle JDBC Providers:

Click "New"

 \- Database type: Oracle

 \- Provider type: Oracle JDBC Driver

 \- Implementation type: Connection pool data source

 \- Name: Oracle Connection Pool Provider

 \- Classpath: ${ORACLE\_JDBC\_DRIVER\_PATH}/ojdbc8.jar

 \- Directory location for "ojdbc8.jar" which is saved as WebSphere variable ${ORACLE\_JDBC\_DRIVER\_PATH}: /usr/lib/oracle/23/client64/lib

 \- Click "Next"

 \- Click "Finish"

Save changes

[Create the J2C authentication aliases](onenote:#J2C Authentication&section-id={5A2B23FD-459E-41BA-8047-B07D4BBF2CB9}&page-id={DF709699-35EA-4EB3-B4D0-F9AC9923AEBF}&end&base-path=https://d.docs.live.net/695f42c59c29bbc9/Documents/WebSphere/Documentation/WebSphere/WebSphere/Portal%20Server%20Build.one)

Navigate to Resources -> JDBC -> JDBC providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select "Oracle Connection Pool Provider"

Click "Data sources"

Click "New"

 \- Data source name: "JDBC Entry"

 \- JNDI name: jdbc/mydbentry

Click "Next"

 \- URL: Appropriate JDBC URL for the Oracle datasource

Click "Next"

 \- Authentication alias for XA recovery: dmgrNode01/mydbuser

 \- Component-managed  authentication alias: dmgrNode01/mydbuser

 \- Mapping configuration alias: (none)

 \- Container-managed authentication alias: dmgrNode01/mydbuser

Click "Next"

Click "Finish"

Save changes

Update the datasource

Navigate to Resources -> JDBC -> JDBC providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select "Oracle Connection Pool Provider"

Select "Data sources"

Select "JDBC Entry"

Click "Connection pools"

 \- Change "Max Connections"

  \- Current value: 10

  \- New value: 100

 \- Change "Aged timeout"

  \- Current value: 0

  \- New value: 900

Click "OK"

Click "WebSphere Application Server data source properties"

 \- Change "Statement cache size"

  \- Current value: 10

  \- New value: 100

 \- Check "Validate new connections"

 \- Change "Number of retries"

  \- Current value: 100

  \- New value: 5

 \- Change "Retry interval"

  \- Current value: 3

  \- New value: 5

 \- Check "Validate existing pooled connections"

 \- Change "Retry interval"

  \- Current value: 0

  \- New value: 5

 \- Change "Validation options"

  \- Select "Validation by JDBC driver"

  \- Change "Timeout"

   \- Current value: None

   \- New value: 5

Click "OK"

Save changes
