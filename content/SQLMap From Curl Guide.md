---
tags:
  - web
  - security
---
 1. Copy request as cURL
 ![[SQLMap From Curl Guide-20261206070717004.webp]]
 2. Paste command
![[SQLMap From Curl Guide-20261206070744628.webp]]
3. Change curl to sqlmap, add `-u` before URL, add your vulnerable input (e.g `-p 'sort-by` ) and `-batch`
![[SQLMap From Curl Guide-20261206070840955.webp]]