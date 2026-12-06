---
tags:
  - web
  - security
---
# Attack
- Find a local redirect that turns to open cross-site redirect ([[HTTP Smuggling On-Site Redirect to Open Redirect]])
- Find http discrepancy
- Redirect client to your own malicious js server
# Discrepancy
First request can poison, second request will eat everything up coming into the request that comes next so no headers or method names are overwritten
![[Burp Suite H2CL Request Smuggling Lab-20261206060452938.webp]]