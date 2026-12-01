# ☁️ Cloud Security

Enumerasi & audit AWS/Azure/GCP, pencarian secret, konfigurasi keliru.

## Tools Utama & Contoh Penggunaan

### 1. cloud_enum — enumerasi aset cloud publik
```bash
cloud_enum -k target-company
```

### 2. ScoutSuite — audit konfigurasi multi-cloud
```bash
scout aws
scout azure --cli
```

### 3. Pacu — AWS exploitation framework
```bash
pacu
# import_keys; run <module>
```

### 4. trufflehog — cari secret di repo/git
```bash
trufflehog git https://github.com/org/repo
trufflehog filesystem ./src
```

### 5. awscli (recon berbasis kredensial)
```bash
aws sts get-caller-identity
aws s3 ls
aws iam list-users
```

## Workflow Rekomendasi
```
cloud_enum (aset publik) → trufflehog (secret bocor) → awscli (validasi akses) → ScoutSuite/Pacu (audit/eksploitasi sesuai scope)
```
