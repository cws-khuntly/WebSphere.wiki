---
date: 2025-05-08 14:13:30
created: 2025-05-08 14:13:27
categories:
- WebSphere / Server Build / Portal Server / Primary Node / LDAP Repository
---

## Portal Restarts

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

recycle-servers-after-security-change start-portal-server
