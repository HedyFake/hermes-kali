# 🌍 OSINT

Open-source intelligence: username, email, domain, people & infrastructure.

## Tools Utama & Contoh Penggunaan

### 1. sherlock — cari username di banyak situs
```bash
sherlock targetuser
```

### 2. maigret — username OSINT (lebih luas)
```bash
maigret targetuser
```

### 3. theHarvester — email/host/subdomain
```bash
theHarvester -d target.com -b google,bing,duckduckgo -l 500
```

### 4. GHunt — investigasi akun Google
```bash
ghunt email target@gmail.com
```

### 5. holehe — cek email terdaftar di situs mana
```bash
holehe target@gmail.com
```

### 6. spiderfoot — automasi OSINT (GUI/CLI)
```bash
spiderfoot -l 127.0.0.1:5001
spiderfoot -s target.com -o tab
```

## Workflow Rekomendasi
```
theHarvester/spiderfoot (lebar) → sherlock/maigret (username) → holehe/ghunt (email) → korelasi manual
```

> ⚠️ Gunakan hanya untuk recon berizin / investigasi sah. Hormati privasi & hukum setempat.
