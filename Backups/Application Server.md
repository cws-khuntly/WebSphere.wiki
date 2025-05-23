---
date: 2025-05-20 21:22:31
created: 2025-05-08 15:28:40
categories:
- WebSphere / Backups
---

## Application Server

Create backup date variable:

declare -x BACKUP\_DATE\_STAMP=$(date +"%d-%m-%Y\_%H-%M-%S")

Export the environment variable:

declare -x ENV=XXX

Export the post process name:

declare -x POST\_PROCESS\_NAME=XXX

Export the profile name:

declare -x PROFILE\_NAME=XXX

Export the server name:

declare -x SERVER\_NAME=XXX

Export the deployment manager hostname:

declare -x DMGR\_HOSTNAME=XXX

Create the backup directory:

mkdir -pv /nfs/backup/${ENV}/profiles/${PROFILE\_NAME}

mkdir -pv /nfs/backup/${ENV}/AppServer

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"  
 

Stop the application servers and nodeagent :

${USER\_INSTALL\_ROOT}/bin/stopServer.sh ${SERVER\_NAME}

${USER\_INSTALL\_ROOT}/bin/stopNode.sh

Synchronize the node:

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879

Back up configuration files:

cp ${USER\_PROFILE\_ROOT}/properties/soap.client.props ${HOME}/workspace/WebSphere/AppServer/properties/${ENV}/${PROFILE\_NAME}/soap.client.props

Remove passwords from soap.client.props:

sed -i'' "s/com.ibm.SOAP.loginPassword=.\*/com.ibm.SOAP.loginPassword=/" /opt/IBM/WebSphere/profiles/AppSrv/properties/soap.client.props

Clean up temporary files:

rm -rf ${USER\_INSTALL\_ROOT}/temp/\* ${USER\_INSTALL\_ROOT}/wstemp/\*

${USER\_INSTALL\_ROOT}/bin/clearClassCache.sh && ${USER\_INSTALL\_ROOT}/bin/osgiCfgInit.sh

Back up the profiles:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -backupProfile -profileName ${PROFILE\_NAME} -backupFile /nfs/backup/${ENV}/profiles/${PROFILE\_NAME}/${PROFILE\_NAME}-${POST\_PROCESS\_NAME}-backup.${BACKUP\_DATE\_STAMP};

Back up the full WebSphere filesystem:

tar -C /opt/IBM/WebSphere -cvf - ./profiles | gzip > /nfs/backup/${ENV}/AppServer/WebSphere-Profiles-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

tar -C /opt/IBM/WebSphere -cvf - ./AppServer | gzip > /nfs/backup/${ENV}/AppServer/WebSphere-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

Replace property files for the Portal profile:

cp ${HOME}/workspace/WebSphere/AppServer/properties/${ENV}/${PROFILE\_NAME}/soap.client.props ${USER\_INSTALL\_ROOT}/properties/soap.client.props

Start the node agent and application servers:

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879 -restart

${USER\_INSTALL\_ROOT}/bin/startServer.sh ${SERVER\_NAME}