---
tags:
  - web
  - security
---
An attack against web cache systems abusing cache key algorithms to trigger caching of XSS content.
Common cache keys include parts of request like:
- Request path
- `Host`
Inputs not used in cache key are `unkeyed`
Commonly starts caching based off # of requests sent.
# Exploitation
1. Find unkeyed inputs
	1. You can run [[Param Miner]] guess parameters to find unkeyed inputs
2. Create an input that creates a harmful response returned by backend (i.e [[Cross Site Scripting|XSS]])
3. Get response cached
# Techniques
- [[Web Cache Poisoning to XSS]]
- [[Web Cache Poisoning by Cookie]]
# Tools
- [[Param Miner]]