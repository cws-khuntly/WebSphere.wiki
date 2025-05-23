---
date: 2025-05-08 14:11:33
created: 2025-05-08 14:11:27
categories:
- WebSphere / Server Build / Portal Server / Primary Node / Change Portal URI
---

## Update Portal URI

Login to the Portal host via SSH

Export the profile name variable:

declare -x PROFILE\_NAME=XXX

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the deployment manager hostname:

declare -x DMGR\_HOSTNAME=XXX

Export the new context root:

declare CONTEXT\_ROOT=XXX

Create a working copy of the workplace database domain property file:

cp /nfs/software/WebSphere/PortalServer/properties/wkplc.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc.properties

Update the workplace property files to include the Deployment Manager hostname:

sed -i.$(date +"%d-%m-%Y\_%H-%M-%S").bk -e "s/WasRemoteHost=.\*/WasRemoteHost=${DMGR\_HOSTNAME}/" ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc.properties

Set file security:

chmod 600 ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc\_dbdomain.properties

Copy the resultant file to the Portal Config Engine:

cp ${HOME}/workspace/WebSphere/PortalServer/properties/ConfigEngine/wkplc.properties ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc.properties

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DValidationWpsContextRoot=${CONTEXT\_ROOT} -DValidationWpsDefaultHome=portal \\

    \-DValidationWpsPersonalizedHome=myportal -DValidationWsrpContextRoot=${CONTEXT\_ROOT}/wsrp \\

    validate-context-root

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh stop-portal-server

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DWpsContextRoot=${CONTEXT\_ROOT} -DWpsDefaultHome=portal \\

    \-DWpsPersonalizedHome=myportal -DWsrpContextRoot=${CONTEXT\_ROOT}/wsrp \\

    modify-servlet-path modify-servlet-path-portlets

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh stop-portal-server

Update the workplace property files to include the Deployment Manager hostname:

sed -i.$(date +"%d-%m-%Y\_%H-%M-%S").bk -e "s/WpsContextRoot=.\*/WpsContextRoot=${CONTEXT\_ROOT}/" ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc.properties

Copy the resultant file to the Portal Config Engine:

cp ${HOME}/workspace/WebSphere/PortalServer/properties/ConfigEngine/wkplc.properties ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc.properties

Stop the node agent and perform a nodesync:

${USER\_INSTALL\_ROOT}/bin/stopNode.sh

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879 -restart

${USER\_INSTALL\_ROOT}/bin/startServer.sh WebSphere\_Portal

Continue the URI change process:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh configure-nav-stateinfo-urls

[Create the webserver definitions](onenote:IHS.one#Create DMGR scripts&section-id={D79AD275-D189-4BDF-A625-A5FA484D7377}&page-id={02A863C1-410E-417F-8F7D-880E09899B61}&end&base-path=C:\Repositories\WebSphere\Documentation\WebSphere\WebSphere)

Resync:

${USER\_INSTALL\_ROOT}/bin/stopServer.sh WebSphere\_Portal

${USER\_INSTALL\_ROOT}/bin/stopNode.sh

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879 -restart

${USER\_INSTALL\_ROOT}/bin/startServer.sh WebSphere\_Portal

[Update the Web Resources v70 Library](onenote:#Update Web Resources library&section-id={5A2B23FD-459E-41BA-8047-B07D4BBF2CB9}&page-id={5DEA8216-CB78-4E30-A2DE-5DA8484E72A0}&end&base-path=https://d.docs.live.net/695f42c59c29bbc9/Documents/WebSphere/Documentation/WebSphere/WebSphere/Portal%20Server%20Build.one)

[Update Portal search collections](onenote:#Update Portal search collections&section-id={5A2B23FD-459E-41BA-8047-B07D4BBF2CB9}&page-id={DECB1732-1E0C-4886-A192-EF6567A2AEFB}&end&base-path=https://d.docs.live.net/695f42c59c29bbc9/Documents/WebSphere/Documentation/WebSphere/WebSphere/Portal%20Server%20Build.one)

Resync:

${USER\_INSTALL\_ROOT}/bin/stopServer.sh WebSphere\_Portal

${USER\_INSTALL\_ROOT}/bin/stopNode.sh

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879 -restart

${USER\_INSTALL\_ROOT}/bin/startServer.sh WebSphere\_Portal
