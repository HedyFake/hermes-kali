# 📊 Reporting

Kolaborasi, manajemen temuan, analisa password, metadata, dan dokumentasi laporan.

## Tools Utama & Contoh Penggunaan

### 1. Dradis — reporting & kolaborasi
```bash
dradis
# akses UI https://127.0.0.1:3000
```

### 2. Faraday — collaborative pentest platform
```bash
faraday-server
faraday-client
```

### 3. pipal — analisa statistik password
```bash
pipal passwords.txt
```

### 4. MagicTree — data management & reporting
```bash
magictree
```

### 5. metagoofil — ekstraksi metadata dokumen publik
```bash
metagoofil -d target.com -t pdf,docx -l 100 -o meta_out
```

## Workflow Rekomendasi
```
kumpulkan temuan (dradis/faraday) → analisa (pipal/metagoofil) → susun laporan (ringkasan eksekutif + teknis + remediasi)
```
