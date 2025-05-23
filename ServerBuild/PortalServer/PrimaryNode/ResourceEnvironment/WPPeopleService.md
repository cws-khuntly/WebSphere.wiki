---
date: 2025-05-08 14:16:13
created: 2025-05-08 14:16:10
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP PeopleService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP PeopleService

Click "Custom Properties"

Update the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: pickerDisplayAttribute

   \- Current value: cn,displayName

   \- New value: cn,mail

  \- Name: pickerPeopleSearchAttribute

   \- Current value: cn,displayName,sn,givenName

   \- New value: uid,displayName,sn,sn

Navigate back to WP PeopleService

Click "OK"

Save changes