# 🌐 Web Application Analysis

Pengujian aplikasi web: directory brute force, injeksi, XSS, CMS, fuzzing parameter.

## Tools Utama & Contoh Penggunaan

### 1. Burp Suite — intercepting proxy (GUI)
```bash
burpsuite
```

### 2. sqlmap — SQL injection otomatis
```bash
sqlmap -u 'https://target.com/item?id=1' --batch --risk=3 --level=5 --dbs
```

### 3. ffuf / feroxbuster / gobuster / dirb — directory & vhost brute force
```bash
ffuf -u https://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt
feroxbuster -u https://target.com -w /usr/share/wordlists/dirb/common.txt
gobuster dir -u https://target.com -w common.txt
```

### 4. wpscan — WordPress scanner
```bash
wpscan --url https://target.com --enumerate vp,vt,u
```

### 5. xsstrike / dalfox — XSS scanner
```bash
dalfox url https://target.com --deep-domxss
xsstrike -u "https://target.com/?q=test"
```

### 6. commix — command injection
```bash
commix --url='https://target.com/?p=1' --batch
```

### 7. arjun / paramspider — parameter discovery
```bash
arjun -u https://target.com
paramspider -d target.com
```

## Workflow Rekomendasi
```
whatweb → feroxbuster → arjun → sqlmap/dalfox/commix → nuclei
```
