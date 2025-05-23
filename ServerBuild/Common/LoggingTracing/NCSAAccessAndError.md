---
date: 2025-05-08 13:32:13
created: 2025-05-08 13:31:59
categories:
- WebSphere / Server Build / Common Configuration / Logging/Tracing
---

## NCSA Access/Error Logging

Under "Troubleshooting", select "Logging and tracing"

Select "NCSA access and HTTP error logging"

 \- Check "Enable logging service at server start-up"

 \- Check "Enable access logging"

  \- Access log file path: ${SERVER\_LOG\_ROOT}/http\_access.log

  \- Access log maximum size: 50

  \- Maximum number of historical files: 10

 \- Check "Enable error logging"

  \- Error log file path: ${SERVER\_LOG\_ROOT}/http\_error.log

  \- Error log maximum size: 50

  \- Maximum number of historical files: 10

  \- Error logging level: Warning

 \- Click "OK"

Save changes