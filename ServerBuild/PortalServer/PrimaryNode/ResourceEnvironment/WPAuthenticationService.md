---
date: 2025-05-08 14:23:33
created: 2025-05-08 14:23:23
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP AuthenticationService

Navigate to Resources -> Resource Environment -> Resource Environment Providers  
Change "Scope" from "All Scopes" to "Cluster=PortalCluster"  
Select WP AuthenticationService  
Click "Custom Properties"  
Add the following values:  
 \- Name: authentication.isLoginUrlActive

 \- Value: false