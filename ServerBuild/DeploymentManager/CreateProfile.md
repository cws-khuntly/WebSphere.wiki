---
date: 2025-05-08 12:55:03
created: 2025-05-08 12:54:58
categories:
- WebSphere / Server Build / Deployment Manager
---

## Create profile

Login to the deployment manager host via SSH

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the profile name:

declare -x PROFILE\_NAME="dmgr"

Export the profile path:

declare -x PROFILE\_PATH="/opt/IBM/WebSphere/profiles"

Export the server name:

declare -x SERVER\_NAME="dmgr"

Turn off shell history:

set +o history

Execute the following command:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -create \\

    \-adminUserName wasadm -adminPassword \*\*\* -applyPerfTuningSetting standard -appServerNodeName dmgrNode -cellName dmgrCell \\

    \-dmgrAdminUserName wasadm -dmgrAdminPassword \*\*\* -dmgrProfilePath ${PROFILE\_PATH}/${PROFILE\_NAME} -enableAdminSecurity true \\

    \-hostName $(hostname -s) -isDefault -nodeName dmgrNode -profileName dmgr -profilePath ${PROFILE\_PATH}/${PROFILE\_NAME} -serverName dmgr \\

    \-serverType DEPLOYMENT\_MANAGER -templatePath ${WAS\_INSTALL\_ROOT}/profileTemplates/management

Turn on shell history:

set -o history
