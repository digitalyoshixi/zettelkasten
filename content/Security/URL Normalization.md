---
tags:
  - web
  - security
---
A cache discrepancy issue that doesn't url encode requests, and can return non-url encoded requests leading to XSS. Only works if sending through burp repeater as browsers automatically URL encode.
# Example
Sending through browser (url encodes):
![[URL Normalization-20261205061449711.webp]]
Sending non-url encoded:
![[URL Normalization-20261205061354424.webp]]