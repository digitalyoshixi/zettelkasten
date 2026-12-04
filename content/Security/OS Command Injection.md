---
tags:
  - security
  - web
---
An attack that involves exploiting web servers that take user parameters and send them as commands on the server's operating system.
- You can chain another command with `&`

```python
def ping():
    host = request.args.get("host", "127.0.0.1")
    output = os.popen(f"ping -c 1 {host}").read()
    return f"<pre>{output}</pre>"
```
# Chaining Commands
- `&` run another command after
- `&&` run another command if first command works
- `||` run another command if first command fails
- `?` acts as a wildcard for a single character
### Unix Only
- `;` run another command after
- `0x0a` or `\n`
- `$(cmd)` or \` for   [[Subshell]]
# Detection
- Try any of the chains
- Check blind command injection `& ping -c 10 127.0.0.1 &`
# Useful Commands
### Linux
- `whoami`
- `uname -a`
- `ifconfig`
- `netstat -an`
- `ps -ef`
### Windows
- `whoami`
- `ver`
- `ipconfig /all`
- `netstat -an`
- `tasklist`
# Techniques
- [[OS Command Ping Time Delay]]
- [[OS Command Injection File Redirection]]
- [[OS Command OAST Exfiltration]]
# Writeups
- https://ctftime.org/writeup/40900