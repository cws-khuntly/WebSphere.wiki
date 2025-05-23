---
date: 2025-05-08 14:46:52
created: 2025-05-08 14:46:48
categories:
- WebSphere / Server Build / Portal Server / Remote Search Services / Configure Portal Search Services
---

## Create Search Service

Login to the WebSphere Portal Administration console

Select the "wrench" in the upper right corner

Navigate to Search Administration -> Manage Search

Select "Search Services"

Click "New Search Service"

 \- Service name: Remote PSE service EJB

 \- Search service implementation: Portal Search Service Tyoe

 \- Service Parameters:

  \- Add the following parameter:

   \- Name: CONFIG\_FOLDER\_PATH

   \- Value: /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/PortalServer/Collections/CollectionsConfig

  \- Update the follow variables:

   \- Name: PSE\_TYPE

   \- Value: ejb

   \- Name: EJB

   \- Value: ejb/com/ibm/hrl/portlets/WsPse/WebScannerLiteEJBHome

   \- Name: WORK\_MANAGER

   \- Value: wps/searchIndexWM

   \- Name: IIOP\_URL

   \- Value: [iiop://$](iiop://$){REMOTE\_SEARCH\_HOST}:${REMOTE\_SEARCH\_BOOTSTRAP\_PORT}

   \- Name: WORK\_MANAGER\_NAME

   \- Value: wps/searchIndexWM

   \- Name: DefaultCollectionsDirectory

   \- Value: /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/PortalServer/Collections/DefaultCollection

 \- Click "OK"