---
date: 2025-05-08 14:04:31
created: 2025-05-08 14:04:24
categories:
- WebSphere / Server Build / Common Configuration / nodeagent
---

## Generic JVM Arguments

\-Dibm.stream.nio=true -Djava.io.tmpdir=${WAS\_TEMP\_DIR} -Dcom.ibm.websphere.alarmthreadmonitor.threshold.millis=40000 -Xshareclasses:none -Djava.security.egd=file:/dev/./urandom

\-Djava.net.preferIPv4Stack=true -Dsun.net.inetaddr.ttl=600 -Djava.awt.headless=true -Dcom.ibm.xml.xlxp.jaxb.opti.level=3 -Dcom.ibm.cacheLocalHost=true