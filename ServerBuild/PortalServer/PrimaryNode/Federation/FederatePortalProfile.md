---
date: 2025-05-08 14:06:54
created: 2025-05-08 14:06:48
categories:
- WebSphere / Server Build / Portal Server / Primary Node / Federation
---

## Federate the Portal profile

Login to the Portal host via SSH

Export the profile name variable:

declare -x PROFILE\_NAME=XXX

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the deployment manager hostname:

declare -x DMGR\_HOSTNAME=XXX

Update ${WAS\_INSTALL\_ROOT}/bin/wsadmin.sh

 \- Name: PERF\_JVM\_OPTIONS

  \- Current value: -Xms256m -Xmx256m -Xquickstart

  \- New value: -Xms1024m -Xmx1024m -Xquickstart

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DWasRemoteHostName=${DMGR\_HOSTNAME} -DWasSoapPort=8879  \\

    \-DDmgrNodeName=dmgrNode01 -DDmgrCellName=dmgrCell01 -DdmgrProfilePath=/opt/IBM/WebSphere/profiles/dmgr -DisRemoteDmgr=true \\

    \-DPrimaryNode=true add-node
