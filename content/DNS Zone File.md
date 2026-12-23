---
tags:
  - networking
aliases:
  - .zone
  - DNS File
---
This is the configuration used by the [[Authoritative Name Server]] to return DNS records for its managed [[DNS Zone]].
*Note that your DNS zone is not limited to domains you own, you may be able to serve malicious replies if anybody uses your authoritative name server*
# DNS Zone File
A `.zone` file defined for configuring your DNS server. Stored at `/etc/bind/zones` on your [[Authoritative Name Server]].
Requires a [[Start of Authority Record]]
```
$TTL 3600
$ORIGIN example.com

@       IN SOA  https://example.com. https://example.com. (
                2026122301 ; Serial (YYYYMMDDNN)
                3600       ; Refresh (1 hour)
                900        ; Retry (15 minutes)
                604800     ; Expire (7 days)
                300        ; Negative cache TTL (5 minutes)
        )

; Authoritative name servers
@       IN NS   https://example.com.
@       IN NS   https://example.com.

; Glue / host records for name servers
ns1     IN A    203.0.113.10
ns2     IN A    203.0.113.11

; Root and common records
@       IN A    203.0.113.50
@       IN AAAA 2001:db8::50
www     IN CNAME example.com.

; Mail routing
@       IN MX   10 https://example.com.
mail    IN A    203.0.113.60

; Verification and email policies
@       IN TXT  "v=spf1 a mx -all"
_dmarc  IN TXT  "v=DMARC1; p=reject; rua=mailto:dmarc@example.com"

; Subdomain delegation (optional)
lab     IN NS   https://example.com.
ns1.lab IN A    203.0.113.70
```