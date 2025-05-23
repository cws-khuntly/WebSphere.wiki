---
date: 2025-05-08 14:17:26
created: 2025-05-08 14:17:18
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP CommonComponentConfigService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP CommonComponentConfigService

Click "Custom Properties"

Update the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: cc.multipart.correlatehosts

   \- Current value: true

   \- New value: false

Navigate back to WP CommonComponentConfigService

Click "OK"

Save changes