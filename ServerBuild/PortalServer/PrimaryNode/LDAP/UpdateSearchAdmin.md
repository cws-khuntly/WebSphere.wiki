---
date: 2025-05-08 14:13:40
created: 2025-05-08 14:13:35
categories:
- WebSphere / Server Build / Portal Server / Primary Node / LDAP Repository
---

## Update SearchAdmin User

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

start-portal-server action-fixup-after-security-change-portal-wp.search.webscanner
