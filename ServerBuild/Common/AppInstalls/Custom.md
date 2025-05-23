---
date: 2025-05-08 13:54:00
created: 2025-05-08 13:44:31
categories:
- WebSphere / Server Build / Common Configuration / Logging/Tracing / Application Installations
---

## Custom Installations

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

Install custom Portal applications

Execute the following command:

for app in $(<application-server-custom-installables.list); do

    ${USER\_INSTALL\_ROOT}/bin/wsadmin.sh -p ${HOME}/workspace/WebSphere/AppServer/wsadmin/wsadmin.properties \\

        \-f /nfs/software/WebSphere/AppServer/wsadmin/scripts/manageApplications.py \\

        install-single-app ${app} ${TARGET\_CLUSTER} ${WEBSERVER\_NODE\_NAME} ${WEBSERVER\_NAME} | tee -a ~/log/wsadmin/appinstall-${app}.log;

done

Change startup weight for custom applications

Execute the following command:

for app in $(<application-server-custom-installables.list); do

    ${USER\_INSTALL\_ROOT}/bin/wsadmin.sh -p ${HOME}/workspace/WebSphere/AppServer/wsadmin/wsadmin.properties \\

        \-f /nfs/software/WebSphere/AppServer/wsadmin/scripts/manageApplications.py \\

        change-start-weight ${app} 50 | tee -a ~/log/wsadmin/appinstall-${app}.log;

done
