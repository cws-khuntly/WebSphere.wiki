---
date: 2025-05-08 14:15:35
created: 2025-05-08 14:15:31
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP AuditService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP AuditService

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: audit.logging.class

  \- Value: com.ibm.wps.services.audit.logging.impl.AuditLoggingImpl

  \- Name: audit.logFileName

  \- Value: Fully qualified path to the log file

   \- Example: /opt/IBM/WebSphere/profiles/PortalProfile/logs/WebSphere\_Portal/audit.$APPSERVER\_NAME-$CREATE\_TIME.log

  \- Name: audit.showTransactionID.enable

  \- Value: true

  \- Name: audit.projects.enable

  \- Value: true

  \- Name: audit.groupEvents.enable

  \- Value: true

  \- Name: audit.userEvents.enable

  \- Value: true

  \- Name: audit.portletEvents.enable

  \- Value: true

  \- Name: audit.roleEvents.enable

  \- Value: true

  \- Name: audit.roleBlockEvents.enable

  \- Value: true

  \- Name: audit.ownerEvents.enable

  \- Value: true

  \- Name: audit.resourceEvents.enable

  \- Value: true

  \- Name: audit.externalizationEvents.enable

  \- Value: true

  \- Name: audit.userInGroupEvents.enable

  \- Value: true

  \- Name: audit.webModuleEvents.enable

  \- Value: true

  \- Name: audit.domainAdminDataEvents.enable

  \- Value: true

  \- Name: audit.designerDeployServiceEvents.enable

  \- Value: true

  \- Name: audit.impersonationEvents.enable

  \- Value: true

  \- Name: audit.taggingEvents.enable

  \- Value: true

  \- Name: audit.ratingEvents.enable

  \- Value: true

  \- Name: audit.projectPublishEvents.enable

  \- Value: true

  \- Name: audit.customevents.enable

  \- Value: true

  \- Name: audit.vanityURLEvents.enable

  \- Value: true

Navigate back to WP SearchConfigService

Click "OK"

Save changes