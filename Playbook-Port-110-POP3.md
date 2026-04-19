# 📬 Port 110 — POP3 is Open

> POP3 (Post Office Protocol) — retrieve emails. May contain sensitive data and credentials.

---

## Step 1: Nmap Scripts
```bash
nmap -sC -sV -p110 <TARGET>
nmap --script pop3-capabilities,pop3-ntlm-info -p110 <TARGET>
```

## Step 2: Connect & Login
```bash
telnet <TARGET> 110
USER <username>
PASS <password>
LIST       # List messages
RETR 1     # Read message 1
RETR 2     # Read message 2
```

## Step 3: Brute Force
```bash
hydra -L users.txt -P passwords.txt pop3://<TARGET>
```

## Step 4: Read All Emails
After login, read every email — look for:
- Credentials in plaintext
- Internal hostnames/IPs
- Password reset links
- Configuration details

> 📖 **Detailed notes:** [[POP3|Pentest-Notes-Protocols-And-Services-Pop3-Port-110]]
