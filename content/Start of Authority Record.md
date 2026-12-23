---
tags:
  - networking
aliases:
  - SOA
---
A DNS record that defines the [[Authoritative Name Server]] for this [[DNS Zone]].
```
@ IN SOA authnameserver.catbird.net. danieladminuser.catbird.net. (
	2026122301 ; SERIAL
	86400      ; REFRESH (24h)
	7200       ; RETRY (2h)
	604800     ; EXPIRE (7d)
	300 )      ; MINIMUM / negative caching TTL (5m)
)
```
- First field `authnameserver.catbird.net` is the [[Authoritative Name Server]]