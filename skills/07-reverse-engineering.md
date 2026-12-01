# 🔬 Reverse Engineering

Analisis binary, disassembly, decompile, debugging, unpack APK.

## Tools Utama & Contoh Penggunaan

### 1. Ghidra — disassembler + decompiler (GUI)
```bash
ghidra
```

### 2. radare2 / rizin — CLI RE framework
```bash
r2 -A ./binary
# di dalam: aaa; afl; pdf @main; VV
```

### 3. Cutter — GUI frontend radare2/rizin
```bash
cutter ./binary
```

### 4. jadx — decompile APK → Java
```bash
jadx -d out_dir app.apk
jadx-gui app.apk
```

### 5. apktool — unpack/repack APK
```bash
apktool d app.apk -o app_src
apktool b app_src -o app_mod.apk
```

### 6. frida — dynamic instrumentation
```bash
frida-ps -U
frida -U -f com.target.app -l hook.js --no-pause
```

### 7. objection — runtime mobile exploration
```bash
objection -g com.target.app explore
```

## Workflow Rekomendasi
```
file/strings → ghidra/r2 (statis) → frida/objection (dinamis) → patch/verifikasi
```
