---
date: 2025-05-08 14:38:16
created: 2025-05-08 14:27:30
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WCM WCMConfigService

Navigate to Resources -> Resource Environment -> Resource Environment Providers  
Change "Scope" from "All Scopes" to "Cluster=PortalCluster"  
Select WCM WCMConfigService  
Click "Custom Properties"  
Add the following values:  
 \- Name: connect.businesslogic.module.deletemultiplelibraries.remoteaccess  
 \- Value: false

 \- Name: connect.businesslogic.module.clearversions.remoteaccess  
 \- Value: false

 \- Name: connect.businesslogic.module.clearhistory.remoteaccess  
 \- Value: false

 \- Name: connect.businesslogic.module.ExportCacheSettings.remoteaccess  
 \- Value: fal