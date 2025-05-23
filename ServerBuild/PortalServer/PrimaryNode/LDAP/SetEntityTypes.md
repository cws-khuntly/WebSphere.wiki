---
date: 2025-05-08 14:13:18
created: 2025-05-08 14:13:13
categories:
- WebSphere / Server Build / Portal Server / Primary Node / LDAP Repository
---

## Set Entity Types

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Ensure the workplace property file has the appropriate value for the deployment manager:

 \- Name: groupParent

 \- Value: o=defaultWIMFileBasedRealm

 \- Name: groupRdnProperties

 \- Value: cn

 \- Name: personAccountParent

 \- Value: o=defaultWIMFileBasedRealm

 \- Name: personAccountRdnProperties

 \- Value: uid

Execute the following commands:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh \\

wp-set-entitytypes
