---
date: 2025-05-08 14:18:25
created: 2025-05-08 14:18:19
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP PortletServiceRegistryService

Login to the ISC

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select "WP PortletServiceRegistryService"

Click "Custom Properties"

Click "New"

 \- For each new value, click "OK", and continue until each entry has been added

  \- Name: MyPortletServiceName

  \- Value: MyPortletServiceValue

Navigate back to WP PortletServiceRegistryService

Click "OK"

Save changes
