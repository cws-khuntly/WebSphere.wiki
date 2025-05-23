---
date: 2025-05-08 14:46:28
created: 2025-05-08 14:46:18
categories:
- WebSphere / Server Build / Portal Server / Remote Search Services
---

## Configure CSI Inbound/Outbound Security

Login to the ISC

Navigate to Security -> Global Security -> expand RMI/IIOP security

Select CSIv2 inbound communications

 \- Check "Use identity assertion"

 \- Add the appropriate server name in the "Trusted identities" field

  \- **NOTE**: If multiple servers are required, enter each identity separated with a "|" character

Save changes

Navigate to Security -> Global Security -> expand RMI/IIOP security

Select CSIv2 outbound communications

 \- Check "Use identity assertion"

 \- Select "Use server trusted identity"

Save changes
