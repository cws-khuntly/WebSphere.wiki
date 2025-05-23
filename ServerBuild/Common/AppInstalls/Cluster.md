---
date: 2025-05-08 13:56:36
created: 2025-05-08 12:56:42
categories:
- WebSphere / Server Build / Common Configuration / Logging/Tracing / Application Installations
---

Cluster-wide applications

Login to the ISC

Navigate to Applications -> Application Types -> WebSphere enterprise applications

Click "Install"

Select "Remote file system" and click "Browse"

Select dmgrNode

Navigate to AppServer/installableApps

Select "CacheMonitor.ear"

Click "Next"

Selected "Detailed"

Click "Next"

Click "Continue"

Click "Next" on Step 1

Map modules:

 - Select the checkbox next to the Dynamic Cache Monitor module

 - Select all appropriate clusters

 - Click "Apply"

Click "Next" on Step 2

Click "Next" on Step 3

Click "Next" on Step 4

Click "Next" on Step 5

Click "Next" on Step 6

Click "Next" on Step 7

Select the checkbox next to the "administrator" role and click "Map Users…"

 - In the "Search string" field, enter wasadm

 - Click Search

 - Select wasadm in the "Available" box and click the left arrow to move it to the "Selected" box

 - Click "OK"

Click "Next" on Step 8

Click "Next" on Step 9

Click "Next" on Step 10

Click "Finish" on Step 11
