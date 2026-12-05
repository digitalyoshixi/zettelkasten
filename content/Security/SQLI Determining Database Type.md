---
tags:
  - security
---
Can be chained with a [[SQL Select|SQL UNION]]
# Microsoft/[[MySQL]]
```
SELECT @@version
```
# [[Oracle Database]]
```
SELECT * FROM v$version
```
# [[PostgreSQL]]
```
SELECT version()
```
# Concatenation Determine
Also, you can very likely determine it with concatenation
```
Oracle	'foo'||'bar'
Microsoft	'foo'+'bar'
PostgreSQL	'foo'||'bar'
MySQL	'foo' 'bar' [Note the space between the two strings]
CONCAT('foo','bar')
```