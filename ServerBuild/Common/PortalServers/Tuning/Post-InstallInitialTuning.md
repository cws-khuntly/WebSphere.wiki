---
date: 2025-05-08 14:39:07
created: 2025-05-08 14:39:00
categories:
- WebSphere / Server Build / Common Configuration / Portal Servers / Tuning
---

## Post-install initial tuning

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WPS\_INSTALL\_ROOT variable:

declare -x WPS\_INSTALL\_ROOT="/opt/IBM/WebSphere/PortalServer"

Copy the following directory to the workspace:

cp -R ${WPS\_INSTALL\_ROOT}/installer/wp.config/config/TuningTask ${HOME}/workspace/WebSphere/PortalServer

Execute the following ConfigEngine task:

For base Portal nodes (subscriber-only servers):

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DTuningPropertiesDirectory=${HOME}/workspace/WebSphere/PortalServer/TuningTask \\

    \-DAuthoringServer=false -Ddeployment.subscriberOnly=true \\

    tune-initial-portal-performance

For vertical cluster members (subscriber-only servers):

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DTuningPropertiesDirectory=${HOME}/workspace/WebSphere/PortalServer/TuningTask \\

    \-DAuthoringServer=false -Ddeployment.subscriberOnly=true -DServerName=XXX \\

    tune-initial-portal-performance

For authoring servers:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DTuningPropertiesDirectory=${HOME}/workspace/WebSphere/PortalServer/TuningTask \\

   \-DAuthoringServer=true -Ddeployment.subscriberOnly=false \\

   tune-initial-portal-performance