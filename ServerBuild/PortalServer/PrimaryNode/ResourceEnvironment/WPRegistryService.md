---
date: 2025-05-08 14:15:56
created: 2025-05-08 14:15:52
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP RegistryService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP RegistryService

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: bucket.transformation.interval

  \- Value: 28800

  \- Name: bucket.transformationapplication.interval

  \- Value: 28800

  \- Name: default.interval

  \- Value: 28800

Navigate back to WP RegistryService

Click "OK"

Save changes