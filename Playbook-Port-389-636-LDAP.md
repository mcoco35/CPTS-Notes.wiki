# 📂 Port 389/636 — LDAP is Open

> LDAP (Lightweight Directory Access Protocol) — the directory service for Active Directory. Goldmine for enumeration.

---

## Step 1: Nmap Scripts
```bash
nmap -sC -sV -p389,636 <TARGET>
nmap --script ldap-search,ldap-brute,ldap-rootdse -p389 <TARGET>
```

## Step 2: Anonymous Bind
```bash
# Try anonymous access
ldapsearch -x -H ldap://<TARGET> -b "" -s base namingContexts

# Get the base DN, then enumerate everything
ldapsearch -x -H ldap://<TARGET> -b "DC=<DOMAIN>,DC=<TLD>" -s sub "(objectClass=*)"
```

## Step 3: Enumerate Users
```bash
# All users
ldapsearch -x -H ldap://<TARGET> -b "DC=<DOMAIN>,DC=<TLD>" "(objectClass=user)" sAMAccountName description memberOf

# Look for descriptions (often contain passwords!)
ldapsearch -x -H ldap://<TARGET> -b "DC=<DOMAIN>,DC=<TLD>" "(objectClass=user)" sAMAccountName description | grep -A1 description
```

## Step 4: Authenticated LDAP
```bash
ldapsearch -x -H ldap://<TARGET> -D '<USER>@<DOMAIN>' -w '<PASS>' -b "DC=<DOMAIN>,DC=<TLD>" "(objectClass=user)" sAMAccountName memberOf

# Find computers
ldapsearch -x -H ldap://<TARGET> -D '<USER>@<DOMAIN>' -w '<PASS>' -b "DC=<DOMAIN>,DC=<TLD>" "(objectClass=computer)" name
```

## Step 5: Password in Description
This is a common finding — admins put passwords in user descriptions:
```bash
ldapsearch -x -H ldap://<TARGET> -b "DC=<DOMAIN>,DC=<TLD>" "(description=*pass*)" sAMAccountName description
```

> 📖 **Detailed notes:** [[LDAP|Pentest-Notes-Protocols-And-Services-Ports-389-636-Ldap]] · [[ldapsearch Tool|Pentest-Notes-Active-Directory-Pentesting-Tools-Ldapsearch]]
