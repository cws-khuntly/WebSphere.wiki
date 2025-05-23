---
date: 2025-05-08 14:43:34
created: 2025-05-08 14:43:24
categories:
- WebSphere / Server Build / Common Configuration / Portal Servers / Tuning
---

## Web Container Tuning

Login to the ISC

Navigate to Servers -> Server Types -> WebSphere Application Servers

For each Portal server, perform the following steps:

Select Web Container Settings -> Web container

 \- Check "Enable servlet and command caching"

 \- Click "OK"

Select Portlet Container Settings -> Portlet container

 \- Check "Enable portlet fragment cache"

 \- Click "OK"

Save changes