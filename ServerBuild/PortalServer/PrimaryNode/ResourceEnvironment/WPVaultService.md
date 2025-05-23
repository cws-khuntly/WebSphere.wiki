---
date: 2025-05-08 14:24:12
created: 2025-05-08 14:24:03
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP VaultService

Navigate to Resources -> Resource Environment -> Resource Environment Providers  
Change "Scope" from "All Scopes" to "Cluster=PortalCluster"  
Select WP VaultService  
Click "Custom Properties"  
Add the following values:  
 \- Name: export.enforceSSL  
 \- Value: true