---
date: 2025-05-08 14:16:59
created: 2025-05-08 14:16:52
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP GlobalThemeConfig

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP GlobalThemeConfig

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: behaviors.navigation.autoNavigateToNewPages

  \- Value: true

  \- Name: resources.css.oneui.system

  \- Value: blank

  \- Name: resources.css.oneui.v

  \- Value: blank

  \- Name: resources.theme.isDebug

  \- Value: false

  \- Name: resources.urls.help

  \- Value: blank

  \- Name: resources.urls.userManagement

  \- Value: blank

  \- Name: resources.urls.userManagementSecure

  \- Value: blank

Navigate back to WP GlobalThemeConfig

Click "OK"

Save changes