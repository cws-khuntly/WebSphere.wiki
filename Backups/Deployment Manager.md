---
date: 2025-05-08 15:28:39
created: 2025-05-08 15:28:32
categories:
- WebSphere / Backups
---

## Deployment Manager

Create backup date variable:

declare -x BACKUP\_DATE\_STAMP=$(date +"%d-%m-%Y\_%H-%M-%S")

Export the environment variable:

declare -x ENV=XXX

Export the profile name:

declare -x PROFILE\_NAME="dmgr"

Export the post-process name:

declare -x POST\_PROCESS\_NAME=XXX

Create the backup directory:

mkdir -pv /nfs/backup/${ENV}/profiles/${PROFILE\_NAME}

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/dmgr/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Stop the deployment manager:

${USER\_INSTALL\_ROOT}/bin/stopManager.sh

Back up the existing property files:

cp ${USER\_INSTALL\_ROOT}/properties/soap.client.props ${HOME}/workspace/WebSphere/AppServer/properties/${ENV}/${PROFILE\_NAME}/soap.client.props

Remove passwords from soap.client.props:

sed -i '' "s/com.ibm.SOAP.loginPassword=.\*/com.ibm.SOAP.loginPassword=/g" ${USER\_INSTALL\_ROOT}/properties/soap.client.props

Clean up temporary files:

rm -rf ${USER\_INSTALL\_ROOT}/temp/\* ${USER\_INSTALL\_ROOT}/wstemp/\*

${USER\_INSTALL\_ROOT}/bin/clearClassCache.sh && ${USER\_INSTALL\_ROOT}/bin/osgiCfgInit.sh

Back up the profile:

${WAS\_INSTALL\_ROOT}/bin/manageprofiles.sh -backupProfile -profileName dmgr -backupFile /nfs/backup/${ENV}/profiles/${PROFILE\_NAME}/${PROFILE\_NAME}-${POST\_PROCESS\_NAME}-backup.${BACKUP\_DATE\_STAMP};

Back up the full WebSphere filesystem:

tar -C /opt/IBM/WebSphere -cvf - ./profiles | gzip > /nfs/backup/${ENV}/AppServer/WebSphere-Profiles-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

tar -C /opt/IBM/WebSphere -cvf - ./AppServer | gzip > /nfs/backup/${ENV}/AppServer/WebSphere-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz

Replace property files for the profile:

cp ${HOME}/workspace/WebSphere/AppServer/properties/${ENV}/${PROFILE\_NAME}/soap.client.props ${USER\_INSTALL\_ROOT}/properties/soap.client.props

Start the deployment manager:

${USER\_INSTALL\_ROOT}/startManager.sh