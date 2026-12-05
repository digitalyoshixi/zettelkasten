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
1. Find [[Cache Buster]]
	1. You can run [[Param Miner]] guess parameters to find cache busters
	2. You can often see cache buster if using [[Pragma]] that it is being used
2. Find unkeyed inputs that reflect in output (can be used for [[Cross Site Scripting|XSS]], etc)
	1. You can run [[Param Miner]] guess parameters to find unkeyed inputs that cause changes in request response
	2. Sometimes the cache buster is also reflected in output, this can be used instead
3. Get response cached on the page the victim visits
# Common Cache Key Headers
- `Origin`
- `User-Agent` (might have to get this from another XSS vector)
# Techniques
- [[Cache Buster]]
- [[Pragma]]
- [[Web Cache Poisoning to XSS]]
- [[Web Cache Poisoning by Cookie]]
- [[Parameter Cloaking]]
- [[FAT Get]]
- [[URL Normalization]]
# Tools
- [[Param Miner]]