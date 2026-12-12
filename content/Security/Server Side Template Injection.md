---
tags:
  - web
  - security
aliases:
  - SSTI
---
Exploiting [[Templating Language]] engines that take user input to use for creating dynamic pages.
![[Server Side Template Injection-20251121191530368.webp]]
# Testing
Try inputting:
```
${{<%[%'"}}%\.
```
See if an exception is raised
Or
![[Server Side Template Injection-20261203023206428.webp]]
- `{{7*'7'}}` is `49` in twig
- `{{7*'7'}}` is `7777777` in jinja
Otherwise, try `<%=foobar%>`
# Templates
- [[Jinja Template]]
- [[Twig Template]]
- [[Tornado Template]]
- [[ERB]]
- [[Freemarker]]
- [[Handlebars]]
- [[Django Template Language]]
# Cheat Sheet
https://www.cobalt.io/blog/a-pentesters-guide-to-server-side-template-injection-ssti