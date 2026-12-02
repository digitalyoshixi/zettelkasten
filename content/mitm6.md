---
tags:
  - security
---
A man in the middle poisoner. Often for [[Web Proxy Auto Discovery Protocol|WPAD]] poisoning.
```
mitm6 -i eth0 -d $DOMAIN
```
# Check for DHCPv6
```
sudo tcpdump -i eth0 'port 546 or port 547'
```