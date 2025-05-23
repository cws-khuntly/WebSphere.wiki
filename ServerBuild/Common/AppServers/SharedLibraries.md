---
date: 2025-05-08 14:19:31
created: 2025-05-08 14:19:23
categories:
- WebSphere / Server Build / Common Configuration / Application Servers
---

## Shared Libraries

Login to the ISC

Navigate to Environment -> WebSphere Variables

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Click "New"

 \- Name: SHARED\_LIB\_PATH

 \- Value: /path/to/libs

Click "OK"

Save changes

Add Shared Libraries

Navigate to Environment -> Shared Libraries

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Click "New"

 \- Name: SharedLibrary

 \- Classpath: ${SHARED\_LIB\_PATH}

Click "OK"

Save changes

Add Shared Library to WebSphere\_Portal Classloader

Navigate to Servers -> Server Types -> WebSphere Application Servers, and select the appropriate server

Under Server Infrastructure, expand Java and Process Management, and select Class loader

Select the configured classloader

Under Additional Properties, select Shared library references

Click "Add"

Add the SharedLibrary library

Click "OK"

Save changes
