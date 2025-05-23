---
date: 2025-05-08 12:57:00
created: 2025-05-08 12:56:55
categories:
- WebSphere / Server Build / Deployment Manager / Configuration / JVM Configuration
---

## Generic JVM Arguments

\-Dibm.stream.nio=true -Djava.io.tmpdir=${WAS\_TEMP\_DIR} -Xdump:stack:events=allocation,filter=#10m -Xgcpolicy:gencon

\-Dcom.ibm.websphere.alarmthreadmonitor.threshold.millis=40000 -Xshareclasses:none -Dsun.reflect.inflationThreshold=0 -Djava.security.egd=file:/dev/./urandom

\-Dcom.sun.jndi.ldap.connect.pool.maxsize=200 -Dcom.sun.jndi.ldap.connect.pool.prefsize=200 -Dcom.sun.jndi.ldap.connect.pool.timeout=3000

\-Djava.net.preferIPv4Stack=true -Dsun.net.inetaddr.ttl=600 -Djava.awt.headless=true -Djava.compiler=NONE -Xnoagent

\-Dcom.ibm.cacheLocalHost=true -Dcom.ibm.xml.xlxp.jaxb.opti.level=3