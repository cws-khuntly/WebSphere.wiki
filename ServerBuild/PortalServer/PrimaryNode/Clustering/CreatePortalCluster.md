---
date: 2025-05-08 14:07:11
created: 2025-05-08 14:07:03
categories:
- WebSphere / Server Build / Portal Server / Primary Node / Clustering
---

## Create the Portal cluster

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

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DClusterName=PortalCluster \\

    \-DWasRemoteHostName=${DMGR\_HOSTNAME} -DWasSoapPort=8879  \\

    \-DPrimaryNode=true cluster-node-config-post-federation

Update /opt/IBM/WebSphere/PortalServer/search/wp.search.service/config/includes/wp.search.service\_cfg.xml, changing all instances of failonerror="yes" to failonerror="no"

sed -i.bk "s/failonerror=\\"yes\\"/failonerror=\\"no\\"/g" /opt/IBM/WebSphere/PortalServer/search/wp.search.service/config/includes/wp.search.service\_cfg.xml

If this is the first node in the cluster:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DClusterName=PortalCluster  \\

    \-DWasRemoteHostName=${DMGR\_HOSTNAME} -DWasSoapPort=8879  \\

    \-DPrimaryNode=true cluster-node-config-cluster-setup

Additional cluster nodes:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    \-DClusterName=PortalCluster  \\

    \-DWasRemoteHostName=${DMGR\_HOSTNAME} -DWasSoapPort=8879  \\

    \-DPrimaryNode=false cluster-node-config-cluster-setup-additional
