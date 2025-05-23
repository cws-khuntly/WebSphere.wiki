---
date: 2025-05-08 14:54:49
created: 2025-05-08 14:54:36
categories:
- WebSphere / Server Build / Portal Server / Tivoli Access Manager / ConfigEngine
---

## Required entries to wkplc\_comp.properties

[https://help.hcl-software.com/digital-experience/9.5/CF218/deployment/manage/cfg\_property\_files/wkplc\_comp-dita/?h=wkplc\_comp](https://help.hcl-software.com/digital-experience/9.5/CF218/deployment/manage/cfg_property_files/wkplc_comp-dita/?h=wkplc_comp)

Copy the Portal Server workplace comp property file:

cp /nfs/software/WebSphere/PortalServer/properties/wkplc\_comp.properties ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/wkplc\_comp.properties

Update the following values:

wp.ac.impl.EACserverName=WebSphere\_Portal

wp.ac.impl.EACcellName=

wp.ac.impl.EACappName=wps

wp.ac.impl.reorderRoles=false

wp.ac.impl.PDAdminID=sec\_master (this is the default Policy Director administrator user)

wp.ac.impl.PDAdminPwd=secret (this is the default Policy Director administrator user)

wp.ac.impl.PDPermPath=/opt/IBM/WebSphere/AppServer/tivoli/tam/PdPerm.properties

wp.ac.impl.PDClasspath=/opt/IBM/WebSphere/AppServer/tivoli/tam/PD.jar (**NOTE**: must match ISVA appliance version)

wp.ac.impl.PDHome=/opt/IBM/WebSphere/AppServer/tivoli/tam/PolicyDirector

wp.ac.impl.JavaHome=/opt/IBM/WebSphere/AppServer/java/jre

wp.ac.impl.CfgFilesPath=/opt/IBM/WebSphere/AppServer/tivoli/tam

wp.ac.impl.TamHost=Fully qualified name of the TAM policy server:7135:1

wp.ac.impl.PDServerName=PORTALSERVER

wp.ac.impl.SvrSslCfgPort=7223

wp.ac.impl.SvrSslCfgMode=remote

wp.ac.impl.PDPolicyServerList=Fully qualified name of the TAM policy server:7135:1

wp.ac.impl.PDAuthzServerList=Fully qualified name of the TAM authorization server:7135:1

wp.ac.impl.PDKeyPath=/opt/IBM/WebSphere/AppServer/tivoli/tam/pdperm.ks

wp.ac.impl.hostnames=Fully qualified name of the WebSEAL instance (or blank of wc.ac.impl.checkViaHeader is false)

wp.ac.impl.ports=443 (or blank of wc.ac.impl.checkViaHeader is false)

wp.ac.impl.loginId=wpsadmin

wp.ac.impl.TAICreds=iv-user,iv-creds

wp.ac.impl.checkViaHeader=false

wp.ac.impl.viaDepth=0

wp.ac.impl.ssoPwdExpiry=600

wp.ac.impl.ignoreProxy=false

wp.ac.impl.PDRoot=/WPv80

wp.ac.impl.PDAction=m

wp.ac.impl.PDActionGroup=\[WP80\]

wp.ac.impl.PDCreateAcl=true

wp.ac.impl.vaultType=AccessManager

wp.ac.impl.vaultProperties=accessmanagervault.properties

wp.ac.impl.manageResources=true

wp.ac.impl.readOnly=false

Set file security:

chmod 600 ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/ConfigEngine/wkplc\_dbdomain.properties

Copy the working workplace property file into the Portal profile ConfigEngine:

cp ${HOME}/workspace/WebSphere/PortalServer/properties/${ENV}/wkplc.properties ${USER\_INSTALL\_ROOT}/ConfigEngine/properties/wkplc.properties