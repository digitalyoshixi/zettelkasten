---
tags:
  - security
  - web
aliases:
  - Server Side Parameter Pollution
---
A [[Server Side Request Forgery|SSRF]] vulnerability where request's HTTP parameters end up overwriting parameters the server inserts. Can be used to:
- Break access control
- Modify application data
# Example
Original request is of the format:
```
GET /userSearch?name=peter&back=/home
```
Server then sends this request to backend
```
GET /users/search?name=peter&publicProfile=true
```
# Testing
- For all your parameters, try adding query characters (`#`, `&`, `=`) and see if anything breaks
	- `#` [[Fragment Identifier]] truncates the request (make sure to url encode this)
	- `&` [[URL Query Parameter]] to add new parameters (make sure to url encode this)
- Try the same parameter twice. If it concatenates or does something weird in response it hints to 
# Lab
- https://portswigger.net/web-security/learning-paths/api-testing/api-testing-testing-for-server-side-parameter-pollution-in-the-query-string/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string#