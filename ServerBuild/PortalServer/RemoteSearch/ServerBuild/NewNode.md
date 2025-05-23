---
date: 2025-05-08 14:49:28
created: 2025-05-08 14:49:14
categories:
- WebSphere / Server Build / Portal Server / Remote Search Services / Server build
---

## New node/profile

Login to the Remote Search host via SSH

Export the WAS\_INSTALL\_ROOT variable:  
declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"  
<br>
Export the profile name variable:  
declare -x PROFILE\_NAME=XXX  
<br>
Export the server name variable:  
declare -x SERVER\_NAME=XXX  
<br>
Create application server profile:  
<br>
Turn off shell history:  
set +o history  
<br>
Create the profile:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -create \\  
    \-templatePath ${WAS\_INSTALL\_ROOT}/profileTemplates/default -isDefault -applyPerfTuningSetting standard \\  
    \-hostName ${HOSTNAME} -cellName ${HOSTNAME}Cell -nodeName ${HOSTNAME}Node -appServerNodeName dmgrNode  
    \-profileName ${PROFILE\_NAME} -profilePath /opt/IBM/WebSphere/profiles/${PROFILE\_NAME} -serverName ${SERVER\_NAME}  
<br>
Turn on shell history:  
set -o history