---
date: 2025-05-08 14:23:58
created: 2025-05-08 14:16:01
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP PumaStoreService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP PumaStoreService

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: store.puma\_default.filter.assertionFilter.classname

  \- Value: com.ibm.wps.um.AssertionFilter

  \- Name: store.puma\_default.userManagement.cacheMode

  \- Value: true

  \- Name: store.puma\_default.wim.cacheinvalidation.enabled

  \- Value: true

  \- Name: store.puma\_default.wim.cacheinvalidation.repositoryids

  \- Name: LDAP

 \- Name: store.puma\_default.disableACforRead  
 \- Value: false

Navigate back to WP PumaStoreService

Click "OK"

Save changes