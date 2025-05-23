---
date: 2025-05-08 14:12:56
created: 2025-05-08 14:12:51
categories:
- WebSphere / Server Build / Portal Server / Primary Node / LDAP Repository
---

## Re-register tasks

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

stop-portal-server start-portal-server reregister-scheduler-tasks
