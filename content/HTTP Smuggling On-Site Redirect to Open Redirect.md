---
tags:
  - web
  - security
---
# Host Header Abuse (Local Urls)
Abuses sites that trust Host header for creating URLs.
![[HTTP Smuggling On-Site Redirect to Open Redirect-20261206054848306.webp]]
# Location Header Abuse (Root Urls)
Abuses sites that trust Location header for creating URLs, converts a path `/` into the protocol `http://` path instead of the route path.
![[HTTP Smuggling On-Site Redirect to Open Redirect-20261206055155164.webp]]