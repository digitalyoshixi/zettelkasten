---
tags:
  - web
  - security
---
An attack involving [[HTTP Smuggling|HTTP Request Smuggling]] where load balancers assume all requests in the same connection are for the same host. Can allow for [[Host Header Injection Vulnerability]] where server-side hosts are accessed.

# Example
- https://portswigger.net/web-security/host-header/exploiting/lab-host-header-host-validation-bypass-via-connection-state-attack
- The second request can forge its host to access internal admin panel
![[Connection State Attack-20261129021620517.webp]]
![[Connection State Attack-20261129021634844.webp]]