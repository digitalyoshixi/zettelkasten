---
tags:
  - security
---
A protocol using [[Transport Layer Security|TLS]] between two services that must trust eachother. Used often in [[Microservices]].
# Protocol
1. Client connects to server
2. Server returns TLS certificaite
3. Client verifies TLS certificate
4. Client sends their own client certificate
5. Server verifies client certificate
6. Server grants access
7. Setup encrypted channel