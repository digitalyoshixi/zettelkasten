---
tags:
  - web
  - security
---
An attack that allows previous cache busting parameters to be hidden in non-cache busting parameters so that they dont affect cache key. Involves abusing discrepancies between front end and back end regarding `;`
```
?unkeyed_param=value;cache_buster=value
```
# Example
![[Parameter Cloaking-20261205053626712.webp|800]]
![[Parameter Cloaking-20261205053652638.webp]]