---
date: 2025-05-08 12:48:10
created: 2025-05-08 12:48:01
categories:
- WebSphere / Portal Server / Cumulative Fixes
---

## Primary Node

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

cp  /nfs/software/WebSphere/PortalServer/responsefiles/wps-cf224.xml ${HOME}/workspace/WebSphere/PortalServer/responsefiles/${ENV}/WPS/wps-cf224.xml

Edit the response files, modifying the following values:

 \- Name: wpsProfileLocation

  \- Current value: <PROFILE NAME>

  \- New value: The profile name to install

 \- Name: wpsProfileName

  \- Current value: <PROFILE NAME>

  \- New value: The desired profile name. Must match the value provided to wpsProfileLocation

 \- Name: cfgAdminPassword

  \- Current value: <SPECIFY VALUE>

  \- New value: Response from imcl

   \- Execute the following command: /opt/IBM/IIM/eclipse/tools/imcl encryptString <VALUE>

    \- Replace <VALUE> with the plaintext password for the cwadmin account

 \- Name: wpsAdminPassword

  \- Current value: <SPECIFY VALUE>

  \- New value: Response from imcl

   \- Execute the following command: /opt/IBM/IIM/eclipse/tools/imcl encryptString <VALUE>

    \- Replace <VALUE> with the plaintext password for the wpsadmin account

 \- Name: hostname

  \- Current value: <SPECIFY VALUE>

  \- New value: Fully qualified hostname

   \- e.g. myserver.myhost.com

 \- Name: nodename

  \- Current value: <SPECIFY VALUE>

  \- New value: Short hostname + Node

   \- e.g. myserverNode

 \- Name: cellname

  \- Current value: <SPECIFY VALUE>

  \- New value: Short hostname + Cell

   \- e.g. myserverCell

Set file security:

chmod 600 ${HOME}/workspace/WebSphere/PortalServer/responsefiles/WPS/wps85-base.xml

Install Cumulative Fix:

/opt/IBM/IIM/eclipse/tools/imcl input ${HOME}/workspace/WebSphere/PortalServer/responsefiles/${ENV}/WPS/wps-cf224.xml -nosplash -acceptLicense -showProgress

Apply the Cumulative Fix:

export install\_95=false; ${USER\_INSTALL\_ROOT}/PortalServer/bin/applyCF.sh
