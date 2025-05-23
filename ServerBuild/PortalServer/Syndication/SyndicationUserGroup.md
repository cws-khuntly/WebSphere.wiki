---
date: 2025-05-08 15:15:25
created: 2025-05-08 15:15:10
categories:
- WebSphere / Server Build / Portal Server / Syndication
---

## Create syndication user/group

Login to the ISC

Navigate to Users and Groups -> Manage Groups

Create wcmsyndicators group

Click "Create…"

 \- Group name: wcmsyndicators

Click "Create"

Navigate to Users and Groups -> Manage Users

Create wcmsyndicator user

Click "Create..."

 \- User ID: wcmsyndicator

 \- First name: wcm

 \- Last name: syndicator

 \- Password/Confirm Password: See PAM

Click "Create"

Navigate to Users and Groups -> Manage Users

Add wcmsyndicator to the wcmsyndicators group

Search for the wcmsyndicator account

Edit the account, and select the "Groups"tab

Click "Add…"

Search for the wcmsyndicators group

Click "Add"

Save changes

Navigate to System Adminstration -> Nodes

Select all nodes and click "Full Resynchronize"
