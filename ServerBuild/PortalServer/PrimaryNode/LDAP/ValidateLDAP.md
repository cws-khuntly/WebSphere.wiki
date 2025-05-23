---
date: 2025-05-08 14:13:51
created: 2025-05-08 14:13:45
categories:
- WebSphere / Server Build / Portal Server / Primary Node / LDAP Repository
---

## Validate LDAP Repository

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

wp-validate-federated-ldap-attribute-config
