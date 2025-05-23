---
date: 2025-05-08 14:55:51
created: 2025-05-08 14:55:32
categories:
- WebSphere / Server Build / Portal Server / Tivoli Access Manager / Manual
---

## Configure Runtime

Obtain the appropriate PD jarfile from the target ISVA appliance and place it in ${WAS\_INSTALL\_ROOT}/tivoli/tam/

Login to the Portal host via SSH

Source setupCmdLine.sh:

source /opt/IBM/WebSphere/profiles/${PROFILE\_NAME}/bin/setupCmdLine.sh

Export the WAS\_INSTALL\_ROOT variable:

declare -x WAS\_INSTALL\_ROOT="/opt/IBM/WebSphere/AppServer"

Export the environment variable:

declare -x ENV=XXX

Export the policy server variable:

declare -x POLICY\_SERVER=XXX

Export the authz server variable:

declare -x AUTHZ\_SERVER=XXX

Export the server identifier:

declare -x SERVER\_ID=XXX

Export the admin ID:

declare -x ADMIN\_ID=XXX

Copy the ConfigService property file:

cp /nfs/software/WebSphere/PortalServer/properties/ConfigService.properties ${USER\_INSTALL\_ROOT}/PortalServer/config/ConfigService.properties

Unconfigure TAM (if applicable):

java -cp ${WAS\_INSTALL\_ROOT}/tivol/tam/PD.jar \\

    \-Dpd.home=${WAS\_INSTALL\_ROOT}/tivoli/tam/PolicyDirector -Dpd.cfg.home=${WAS\_INSTALL\_ROOT}/tivoli/tam \\

    com.tivoli.pd.jcfg.PDJrteCfg -was -action unconfig -java\_home ${WAS\_INSTALL\_ROOT}/java/8.0/jre

**NOTE**: If multiple JVMs were previously configured, this must be run for each JVM, changing the ${SERVER\_ID} value as appropriate

java -cp ${WAS\_INSTALL\_ROOT}/tivol/tam/PD.jar \\

    \-Dpd.cfg.home=${WAS\_INSTALL\_ROOT}/tivoli/tam com.tivoli.pd.jcfg.SvrSslCfg -action unconfig \\

    \-admin\_id sec\_master -admin\_pwd \*\*\* -appsvr\_id "${SERVER\_ID}" -policysvr "${POLICY\_SERVER}" \\

    \-cfg\_file ${WAS\_INSTALL\_ROOT}/tivoli/tam/PdPerm.properties

Turn off shell history:

set +o history

Configure Java for TAM:

java -cp ${WAS\_INSTALL\_ROOT}/tivoli/tam/PD.jar \\

     \-Dpd.home=${WAS\_INSTALL\_ROOT}/tivoli/tam/PolicyDirector -Dwas.install.root=${WAS\_INSTALL\_ROOT} \\

     com.tivoli.pd.jcfg.PDJrteCfg -was -action config -host ${POLICY\_SERVER} -port 7135 -config\_type full \\

     \-java\_home ${WAS\_INSTALL\_ROOT}/java/8.0/jre -alt\_config -cfgfiles\_path ${WAS\_INSTALL\_ROOT}/tivoli/tam

**NOTE**: If multiple JVMs exist, this must be run for each JVM, changing the ${SERVER\_ID} value as appropriate

java -cp ${WAS\_INSTALL\_ROOT}/tivoli/tam/PD.jar \\

    \-Dpd.cfg.home=${WAS\_INSTALL\_ROOT}/tivoli/tam com.tivoli.pd.jcfg.SvrSslCfg -action config \\

    \-admin\_id ${ADMIN\_ID} -admin\_pwd XXX -appsvr\_id "${SERVER\_ID}" \\

    \-policysvr ${POLICY\_SERVER}:7135:1 -authzsvr ${AUTHZ\_SERVER}:7136:1 -port 7223 \\

    \-mode remote -dbdir ${WAS\_INSTALL\_ROOT}/tivoli/tam \\

    \-cfg\_file ${WAS\_INSTALL\_ROOT}/tivoli/tam/PolicyDirector/${SERVER\_ID}.properties \\

    \-key\_file ${WAS\_INSTALL\_ROOT}/tivoli/tam/PolicyDirector/${SERVER\_ID}.ks \\

    \-cfg\_action create

Add the Trust Association Interceptor:

Login to the ISC

Navigate to Security -> Global Security

Expand "Web and SIP security"

Select "Trust association"

Ensure "Enable trust association" is checked

Select "Interceptors"

Click "New…"

 \- Interceptor class name: com.ibm.ws.security.web.TAMTrustAssociationInterceptorPlus

 \- Add the following custom properties:

  \- Name: com.ibm.websphere.security.webseal.checkViaHeader

  \- Value: false

  \- Name: com.ibm.websphere.security.webseal.id

  \- Value: iv-user,iv-creds

  \- Name: com.ibm.websphere.security.webseal.loginId

  \- Value: wpsadmin

  \- Name: com.ibm.websphere.security.webseal.configURL

  \- Value: /opt/IBM/WebSphere/AppServer/tivoli/tam/PolicyDirector/PORTALSERVER.properties

  \- Name: com.ibm.websphere.security.webseal.ssoPwdExpiry

  \- Value: 600

  \- Name: com.ibm.websphere.security.webseal.ignoreProxy

  \- Value: false

  \- Name: com.ibm.websphere.security.webseal.viaDepth

  \- Value: 0

  \- Name: com.ibm.websphere.security.webseal.hostnames

  \- Value: Fully qualified name of the WebSEAL instance (or blank of wc.ac.impl.checkViaHeader is false)

  \- Name: com.ibm.websphere.security.webseal.ports

  \- Value: 443 (or blank of wc.ac.impl.checkViaHeader is false)

Save changes
