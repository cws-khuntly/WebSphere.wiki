---
date: 2025-05-08 15:28:30
created: 2025-05-08 15:28:22
categories:
- WebSphere / Backups
---

## Installation Manager

Create backup date variable:

declare -x BACKUP\_DATE\_STAMP=$(date +"%d-%m-%Y\_%H-%M-%S")

Export the environment variable:

declare -x ENV=XXX

Export the post-process name:

declare -x POST\_PROCESS\_NAME=XXX

Create the backup directory:

mkdir -pv /nfs/backup/${ENV}/IIM

Back up the full Installation Manager filesystem:

tar -C /opt/IBM -cvf - ./IIM ./IMShared | gzip > /nfs/backup/${ENV}/IIM/InstallationManager-full-backup-${POST\_PROCESS\_NAME}-${BACKUP\_DATE\_STAMP}.tar.gz