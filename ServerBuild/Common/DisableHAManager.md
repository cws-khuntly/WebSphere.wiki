---
date: 2025-05-08 13:37:06
created: 2025-05-08 13:36:55
categories:
- WebSphere / Server Build / Common Configuration
---

## Disable HAManager

**NOTE**: If the HA Manager service is disabled for ANY server in the cell, it MUST be disabled for ALL servers in the cell.

Login to the ISC

Navigate to Servers -> WebSphere application servers

For each application server, perform the following steps:

Under "Additional Properties", select "Core group service"

 \- Uncheck "Enable service at server start-up"

 \- Uncheck "Enable activation"

 \- Click "OK"

Save changes