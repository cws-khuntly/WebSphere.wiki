---
date: 2025-05-08 12:55:14
created: 2025-05-08 12:55:09
categories:
- WebSphere / Server Build / Deployment Manager
---

## Portal Server augment

**NOTE**: These steps are not required if this deployment manager will not be hosting Portal server installations.

Login to the deployment manager host via SSH

Source setupCmdLine.sh:

/opt/IBM/WebSphere/profiles/dmgr/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the profile name:

declare -x PROFILE\_NAME="dmgr"

Unzip the Portal server augment files into the Deployment Manager:

unzip  /nfs/software/WebSphere/PortalServer/files/filesForDmgr.zip -d ${WAS\_INSTALL\_ROOT}

Move the workplace metadata file:

mv ${WAS\_INSTALL\_ROOT}/profiles/Dmgr01/config/.repository/metadata\_wkplc.xml ${USER\_INSTALL\_ROOT}/config/.repository/metadata\_wkplc.xml

Remove the created profile under ${WAS\_INSTALL\_ROOT}:

rm -rf ${WAS\_INTALL\_ROOT}/profiles/Dmgr01

Stop the deployment manager:

${USER\_INSTALL\_ROOT}/bin/stopManager.sh

Augment the profile:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -augment -profileName "${PROFILE\_NAME}" -templatePath ${WAS\_INSTALL\_ROOT}/profileTemplates/management.portal.augment

Start the deployment manager:

${USER\_INSTALL\_ROOT}/bin/startManager.sh
