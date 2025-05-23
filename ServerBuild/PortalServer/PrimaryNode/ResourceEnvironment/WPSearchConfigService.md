---
date: 2025-05-08 14:15:47
created: 2025-05-08 14:15:42
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP SearchConfigService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Node=<node name>"

Select WP SearchConfigService

Click "Custom Properties"

Copy all name/value pairs

Navigate back to Resource Environment Providers

Change "Scope" from "All Scopes" to "Node=<node name>"

Remove WP SearchConfigService

Click "OK"

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP SearchConfigService

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Add each name/value pair identified in the previous step

Navigate back to WP SearchConfigService

Click "OK"

Save changes