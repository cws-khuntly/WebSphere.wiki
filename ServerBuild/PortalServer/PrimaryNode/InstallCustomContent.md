---
date: 2025-05-08 15:01:09
created: 2025-05-08 15:00:56
categories:
- WebSphere / Server Build / Portal Server / Primary Node
---

## Content installation

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the environment variable:

declare -x ENV=XXX

Export the context root variable:

declare -x CONTEXT\_ROOT=XXX

Install applications to Portal Server

Create the xmlaccess password file

Copy the template file to the home directory:

 \- cp  /nfs/software/WebSphere/PortalServer/properties/xmlaccess.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties

Edit the file to include the appropriate password:

 \- vi ${HOME}/workspace/WebSphere/PortalServer/properties/xmlaccess.properties

  \- Change the following values:

   \- Name: com.ibm.SOAP.loginPassword

    \- Current value: ReplaceWithYourPassword

    \- New value: See PAM

Save and close the file

${WAS\_INSTALL\_ROOT}/bin/PropFilePasswordEncoder.sh \\

    ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties \\

    com.ibm.SOAP.loginPassword

Import the applications, themes and skins:

${USER\_INSTALL\_ROOT}/PortalServer/bin/xmlaccess.sh \\

    \-in /nfs/software/WebSphere/PortalServer/xmlaccess/InstallThemesAndSkins.xml \\

    \-out ${HOME}/log/xmlaccess/InstallThemesAndSkins-output.xml \\

    \-url [https://localhost:10042/${CONTEXT\_ROOT}/config](https://localhost:10042/$%7bCONTEXT_ROOT%7d/config) \\

    \-truststore ${USER\_INSTALL\_ROOT}/etc/trust.p12  \-trustpwd WebAS -trusttype PKCS12\\

    \-useEncryptedCredentials ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties

Import the custom content:

${USER\_INSTALL\_ROOT}/PortalServer/bin/xmlaccess.sh \\

    \-in /nfs/software/WebSphere/PortalServer/xmlaccess/InstallPortalContent.xml \\

    \-out ${HOME}/log/xmlaccess/InstallPortalContent.xml \\

    \-url [https://localhost:10042/${CONTEXT\_ROOT}/config](https://localhost:10042/$%7bCONTEXT_ROOT%7d/config) \\

    \-truststore ${USER\_INSTALL\_ROOT}/etc/trust.p12  \-trustpwd WebAS -trusttype PKCS12\\

    \-useEncryptedCredentials ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties
