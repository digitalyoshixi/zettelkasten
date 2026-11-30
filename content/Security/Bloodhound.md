---
tags:
  - windows
  - security
---
A tool used to scan a [[Windows Active Directory|AD]] network for all objects, users, etc.
# WebUI Installation
```
wget https://raw.githubusercontent.com/SpecterOps/BloodHound/refs/heads/main/examples/docker-compose/docker-compose.yml
```
```
docker compose up
```
- Note down the bloodhound admin password
- Go to http://127.0.0.1:8080
- `admin : <PASSWORD_YOU_COPIED>`
- Go to http://127.0.0.1:7474 for [[Neo4J]]
# Neo4J Queries
### User Descriptions
```
MATCH (u:USER) RETURN u.name, u.description
```
### Computer Descriptions
```
MATCH (c:Computer)
WHERE c.description IS NOT NULL
RETURN c.name AS Computer, c.description as Description
```
# Ingestors
- [[bloodhound-python]]
- [[rusthound]]