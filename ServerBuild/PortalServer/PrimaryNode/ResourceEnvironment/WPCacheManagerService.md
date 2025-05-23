---
date: 2025-05-08 14:17:37
created: 2025-05-08 14:17:33
categories:
- WebSphere / Server Build / Portal Server / Primary Node / WPS Resource Environment
---

## WP CacheManagerService

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select WP CacheManagerService

Click "Custom Properties"

Add the following values:

 \- For each new value, click "OK", and continue until each entry has been added.

  \- Name: cacheinstance.com.ibm.wps.ac.AccessControlUserContextCache.size

  \- Value: 6000

  \- Name: cacheinstance.com.ibm.wps.ac.ChildResourcesCache.lifetime

  \- Value: 28800

  \- Name: cacheinstance.com.ibm.wps.ac.CommonRolesCache.size

  \- Value: 33000

  \- Name: cacheinstance.com.ibm.wps.ac.ExternalOIDCache.lifetime

  \- Value: -1

  \- Name: cacheinstance.com.ibm.wps.ac.OwnedResourcesCache.enabled

  \- Value: false

  \- Name: cacheinstance.com.ibm.wps.ac.PermissionCollectionCache.lifetime

  \- Value: -1

  \- Name: cacheinstance.com.ibm.wps.ac.ProtectedResourceCache.lifetime

  \- Value: 14400

  \- Name: cacheinstance.com.ibm.wps.datastore.services.Identification.SerializedOidString.cache.size

  \- Value: 5000

  \- Name: cacheinstance.com.ibm.wps.model.factory.UserSpecificModelCache.size

  \- Value: 6000

  \- Name: cacheinstance.com.ibm.wps.pe.portletentity.lifetime

  \- Value: 28800

  \- Name: cacheinstance.com.ibm.wps.pe.portletentity.size

  \- Value: 45000

  \- Name: cacheinstance.com.ibm.wps.policy.services.PolicyCacheManager.lifetime

  \- Value: 43200

  \- Name: cacheinstance.com.ibm.wps.puma.CommonPrincipalCache.size

  \- Value: 30000

  \- Name: cacheinstance.com.ibm.wps.puma.DN\_OID\_Cache.size

  \- Value: 30000

  \- Name: cacheinstance.com.ibm.wps.puma.OID\_DN\_Cache.size

  \- Value: 5000

  \- Name: cacheinstance.com.ibm.wps.resolver.cor.cache.uri.size

  \- Value: 1149

  \- Name: cacheinstance.com.ibm.wps.resolver.data.cache.DataSourceCache.size

  \- Value: 8000

  \- Name: cacheinstance.com.ibm.wps.resolver.data.cache.FirstLevelDataSourceCache.size

  \- Value: 2003

  \- Name: cacheinstance.com.ibm.wps.resolver.resource.AbstractRequestDispatcherFactory.size

  \- Value: 200

  \- Name: cacheinstance.com.ibm.wps.resourceaggregator.ContributionsCache.size

  \- Value: 1007

  \- Name: cacheinstance.com.ibm.wps.services.vpmapping.HostnameToVirtualPortalIDCache.lifetime

  \- Value: -1

  \- Name: cacheinstance.com.ibm.wps.spa.parser.locale.FirstLevelLocalizationParserCache.size

  \- Value: 1009

  \- Name: cacheinstance.com.ibm.wps.spa.parser.skin.FirstLevelSkinParserCache.size

  \- Value: 1009

  \- Name: cacheinstance.com.ibm.wps.spa.parser.theme.FirstLevelThemeParserCache.size

  \- Value: 2003

  \- Name: cacheinstance.com.lotus.cs.services.UserEnvironment.size

  \- Value: 4500

  \- Name: cacheinstance.DigestCache.cache.size

  \- Value: 45000

Navigate back to WP CacheManagerService

Click "OK"

Save changes