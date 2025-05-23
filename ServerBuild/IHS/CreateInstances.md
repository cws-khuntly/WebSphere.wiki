---
date: 2025-05-08 15:21:12
created: 2025-05-08 15:21:06
categories:
- WebSphere / Server Build / Web Server
---

## Create instances

Login to the HTTP server host via SSH

Export the environment variable:

declare -x ENV=XXX

Export the IHS install root variable:

declare -x IHS\_INSTALL\_ROOT="/opt/IBM/HTTPServer"

Export the WAS install root variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere"

Create the instance directories

mkdir -pv ${IHS\_INSTALL\_ROOT}/logs/{${WAS\_SERVER\_NAME}, admin} ${IHS\_INSTALL\_ROOT}/conf.d/{${WAS\_SERVER\_NAME}, admin} \\

    ${WAS\_INSTALL\_ROOT}/Plugins/logs/${WAS\_SERVER\_NAME} ${WAS\_INSTALL\_ROOT}/Plugins/config/{WAS\_SERVER\_NAME}

Create SSL configuration directory:

mkdir -pv ${IHS\_INSTALL\_ROOT}/conf.ssl.d/{${WAS\_SERVER\_NAME}, admin}

Copy the base configuration:

cp  /nfs/software/WebSphere/IHS/conf/httpd.conf ${IHS\_INSTALL\_ROOT}/conf/httpd.conf

cp -R /nfs/software/WebSphere/IHS/conf.modules.d ${IHS\_INSTALL\_ROOT}/conf.modules.d

Copy the instance configuration files to the local workspace:

cp -R  /nfs/software/WebSphere/IHS/conf.d/${ENV}/{admin,${WAS\_SERVER\_NAME}} ${HOME}/workspace/WebSphere/IHS/conf.d/${ENV}

Update files as necessary and apply to the IHS installation:

cp -R ${HOME}/workspace/WebSphere/IHS/conf.d/${ENV}/\* ${IHS\_INSTALL\_ROOT}/conf.d/

Generate certificate for the IHS administration server:

Disable history logging:

set +o history

Generate the keystore:

${IHS\_INSTALL\_ROOT}/bin/gskcapicmd -keydb -create -db${IHS\_INSTALL\_ROOT}/conf.ssl.d/admin/keystore.kdb -pw <SEE PAM> -stash

Enable history logging:

set -o history

Generate the certificate:

${IHS\_INSTALL\_ROOT}/bin/gskcapicmd -cert -create -db ${IHS\_INSTALL\_ROOT}/conf.ssl.d/admin/keystore.kdb -stashed -size 4096 \\

    \-dn "CN=admin.${SERVER\_FQDN},OU=IHS,O=CWS,L=Buffalo,ST=New York,C=US" -label admin-server -expire 730 \\

    \-san\_dnsname "admin.${SERVER\_FQDN},${SERVER\_FQDN}" -san\_ipaddr "${SERVER\_IPADDR}" -sigalg sha512

Create the htpasswd authentication database for the administration server:

${IHS\_INSTALL\_ROOT}/bin/htpasswd -c -B ${IHS\_INSTALL\_ROOT}/conf.d/admin/.htpasswd ihsadmin

 \- Provide appropriate password as obtained from PAM

Start servers:

${IHS\_INSTALL\_ROOT}/bin/apachectl -d ${IHS\_INSTALL\_ROOT} -f ${IHS\_INSTALL\_ROOT}/conf/httpd.conf -D admin -k start

${IHS\_INSTALL\_ROOT}/bin/apachectl -d ${IHS\_INSTALL\_ROOT} -f ${IHS\_INSTALL\_ROOT}/conf/httpd.conf -D ${IHS\_INSTANCE} -k start
