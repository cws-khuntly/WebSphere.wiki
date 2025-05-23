---
date: 2025-05-08 14:24:31
created: 2025-05-08 14:17:06
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP ConfigService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP ConfigService

Click "Custom Properties"

Add the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: application.lazystart

  \- Value: true

  \- Name: cache.dynamic.content.spot

  \- Value: false

  \- Name: com.ibm.wps.resolver.resource.DefaultWebAppBlackWhiteList.blacklist

  \- Value: WEB-INF/.\*

  \- Name: logout.user.onpublic

  \- Value: true

  \- Name: redirect.logout

  \- Value: true

  \- Name: redirect.logout.ssl

  \- Value: true

  \- Name: redirect.logout.url

  \- Value: /logout

  \- Name: resourceaggregation.cache.markup

  \- Value: true

Update the following values:

 \- For each updated value, click "OK", and continue until each entry has been added.

  \- Name: resourceaggregation.enableRuntimePortletCapabilitiesFilter

   \- Current value: true

   \- New value: false

 \- Name: host.name  
 \- Value: The fully-qualified domain name of the front-end site

 \- Name: host.name  
 \- Value: The fully-qualified domain name of the front-end site

Navigate back to WP ConfigService

Click "OK"

Save changes