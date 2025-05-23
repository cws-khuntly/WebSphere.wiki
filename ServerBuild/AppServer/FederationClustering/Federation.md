---
date: 2025-05-08 13:18:20
created: 2025-05-08 13:18:09
categories:
- WebSphere / Server Build / Application Server / Federation/Clustering
---

## Profile Federation

Login to the application server host via SSH

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the profile name variable:

declare -x PROFILE\_NAME=XXX

Export the deployment manager hostname:

declare -x DMGR\_HOSTNAME=XXX

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Update ${WAS\_INSTALL\_ROOT}/bin/wsadmin.sh, changing the minimum/maximum memory values:

 \- Name: PERF\_JVM\_OPTIONS

  \- Current value: -Xms256m -Xmx256m -Xquickstart

  \- New value: -Xms1024m -Xmx1024m -Xquickstart

sed -i.bk -e "s/PERF\_JVM\_OPTIONS=\\"-Xms256m -Xmx256m -Xquickstart\\"/PERF\_JVM\_OPTIONS=\\"-Xms1024m -Xmx1024m -Xquickstart\\"/g" ${WAS\_INSTALL\_ROOT}/bin/wsadmin.sh

Turn off shell history:

set +o history

Execute the following commands:

${USER\_INSTALL\_ROOT}/bin/addNode.sh \\

    ${DMGR\_HOSTNAME} 8879 -conntype SOAP -includeapps -includebuses \\

    \-username wasadm -password <SEE PAM> -profileName ${PROFILE\_NAME}

Turn on shell history:

set -o history