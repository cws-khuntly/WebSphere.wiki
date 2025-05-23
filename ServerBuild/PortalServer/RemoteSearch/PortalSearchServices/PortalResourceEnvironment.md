---
date: 2025-05-08 14:46:42
created: 2025-05-08 14:46:35
categories:
- WebSphere / Server Build / Portal Server / Remote Search Services / Configure Portal Search Services
---

## Configure Portal Resource Environment

Login to the ISC

Navigate to Resources -> Resource Environment -> Resource Environment Providers

Change "Scope" from "All Scopes" to "Cluster=PortalCluster"

Select "JCR ConfigService PortalContent"

Select "Custom Properties"

Add/modify the following values:

 \- Name: jcr.textsearch.PSE.type

 \- Value: ejb

 \- Name: jcr.textsearch.EJB.IIOP.URL

 \- Value: [iiop://$](iiop://$){REMOTE\_SEARCH\_HOST}:${REMOTE\_SEARCH\_BOOTSTRAP\_PORT}

 \- Name: jcr.textsearch.EJB.EJBName

 \- Value: ejb/com/ibm/hrl/portlets/WsPse/WebScannerLiteEJBHome

 \- Name: jcr.database.schema

 \- Value: jcr

Save changes

Select "WCM Search Service"

Select "Custom Properties"

Add/modify the following values:

 \- Name: SearchService.DateFormatString

 \- Value: MM dd yyyy HH:mm:ss z

 \- Name: SearchService.Siapi.EJB

 \- Value: ejb/com/ibm/hrl/portlets/WsPse/WebScannerLiteEJBHome

 \- Name: SearchService.Siapi.PSE.Type

 \- Value: ejb

 \- Name: SearchService.Siapi.IIOP\_URL

 \- Value: [iiop://$](iiop://$){REMOTE\_SEARCH\_HOST}:${REMOTE\_SEARCH\_BOOTSTRAP\_PORT}