---
date: 2025-05-08 15:22:54
created: 2025-05-08 15:22:51
categories:
- WebSphere / Server Build / Plugin
---

## Plugin Tuning

Login to the ISC

Navigate to Servers -> Web servers

For each webserver, perform the following steps:

Select "Plug-in properties"

Select "Caching"

Check "Enable Edge Side Include (ESI) processing to cache the response

Check "Enable invalidation monitor to receive notifications"

 \- Maximum cache size: 10240

Click "OK"

Save changes