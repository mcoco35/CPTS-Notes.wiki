# 📧 Port 25 — SMTP is Open

> SMTP (Simple Mail Transfer Protocol) — can enumerate valid users and sometimes relay mail for phishing.

---

## Step 1: Nmap Scripts
```bash
nmap -sC -sV -p25 <TARGET>
nmap --script smtp-commands,smtp-enum-users,smtp-ntlm-info,smtp-open-relay -p25 <TARGET>
```

## Step 2: User Enumeration
```bash
# VRFY method
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt -t <TARGET>

# RCPT method
smtp-user-enum -M RCPT -U users.txt -t <TARGET>

# EXPN method
smtp-user-enum -M EXPN -U users.txt -t <TARGET>
```

## Step 3: Manual Enumeration
```bash
telnet <TARGET> 25
HELO test.local
VRFY root
VRFY admin
MAIL FROM: attacker@evil.com
RCPT TO: admin@<DOMAIN>
```

## Step 4: Check Open Relay
```bash
# If open relay, you can send phishing emails
nmap --script smtp-open-relay -p25 <TARGET>

# Manual test
telnet <TARGET> 25
HELO test
MAIL FROM:<attacker@evil.com>
RCPT TO:<victim@external.com>
DATA
Subject: Test
This is a test
.
```

## Step 5: Gather Domain Info
SMTP often leaks internal domain names and server info through banners and NTLM auth:
```bash
nmap --script smtp-ntlm-info -p25 <TARGET>
```

> 📖 **Detailed notes:** [[SMTP|Pentest-Notes-Protocols-And-Services-25-Smtp]] · [[Email Services|Pentest-Notes-Protocols-And-Services-Email-Services]]
