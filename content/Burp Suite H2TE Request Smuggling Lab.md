---
tags:
  - web
  - security
---
An attack abusing the fact that the front end is using HTTP 2 to see request content and backend is using transfer encoding to view content length.
# Attack
- HTTP 2 default considers all bytes as the content length, just set the TE to 0 and smuggle the second request in TE.
- User will always log in, we want the user's login response that contains the successful session token to be returned to us, so we poison smuggle a request so a response is queued that the user will get, and we get their subsequent 302 once we request again
First send is 200 response and response is now poisoned:
![[Burp Suite H2TE Request Smuggling Lab-20261206054011101.webp]]

if we consume our own poison, we get 404:
![[Burp Suite H2TE Request Smuggling Lab-20261206053957091.webp]]
Eventually it gets poisoned, and we get the 302 response
![[Burp Suite H2TE Request Smuggling Lab-20261206053936347.webp]]

# Automation
Send this request through intruder:
- Remove Content-length header update automatically
- Make resource pool with max concurrent as 1 and delay as 800ms
- Wait for 302 headers