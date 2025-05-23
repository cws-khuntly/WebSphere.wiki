---
date: 2025-05-08 14:04:10
created: 2025-05-08 14:02:48
categories:
- WebSphere / Server Build / Common Configuration / nodeagent
---

## JVM Configuration

Select "Process Definition" under "Java and Process Management"

Select "Java Virtual Machine"

 \- Uncheck "Verbose class loading"

 \- Uncheck "Verbose garbage collection"

 \- Uncheck "Verbose JNI"

 \- Initial heap space: 512

 \- Maximum heap space: 512

 \- Uncheck "Run HProf"

 \- Uncheck "Debug mode"

  \- Leave "Debug arguments" populated with the default values

 \- Enter the following in the "Generic JVM arguments" textbox: [Generic JVM Arguments for nodeagents](onenote:#Generic JVM Arguments for nodeagent servers&section-id={94DAE17C-3906-4EF2-87E7-1CBEC25AD57C}&page-id={7D130A43-74B8-4C61-B9AC-0D07EF9D5831}&end&base-path=https://d.docs.live.net/695f42c59c29bbc9/Documents/WebSphere/Documentation/WebSphere/WebSphere/Application%20Server%20Build.one)

 \- Click "OK"

Select "Process Execution"

 \- Run as user: The desired service account ID

 \- Run as group: The primary group for the "Run as user" account

 \- Click "OK"

Save changes