---
date: 2025-05-08 12:48:22
created: 2025-05-08 12:48:11
categories:
- WebSphere / Portal Server / Cumulative Fixes
---

## Secondary Node(s)

Source setupCmdLine.sh:

/opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Stop all running servers:

${WAS\_INSTALL\_ROOT}/profiles/cw\_profile/bin/stopServer.sh server1

${USER\_INSTALL\_ROOT}/bin/stopServer.sh WebSphere\_Portal

Prior to installing the Cumulative Fix, execute the following:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh health-check-update

- Fix any errors that appear

Copy the base installation response files to the working directory:

mkdir -pv ${HOME}/workspace/WebSphere/PortalServer/responsefiles/${ENV}/WPS

cp  /nfs/software/WebSphere/PortalServer/responsefiles/wps-cf224-noprofile.xml ${HOME}/workspace/WebSphere/PortalServer/responsefiles/${ENV}/WPS/wps-cf224-noprofile.xml

Edit the response files, modifying the following values:

 \- Name: cfgAdminPassword

  \- Current value: <SPECIFY VALUE>

  \- New value: Response from imcl

   \- Execute the following command: /opt/IBM/IIM/eclipse/tools/imcl encryptString <VALUE>

    \- Replace <VALUE> with the plaintext password for the cwadmin account

Set file security:

chmod 600 ${HOME}/workspace/WebSphere/PortalServer/responsefiles/${ENV}/WPS/wps-cf224-noprofile.xml

Install Cumulative Fix:

/opt/IBM/IIM/eclipse/tools/imcl input ${HOME}/workspace/WebSphere/PortalServer/responsefiles/${ENV}/WPS/wps-cf224-noprofile.xml -nosplash -acceptLicense -showProgress
