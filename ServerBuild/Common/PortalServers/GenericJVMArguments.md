---
date: 2025-05-08 14:41:49
created: 2025-05-08 14:41:35
categories:
- WebSphere / Server Build / Common Configuration / Portal Servers
---

## Generic JVM Arguments

${WPS\_JVM\_ARGUMENTS\_EXT} -Dibm.stream.nio=true -Djava.io.tmpdir=${WAS\_TEMP\_DIR} -Xdump:stack:events=allocation,filter=#10m -Xgcpolicy:gencon

\-verbose:gc -Xverbosegclog:${SERVER\_LOG\_ROOT}/verbosegc.%Y%m%d.%H%M%S.%pid.txt,20,10000 -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation

\-XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=10M -XX:-TraceClassUnloading -Dcom.ibm.websphere.alarmthreadmonitor.threshold.millis=40000 -Xmns1536M -Xmnx1536M

\-XX:MaxDirectMemorySize=256000000 -Xshareclasses:none -Dsun.reflect.inflationThreshold=0 -Djava.security.egd=file:/dev/./urandom -Dcom.sun.jndi.ldap.connect.pool.maxsize=200

\-Dcom.sun.jndi.ldap.connect.pool.prefsize=200 -Dcom.sun.jndi.ldap.connect.pool.timeout=3000 -XX:+AggressiveOpts -Djava.net.preferIPv4Stack=true -Dsun.net.inetaddr.ttl=600

\-DdisableWSAddressCaching=true -Djava.awt.headless=true -Dcom.ibm.cacheLocalHost=true -Xnoagent -Xjit:iprofilerMemoryConsumptionLimit=67108864 -XX:+UseStringDeduplication

\-Dlog4j2.formatMsgNoLookups=true -Dephox.config.file=/opt/IBM/ephox/application.conf -Dcom.ibm.xml.xlxp.jaxb.opti.level=3 -XtlhPrefetch -XX:+HeapDumpOnOutOfMemoryError

\-XX:HeapDumpPath=${SERVER\_LOG\_ROOT}/heapdump.%Y%m%d.%H%M%S.%pid.txt -Dderby.system.home=${USER\_INSTALL\_ROOT}/PortalServer/derby