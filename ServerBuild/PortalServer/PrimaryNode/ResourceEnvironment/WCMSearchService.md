---
date: 2025-05-08 14:17:57
created: 2025-05-08 14:17:54
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WCM SearchService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WCM SearchService

Click "Custom Properties"

Click "New"

 \- For each new value, click "OK", and continue until each entry has been added.

  \- Name: Searchservice.SearchSeed.excludeContentResourceTypeElement

  \- Value: true

Navigate back to WCM SearchService

Click "OK"

Save changes