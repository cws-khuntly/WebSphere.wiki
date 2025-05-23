---
date: 2025-05-08 14:53:49
created: 2025-05-08 14:53:43
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## Custom Resource Providers

Login to the ISC

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Click "New"

 \- Name: CustomProvider

 \- Click "Apply"

 \- Click "Referenceables"

  \- Click "New"

   \- Factory class name: Factory Class Name

   \- Class name: Class name

   \- Click "OK"

   \- Click "CustomProvider"

 \- Click "Resource environment entries"

  \- Name: Provider Entry Name

  \- JNDI name: Provider Entry Name

  \- Referenceables: Factory Class Name, ClassName

  \- Click "Apply"

  \- Click "Custom Properties"

   \- Add the following values:

    \- For each updated value, click "OK", and continue until each entry has been added.

     \- Name: Custom Property Name

     \- Value: Custom Property Value

     \- Click "Provider Entry Name"

   \- Click "OK"

   \- Click "CustomProvider"

   \- Click "OK"

Save changes