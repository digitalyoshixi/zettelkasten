---
tags:
  - security
  - web
---
A burp suite extension to automatically brute force parameters of a request.
- Can be used to help with [[Web Cache Deception]] with cache buster
# Parameter Guessing
- Right click request >  Guess params
# CacheBuster
Adds a unique query string to every request you make, shows in `Logger` tab.
- Param Miner > Settings > Add Dynamic Cachebuster
# Specifying Working [[Cache Buster]]
If you find Origin works as the cache buster, 
![[Param Miner-20261205044813614.webp]]
# Finding Unkeyed Inputs
- Param Miner > Guess Headers
- Go to Issues pane to view results
- Go to Extensions > Installed > Param Miner > Output to view results