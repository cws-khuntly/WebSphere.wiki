---
date: 2025-05-08 13:32:25
created: 2025-05-08 13:32:14
categories:
- WebSphere / Server Build / Common Configuration / Logging/Tracing / Portal Server
---

## Web Container Logging Changes

Under "Web Container Settings", select "Web container transport chains"

Select "WCInboundDefault"

Select "HTTP inbound channel (HTTP\_2)"

 \- Check "Enable logging"

 \- Expand "NCSA Access logging"

  \- Ensure "Use global logging service" is selected

 \- Expand "Error logging"

  \- Ensure "Use global logging service" is selected

 \- Select "Custom properties"

 \- Click "New"

 \- Add the following custom property:

  \- Name: accessLogFormat

  \- Value: \[DX\_UST\] %t %h "%{User-Agent}i" "%{X-Forwarded-For}i" \[/DX\_UST\]

  \- Click "OK"

Navigate back to "Web container transport chains"

Select "WCInboundDefaultSecure"

Select "HTTP inbound channel (HTTP\_4)"

 \- Check "Enable logging"

 \- Expand "NCSA Access logging"

  \- Ensure "Use global logging service" is selected

 \- Expand "Error logging"

  \- Ensure "Use global logging service" is selected

 \- Select "Custom properties"

 \- Click "New"

 \- Add the following custom property:

  \- Name: accessLogFormat

  \- Value: \[DX\_UST\] %t %h "%{User-Agent}i" "%{X-Forwarded-For}i" \[/DX\_UST\]

  \- Click "OK"

Save changes