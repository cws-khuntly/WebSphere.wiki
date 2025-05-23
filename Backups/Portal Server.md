---
date: 2025-05-08 15:28:55
created: 2025-05-08 15:28:48
categories:
- WebSphere / Backups
---

## Portal Server

Create backup date variable:

declare -x BACKUP\_DATE\_STAMP=$(date +"%d-%m-%Y\_%H-%M-%S")

Export the environment variable:

declare -x ENV=XXX

Export the post process name:

declare -x POST\_PROCESS\_NAME=XXX

Export the profile name:

declare -x PROFILE\_NAME=XXX

Export the server name:

declare -x SERVER\_NAME=WebSphere\_Portal

Export the deployment manager hostname:

declare -x DMGR\_HOSTNAME=XXX

Create the backup directory:

mkdir -pv /nfs/backup/${ENV}/profiles/${PROFILE\_NAME}

mkdir -pv /nfs/backup/${ENV}/PortalServer

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT and CW\_PROFILE\_ROOT variables:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"  
declare -x CW\_PROFILE\_ROOT="/opt/IBM/WebSphere/AppServer/profiles/cw\_profile"

Stop the application servers and nodeagent :

${USER\_INSTALL\_ROOT}/bin/stopServer.sh ${SERVER\_NAME}

${CW\_PROFILE\_ROOT}/bin/stopServer.sh server1

${USER\_INSTALL\_ROOT}/bin/stopNode.sh

Synchronize the node:

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879

Back up configuration files:

cw\_profile:

cp ${CW\_PROFILE\_ROOT}/properties/soap.client.props ${HOME}/workspace/WebSphere/AppServer/properties/${ENV}/cw\_profile/soap.client.props

Portal Server profile:

cp ${USER\_PROFILE\_ROOT}/properties/soap.client.props ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/${PROFILE\_NAME}/soap.client.props

cp ${USER\_INSTALL\_ROOT}/properties/sas.client.props ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/${PROFILE\_NAME}/sas.client.props

cp ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc.properties

cp ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc\_dbdomain.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc\_dbdomain.properties

cp ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc\_comp.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc\_comp.properties

Remove passwords from soap.client.props:

sed -e "s/com.ibm.SOAP.loginPassword=.\*/com.ibm.SOAP.loginPassword=/g" ${USER\_INSTALL\_ROOT}/properties/soap.client.props >| ${USER\_INSTALL\_ROOT}/properties/soap.client.props

sed -e "s/com.ibm.CORBA.loginPassword=.\*/com.ibm.CORBA.loginPassword=/g" ${USER\_INSTALL\_ROOT}/properties/sas.client.props >| ${CW\_PROFILE\_ROOT}/properties/sas.client.props

sed -e "s/com.ibm.SOAP.loginPassword=.\*/com.ibm.SOAP.loginPassword=/g" ${CW\_PROFILE\_ROOT}/properties/soap.client.props >| ${CW\_PROFILE\_ROOT}/properties/soap.client.props

Clean up ConfigEngine:

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh cleanup-work-dir

${USER\_INSTALL\_ROOT}/ConfigEngine/ConfigEngine.sh delete-passwords

Clean up temporary files:

rm -rf ${USER\_INSTALL\_ROOT}/temp/\* ${USER\_INSTALL\_ROOT}/wstemp/\*

rm -rf ${CW\_PROFILE\_ROOT}/temp/\* ${CW\_PROFILE\_ROOT}/wstemp/\*

${USER\_INSTALL\_ROOT}/bin/clearClassCache.sh && ${USER\_INSTALL\_ROOT}/bin/osgiCfgInit.sh

${CW\_PROFILE\_ROOT}/bin/clearClassCache.sh && ${CW\_PROFILE\_ROOT}/bin/osgiCfgInit.sh

Back up the profiles:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -backupProfile -profileName cw\_profile -backupFile /nfs/backup/${ENV}/profiles/cw\_profile/cw\_profile-${POST\_PROCESS\_NAME}-backup.${BACKUP\_DATE\_STAMP};

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -backupProfile -profileName PortalProfile -backupFile /nfs/backup/${ENV}/profiles/${PROFILE\_NAME}/${PROFILE\_NAME}-${POST\_PROCESS\_NAME}-backup.${BACKUP\_DATE\_STAMP};

Back up the full WebSphere filesystem:

tar -C /opt/IBM/WebSphere -cvf - ./profiles | gzip > /nfs/backup/${ENV}/PortalServer/WebSphere-Profiles-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

tar -C /opt/IBM/WebSphere -cvf - ./AppServer | gzip > /nfs/backup/${ENV}/PortalServer/WebSphere-AppServer-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

tar -C /opt/IBM/WebSphere -cvf - ./PortalServer| gzip > /nfs/backup/${ENV}/PortalServer/WebSphere-PortalServer-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

Replace property files:

cw\_profile:

cp ${HOME}/workspace/WebSphere/AppServer/properties/${ENV}/cw\_profile/soap.client.props ${CW\_PROFILE\_ROOT}/properties/soap.client.props

Portal Server profile:

cp ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/${PROFILE\_NAME}/soap.client.props ${USER\_PROFILE\_ROOT}/properties/soap.client.props

cp ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/${PROFILE\_NAME}/sas.client.props ${USER\_INSTALL\_ROOT}/properties/sas.client.props

cp ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc.properties ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc.properties

cp ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc\_dbdomain.properties ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc\_dbdomain.properties

cp ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc\_comp.properties ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc\_comp.properties

Start the node agent and application servers:

${USER\_INSTALL\_ROOT}/bin/syncNode.sh ${DMGR\_HOSTNAME} 8879 -restart

${CW\_PROFILE\_ROOT}/bin/startServer.sh server1 (**NOTE**: only if the Configuration Wizard is needed)

${USER\_INSTALL\_ROOT}/bin/startServer.sh ${SERVER\_NAME}