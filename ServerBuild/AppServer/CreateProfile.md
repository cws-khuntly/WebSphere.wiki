---
date: 2025-05-08 13:17:47
created: 2025-05-08 13:17:35
categories:
- WebSphere / Server Build / Application Server
---

## Create Server Profile

Login to the application server host via SSH

Export the WAS\_INSTALL\_ROOT variable:

WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the profile name variable:

PROFILE\_NAME=XXX

Export the server name variable:

SERVER\_NAME=XXX

Execute the following command:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -create \\

    \-templatePath ${WAS\_INSTALL\_ROOT}/profileTemplates/default -isDefault -applyPerfTuningSetting standard \\

    \-hostName $(hostname -f) -cellName $(hostname -s)Cell -nodeName $(hostname -s)Node -appServerNodeName dmgrNode \\

    \-profileName ${PROFILE\_NAME} -profilePath /opt/IBM/WebSphere/profiles/${PROFILE\_NAME} -serverName ${SERVER\_NAME}
