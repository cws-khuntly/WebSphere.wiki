---
date: 2025-05-08 14:18:59
created: 2025-05-08 14:18:55
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment / WCM WCMConfigService
---

## Authoring Servers

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WCM WCMConfigService

Click "Custom Properties"

Add/update the following values:

 \- For each new value, click "OK", and continue until each entry has been added.

  \- Name: connect.businesslogic.defaultcache

  \- Value: false

  \- Name: connect.businesslogic.module

  \- Value: web,default,ajpe,custom,syndication,mail,refreshallitems,memberfixer,clearversions,clearhistory,workflowcontrolchecker,itemdispatcher,synd,plutouploadfile,plutodownloadfile,workflowenablement

  \- Name: connect.businesslogic.module.memberfixer.autoload

  \- Value: false

  \- Name: connect.businesslogic.module.memberfixer.class

  \- Value: com.aptrix.pluto.security.MemberFixerModule

  \- Name: connect.businesslogic.module.memberfixer.remoteaccess

  \- Value: true

  \- Name: connect.moduleconfig.ajpe.contentcache.contentcacheexpires

  \- Value: REL 2H

  \- Name: connect.moduleconfig.ajpe.contentcache.defaultcontentcache

  \- Value: SECURED

  \- Name: defaultcache

  \- Value: false

  \- Name: defaultcontentcache

  \- Value: none

  \- Name: wcm.path.traversal.security

  \- Value: true

  \- Name: deployment.subscriberOnly

  \- Value: true

  \- Name: connect.connector.httpconnector.denyunknownhosts

  \- Value: true

  \- Name: connect.connector.httpconnector.hosts.${AUTHORING\_SERVER\_SHORT\_HOSTNAME}

  \- Value: true

  \- Name: connect.connector.httpconnector.hosts.${AUTHORING\_SERVER\_FQDN}

  \- Value: true 

Update the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: resource.maxUploadSize

   \- Current value: 16

   \- New value: 50

  \- Name: user.cache.enable

   \- Current value: false

   \- New value: true

  \- Name: versioningStrategy.AuthoringTemplate

  \- Name: versioningStrategy.Component

  \- Name: versioningStrategy.Content

  \- Name: versioningStrategy.Default

  \- Name: versioningStrategy.PortalPage

  \- Name: versioningStrategy.PresentationTemplate

  \- Name: versioningStrategy.SiteArea

  \- Name: versioningStrategy.Taxonomy

  \- Name: versioningStrategy.Workflow

   \- Current value: always

   \- New value: manual

Navigate back to WCM WCMConfigService

Click "OK"

Save changes