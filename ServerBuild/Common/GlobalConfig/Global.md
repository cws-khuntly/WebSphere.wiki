---
date: 2025-05-08 13:35:44
created: 2025-05-08 13:34:57
categories:
- WebSphere / Server Build / Common Configuration / Cell Configuration
---

## Cell-level Configuration

Login to the ISC

Navigate to Resources -> Mail -> Mail providers

Change "Scope" from "All Scopes" to Cell=dmgrCell01

Select "Built-in Mail Provider"

Select "Mail Sessions"

Click "New"

 \- Name: NotificationMailSession

 \- JNDI name: NotificationMailSession

 \- Server: smtp.cwsna.com

 \- User: wasadm

 \- Password: See PAM

Click "OK"