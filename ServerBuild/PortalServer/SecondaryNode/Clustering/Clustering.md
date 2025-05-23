---
date: 2025-05-08 14:09:15
created: 2025-05-08 14:08:44
categories:
- WebSphere / Server Build / Portal Server / Secondary Node / Clustering
---

## Clustering

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

<br>

Additional horizontal cluster node: 

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

    cluster-node-config-cluster-setup-additional

<br>

Additional vertical cluster node:

<br>
