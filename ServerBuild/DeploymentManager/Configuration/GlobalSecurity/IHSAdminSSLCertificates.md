---
date: 2025-05-08 15:22:20
created: 2025-05-08 15:22:08
categories:
- WebSphere / Server Build / Deployment Manager / Configuration / Global Security
---

## Add IHS Administrative server SSL certificates

Login to the ISC

Navigate to Global Security -> SSL certificate and key management

Add the SSL certificate for the IHS Administration Webserver

Retrieve from port

 \- Host: admin.${WEBSERVER\_FQDN}

 \- Port: 636

 \- SSL configuration for outbound connection: CellDefaultSSLSettings (default value)

 \- Alias: admin.${WEBSERVER\_FQDN}

Click Retrieve signer information

Click "OK"

Save changes
