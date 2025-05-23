---
date: 2025-05-08 12:43:11
created: 2025-05-08 12:43:04
categories:
- WebSphere / Oracle SQL*Plus
---

## tnsnames.ora

Create the directory:

mkdir -pv ${HOME}/workspace/Oracle/admin

Create the tnsnames.ora file:

vi ${HOME}/workspace/Oracle/admin/tnsnames.ora

Add the appropriate entries:

dbname=

    (DESCRIPTION=

        (ADDRESS=

            (PROTOCOL=TCP)

            (HOST=${DATABASE\_HOST\_FQDN})

            (PORT=${DATABASE\_HOST\_PORT})

        )

        (CONNECT\_DATA=

            (SERVICE\_NAME=${ORACLE\_SERVICE\_NAME})

        )

    )

Export the TNS\_ADMIN variable:

declare -x TNS\_ADMIN="${HOME}/workspace/Oracle/admin"