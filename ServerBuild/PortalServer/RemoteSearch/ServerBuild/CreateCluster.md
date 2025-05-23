---
date: 2025-05-08 14:50:20
created: 2025-05-08 14:50:15
categories:
- WebSphere / Server Build / Portal Server / Remote Search Services / Server build
---

## Create Cluster

Login to the Remote Search host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the deployment manager hostname:

declare -x DMGR\_HOSTNAME=XXX

Export the profile name:

declare -x PROFILE\_NAME=XXX

Export the server name:

declare -x TARGET\_SERVER=XXX

Export the cluster name:

declare -x TARGET\_CLUSTER=XXX

Update ${WAS\_INSTALL\_ROOT}/bin/wsadmin.sh

 \- Name: PERF\_JVM\_OPTIONS

  \- Current value: -Xms256m -Xmx256m -Xquickstart

  \- New value: -Xms1024m -Xmx1024m -Xquickstart

Turn off shell history:

set +o history

Execute the following commands:

${USER\_INSTALL\_ROOT}/bin/wsadmin.sh -lang jython

 \- Replace the variables TARGET\_NODE, TARGET\_SERVER, and TARGET\_CLUSTER with their appropriate values

  \- targetServer = AdminConfig.getid(str("/Cell:dmgrCell/Node:{0}/Server:{1}/").format(${TARGET\_NODE}, ${TARGET\_SERVER}))

  \- AdminConfig.convertToCluster(targetServer, str("{0}").format(${TARGET\_CLUSTER}))

  \- AdminConfig.save()

  \- AdminNodeManagement.syncActiveNodes()

Stop the server and nodeagent:

${USER\_INSTALL\_ROOT}/bin/stopServer.sh ${TARGET\_SERVER};

${USER\_INSTALL\_ROOT}/bin/stopNode.sh

Resynchronize and restart the node:

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879 -restart

${USER\_INSTALL\_ROOT}/bin/startServer.sh ${TARGET\_SERVER};
