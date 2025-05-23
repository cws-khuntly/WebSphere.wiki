---
date: 2025-05-08 14:08:10
created: 2025-05-08 14:08:06
categories:
- WebSphere / Server Build / Portal Server / Secondary Node / Portal Profile
---

## Portal Profile

Login to the Portal host via SSH

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the profile name variable:

declare -x PROFILE\_NAME=XXX

Export the server name variable:

declare -x SERVER\_NAME=XXX

Create application server profile:

Turn off shell history:

set +o history

Create the profile:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -create \\

    \-templatePath ${WAS\_INSTALL\_ROOT}/profileTemplates/managed.portal -isDefault -applyPerfTuningSetting standard \\

    \-hostName $(hostname -f) -cellName ${HOSTNAME}Cell -nodeName ${HOSTNAME}Node -appServerNodeName dmgrNode

    \-profileName ${PROFILE\_NAME} -profilePath /opt/IBM/WebSphere/profiles/${PROFILE\_NAME} -startingPort 10012

Turn on shell history:

set -o history
