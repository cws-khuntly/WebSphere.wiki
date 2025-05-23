---
date: 2025-05-08 14:59:10
created: 2025-05-08 14:58:53
categories:
- WebSphere / Server Build / Common Configuration
---

## Application Installations

Login to the deployment manager host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the cluster name variable:

declare -x TARGET\_CLUSTER=XXX

Export the webserver node name:

declare -x WEBSERVER\_NODE\_NAME=XXX

Export the webserver name:

declare -x WEBSERVER\_NAME=XXX

Execute the following commands:

for app in $(<portal-server-custom-installables.list); do

    ${USER\_INSTALL\_ROOT}/bin/wsadmin.sh -p ${HOME}/workspace/WebSphere/AppServer/wsadmin/wsadmin.properties \\

        \-f /nfs/software/WebSphere/AppServer/wsadmin/scripts/manageApplications.py \\

        install-single-app ${app} ${TARGET\_CLUSTER} ${WEBSERVER\_NODE\_NAME} ${WEBSERVER\_NAME} | tee -a ~/log/wsadmin/appinstall-${app}.log;

done

<br>

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Execute the following commands:

${USER\_INSTALL\_ROOT}/PortalServer/bin/xmlaccess.sh \\

    \-in /nfs/software/WebSphere/PortalServer/xmlaccess/InstallAccessControl.xml \\

    \-out ${HOME}/log/xmlaccess/InstallAccessControl-output.xml \\

    \-url [https://localhost:10042/${CONTEXT\_ROOT}/config](https://localhost:10042/$%7bCONTEXT_ROOT%7d/config) \\

    \-truststore ${USER\_INSTALL\_ROOT}/etc/trust.p12  \-trustpwd WebAS -trusttype PKCS12\\

    \-useEncryptedCredentials ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties

${USER\_INSTALL\_ROOT}/PortalServer/bin/xmlaccess.sh \\

    \-in /nfs/software/WebSphere/PortalServer/xmlaccess/InstallPortalApplications.xml \\

    \-out ${HOME}/log/xmlaccess/InstallPortalApplications-output.xml \\

    \-url [https://localhost:10042/${CONTEXT\_ROOT}/config](https://localhost:10042/$%7bCONTEXT_ROOT%7d/config) \\

    \-truststore ${USER\_INSTALL\_ROOT}/etc/trust.p12  \-trustpwd WebAS -trusttype PKCS12\\

    \-useEncryptedCredentials ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/xmlaccess.properties
