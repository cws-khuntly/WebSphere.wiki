---
date: 2025-05-08 15:29:11
created: 2025-05-08 15:29:06
categories:
- WebSphere / Backups
---

## Plugin

Create backup date variable:

declare -x BACKUP\_DATE\_STAMP=$(date +"%d-%m-%Y\_%H-%M-%S")

Export the environment variable:

declare -x ENV=XXX

Create the backup directory:

mkdir -pv /nfs/backups/${ENV}/${HOSTNAME}/Plugin

Back up the full WebSphere filesystem:

tar -C /opt/IBM/WebSphere -cvf - ./Plugins | gzip > /nas/pportal\_backups/${ENV}/${HOSTNAME}/Plugin/WebSphere-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz