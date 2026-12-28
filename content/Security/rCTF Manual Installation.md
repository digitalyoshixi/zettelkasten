---
tags:
---
# Clone
1. `git clone https://github.com/otter-sec/rctf.git`
2. `cd rctf`
3. `bun i`
# Create Configs
1. Create `rctf.d/01-base.yaml`
2. `openssl rand -base64 32`
```
ctfName: My CTF
origin: https://ctf.example.com
tokenKey: <base64-encoded-32-byte-key>

database:
  sql: postgres://user:password@localhost:5432/rctf
  redis: redis://localhost:6379
  migrate: before

startTime: 1735689600000
endTime: 1735776000000

divisions:
  open: Open
```
# Setup PostgreSQL
1. `sudo pacman -S postgresql`
2. `sudo -iu postgres`
3. `initdb --locale $LANG -E UTF8 -D '/var/lib/postgres/data`
4. `exit`
5. `sudo systemctl enable postgresql.service`
6. `sudo systemctl start postgresql.service`
7. `sudo -iu postgres`
8. `create role daniel with superuser login createdb;`
9. `psql`
10. `ALTER USER daniel with PASSWORD password123;`
11. `CREATE DATABASE rctf;`
12. Modify the config file postgres configuration
# Setup Redis
1. `sudo pacman -S redis`
2. `systemctl enable redis`
3. `systemctl start redis`
# Run Migrations
1. `bun run db:migrate`
2. `bun dev`
# Setup Admin User
1. Create a new user through the website
2. `bun rctf user promote admin@example.com`
3. Go to the admin page