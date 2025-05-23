---
date: 2025-05-08 13:55:22
created: 2025-05-08 13:55:08
categories:
- WebSphere / Server Build / Common Configuration
---

## Cookie Security

Login to the ISC

Navigate to Servers -> Server Types -> WebSphere Application Servers  
For each Application server, perform the following steps:  
<br>
Select Web Container Settings -> Web container  
Click "Custom Properties"

Add the following custom property:

 \- Name: com.ibm.ws.webcontainer.HTTPOnlyCookies

 \- Value: \*

 \- Name: com.ibm.ws.webcontainer.disablexPoweredBy

 \- Value: true

Save changes