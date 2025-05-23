---
date: 2025-05-08 14:54:29
created: 2025-05-08 14:54:19
categories:
- WebSphere / Server Build / Portal Server / Tivoli Access Manager / ConfigEngine
---

## Configure Tivoli Access Manager TAI

Obtain the appropriate PD jarfile from the target ISVA appliance and place it in ${WAS\_INSTALL\_ROOT}/tivoli/tam/

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

[Configure the workplace comp property file](onenote:#wkplc_comp.properties&section-id={5A2B23FD-459E-41BA-8047-B07D4BBF2CB9}&page-id={23631067-CE6B-43BD-B31D-14DD6E741047}&end&base-path=https://d.docs.live.net/695f42c59c29bbc9/Documents/WebSphere/Documentation/WebSphere/WebSphere/Portal%20Server%20Build.one)

Configure the Policy Director runtime:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh run-svrssl-config

Validate and configure the Trust Association Interceptor:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh validate-pdadmin-connection

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh enable-tam-tai

Copy the Portal Server config service property file:

cp /nfs/software/WebSphere/PortalServer/properties/ConfigService.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigService.properties

Update the ConfigService.properties file, uncommenting and modifying the following values:

 \- Name: redirect.logout

 \- Value: true

 \- Name: redirect.logout.ssl

 \- Value: true

Update properties as configured:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh update-properties