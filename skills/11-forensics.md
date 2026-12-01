# 🔎 Forensics

Analisis disk & memori, carving file, inspeksi firmware, imaging.

## Tools Utama & Contoh Penggunaan

### 1. Autopsy / Sleuth Kit — disk forensics (GUI)
```bash
autopsy
```

### 2. Volatility — memory forensics
```bash
vol -f memory.dmp windows.info
vol -f memory.dmp windows.pslist
vol -f memory.dmp windows.netscan
```

### 3. binwalk — analisa & extract firmware
```bash
binwalk firmware.bin
binwalk -e firmware.bin
```

### 4. foremost — file carving
```bash
foremost -i disk.img -o output_dir
```

### 5. guymager — forensic imaging (GUI)
```bash
guymager
```

## Workflow Rekomendasi
```
imaging (guymager) → disk (autopsy) → memory (volatility) → carving (foremost/binwalk) → laporan
```
