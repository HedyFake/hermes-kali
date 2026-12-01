# 🔍 Information Gathering

Kategori tools untuk mengumpulkan data target sebelum eksploitasi:
DNS enumeration, port scanning, subdomain, teknologi fingerprint, dll.

## Tools Utama & Contoh Penggunaan

### 1. Nmap — port & service scanner
```bash
nmap -sS -sV -O -p- 192.168.1.0/24
nmap -sC -sV -oA scan_report 10.10.10.5
nmap -Pn -p 80,443 --script http-title,http-headers target.com
```

### 2. Amass — attack surface mapping (subdomain)
```bash
amass enum -d target.com -o subs.txt
amass intel -whois -d target.com
```

### 3. Subfinder — subdomain discovery
```bash
subfinder -d target.com -all -silent -o subs.txt
```

### 4. theHarvester — email, host, employee OSINT
```bash
theHarvester -d target.com -b google,bing,linkedin -l 500
```

### 5. dnsx / dnsrecon / dnsenum — DNS recon
```bash
dnsx -d target.com -a -resp -silent
dnsrecon -d target.com -t std,brt -D /usr/share/wordlists/dns.txt
```

### 6. whatweb / webanalyze — fingerprinting web tech
```bash
whatweb -a 3 https://target.com
```

### 7. httpx — probe host hidup
```bash
cat subs.txt | httpx -status-code -title -tech-detect -o alive.txt
```

### 8. shodan / censys CLI — passive recon
```bash
shodan host 1.1.1.1
```

### 9. maltego — graph OSINT (GUI)
```bash
maltego
```

### 10. dmitry — deepmagic info gather
```bash
dmitry -winsepfb target.com
```

### 11. urlcrazy — typo-squatting domain
```bash
urlcrazy -r target.com
```

### 12. massdns — high-speed DNS resolver
```bash
massdns -r resolvers.txt -t A -o S subs.txt > resolved.txt
```

## Workflow Rekomendasi
```
subfinder → httpx → whatweb → nmap → nuclei
```
