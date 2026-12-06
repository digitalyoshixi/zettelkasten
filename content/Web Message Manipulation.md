---
tags:
  - web
  - security
---
An attack against [[Web Message]].
# Testing
- Look for `window.addEventListener('message', function(e) {...})`
- Set some debug points in this handler function
- Experiment in the browser debug console `window.postMessage('yourdata', '*')` and look for [[DOM Vulnerabilities]] sinks