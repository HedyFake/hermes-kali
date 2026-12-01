# 📱 Mobile (Android/iOS)

Static & dynamic analysis aplikasi mobile, hooking, pengujian keamanan.

## Tools Utama & Contoh Penggunaan

### 1. apktool — unpack/repack APK
```bash
apktool d app.apk -o app_src
apktool b app_src -o app_mod.apk
```

### 2. jadx — decompile ke Java
```bash
jadx -d out app.apk
jadx-gui app.apk
```

### 3. frida — dynamic instrumentation / hooking
```bash
frida-ps -U
frida -U -f com.target.app -l bypass.js --no-pause
```

### 4. MobSF — mobile security framework (static+dynamic)
```bash
mobsf
# upload APK/IPA ke UI http://127.0.0.1:8000
```

### 5. objection — runtime exploration (tanpa root)
```bash
objection -g com.target.app explore
# android sslpinning disable
```

### 6. drozer — Android attack surface
```bash
drozer console connect
run app.package.list
```

## Workflow Rekomendasi
```
MobSF (static awal) → jadx/apktool (analisa kode) → frida/objection (runtime, SSL bypass) → drozer (IPC/komponen)
```
