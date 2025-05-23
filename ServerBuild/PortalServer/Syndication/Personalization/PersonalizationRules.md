---
date: 2025-05-08 14:57:08
created: 2025-05-08 14:57:04
categories:
- WebSphere / Server Build / Portal Server / Syndication / Personalization Rules
---

## for now

Login to the Portal server hosting WCM

In the applications menu, select "Personalization"

Select the "Business Rules" tab

Click New -> Publish Server

 \- Name: "Publish to ${ENV}"

 \- Publish Servlet URL: [https://${SERVER\_FQDN}:${PORT\_NUMBER}/${CONTEXT\_ROOT}/pznpublish/pznpublishtarget](https://$%7bSERVER_FQDN%7d:$%7bPORT_NUMBER%7d/$%7bCONTEXT_ROOT%7d/pznpublish/pznpublishtarget)

 \- Workspace: blank, unless only a specific workspace is necessary

Click "Save"

Select the checkbox next to the new Publish Server

Click "Extra Actions -> Publish -> Publish Selected

Select the new publish server in the "Select the destination publish server" dropdown

Provide appropriate credentials

Click "Publish"
