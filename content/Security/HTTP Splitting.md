---
tags:
  - security
  - web
---
An attack against the parsing of a [[Rest API|HTTP Request]] that allows smuggling of a seperate malicious request.
- From one request, a second request is smuggled in, you this response to the second request is returned to the next request
- If another user sends a request and consumes your poisoned request, you can send a request right after to get their good request (which may contain session information)
Often occurs when you can input `\r\n` [[Carriage Return Line Feed]] to create new lines through user input.