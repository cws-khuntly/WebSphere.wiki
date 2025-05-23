---
date: 2025-05-08 15:00:50
created: 2025-05-08 15:00:06
categories:
- WebSphere / Server Build / Portal Server / Primary Node
---

## Pre-deployed Application installations

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

<br>

${USER\_INSTALL\_ROOT}/PortalServer/bin/xmlaccess.sh \\

    \-in /nfs/software/WebSphere/PortalServer/xmlaccess/InstallPortalApplications.xml \\

    \-out ${HOME}/log/xmlaccess/InstallPortalApplications-output.xml \\

    \-url [https://localhost:10042/${CONTEXT\_ROOT}/config](https://localhost:10042/$%7bCONTEXT_ROOT%7d/config) \\

    \-truststore ${USER\_INSTALL\_ROOT}/etc/trust.p12  \-trustpwd WebAS -trusttype PKCS12\\

    \-useEncryptedCredentials ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties