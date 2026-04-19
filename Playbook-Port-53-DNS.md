# 🔑 Port 53 — DNS is Open

> DNS (Domain Name System) — can reveal subdomains, internal hostnames, and sometimes allow zone transfers.

---

## Step 1: Identify the Domain
```bash
nmap -sC -sV -p53 <TARGET>
nslookup
> server <TARGET>
> <TARGET_IP>
```

## Step 2: Zone Transfer (Jackpot if it works!)
```bash
dig @<TARGET> <DOMAIN> AXFR
dig @<TARGET> <DOMAIN> AXFR +nocookie

# If you don't know the domain yet:
nslookup -query=any <TARGET_IP> <TARGET>
```

## Step 3: Record Enumeration
```bash
dig @<TARGET> <DOMAIN> ANY
dig @<TARGET> <DOMAIN> A
dig @<TARGET> <DOMAIN> AAAA
dig @<TARGET> <DOMAIN> MX
dig @<TARGET> <DOMAIN> NS
dig @<TARGET> <DOMAIN> TXT
```

## Step 4: Reverse Lookup
```bash
dig @<TARGET> -x <TARGET_IP> +nocookie
nslookup <TARGET_IP> <TARGET>
```

## Step 5: Subdomain Brute Force
```bash
dnsenum --dnsserver <TARGET> --enum <DOMAIN>
fierce --domain <DOMAIN> --dns-servers <TARGET>

# Using dig in a loop
for sub in $(cat /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt); do
  dig @<TARGET> $sub.<DOMAIN> +short | grep -v "^$" && echo "$sub.<DOMAIN>"
done
```

> 📖 **Detailed notes:** [[DNS|Pentest-Notes-Protocols-And-Services-Port-53-Dns]]
