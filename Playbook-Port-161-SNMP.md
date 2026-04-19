# 📟 Port 161 — SNMP is Open

> SNMP (Simple Network Management Protocol) — can leak system info, running processes, users, and even credentials.

---

## Step 1: Community String Brute Force
```bash
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp-onesixtyone.txt <TARGET>

# Common strings to try: public, private, manager
```

## Step 2: SNMP Walk
```bash
# Full walk with discovered community string
snmpwalk -v2c -c <COMMUNITY> <TARGET>

# Specific useful OIDs:
snmpwalk -v2c -c <COMMUNITY> <TARGET> 1.3.6.1.2.1.25.1.6.0     # System processes  
snmpwalk -v2c -c <COMMUNITY> <TARGET> 1.3.6.1.2.1.25.4.2.1.2   # Running processes
snmpwalk -v2c -c <COMMUNITY> <TARGET> 1.3.6.1.2.1.25.6.3.1.2   # Installed software
snmpwalk -v2c -c <COMMUNITY> <TARGET> 1.3.6.1.4.1.77.1.2.25    # User accounts
snmpwalk -v2c -c <COMMUNITY> <TARGET> 1.3.6.1.2.1.6.13.1.3     # TCP connections
```

## Step 3: Extract Useful Info
```bash
# Using snmp-check for formatted output
snmp-check <TARGET> -c <COMMUNITY>

# Nmap
nmap -sU --script snmp-info,snmp-brute,snmp-processes,snmp-interfaces -p161 <TARGET>
```

**Look for:**
- Usernames in running processes
- Passwords in command-line arguments
- Internal IP addresses
- Software versions for known exploits

> 📖 **Detailed notes:** [[SNMP|Pentest-Notes-Protocols-And-Services-Ports-161-162-Snmp]]
