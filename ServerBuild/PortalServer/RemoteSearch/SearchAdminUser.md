---
date: 2025-05-08 14:50:07
created: 2025-05-08 14:49:59
categories:
- WebSphere / Server Build / Portal Server / Remote Search Services
---

## Create/update SearchAdmin user

Login to the ISC

Navigate to Security -> Global Security

Under "Authentication", expand "Java Authentication and Authorization Service"

Select "J2C authentication data"

If there is an entry for "SearchAdminUser":

 \- Select "SearchAdminUser"

 \- Update the User ID as appropriate for the environment

 \- Update the password as appropriate for the user account

 \- Click "OK"

If there is not an entry for "SearchAdminUser"

Click "New…"

 \- Alias: SearchAdminUser

 \- User ID: wpsadmin

 \- Password: Appropriate password for the user account

 \- Click "OK"
