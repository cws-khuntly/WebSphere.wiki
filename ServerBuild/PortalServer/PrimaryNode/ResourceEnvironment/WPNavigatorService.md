---
date: 2025-05-08 14:16:44
created: 2025-05-08 14:16:39
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP NavigatorService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP NavigatorService

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: public.expires

  \- Value: 3600

  \- Name: public.reload

  \- Value: 3600

  \- Name: remote.cache.expiration

  \- Value: 28800

Navigate back to WP NavigatorService

Click "OK"

Save changes