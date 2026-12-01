# 🎯 Fuzzing

Menemukan bug/crash lewat input acak/terstruktur: file, protokol, API.

## Tools Utama & Contoh Penggunaan

### 1. AFL++ — coverage-guided fuzzer
```bash
afl-fuzz -i seeds/ -o out/ -- ./target @@
```

### 2. boofuzz — network protocol fuzzer (Python)
```bash
python3 fuzz_script.py   # definisikan s_initialize, s_string, dsb.
```

### 3. honggfuzz — feedback-driven fuzzer
```bash
honggfuzz -i seeds/ -- ./target ___FILE___
```

### 4. radamsa — mutation-based test generator
```bash
radamsa sample.txt > mutated.txt
echo "test" | radamsa
```

### 5. Peach / peach-fuzzer — model-based fuzzing
```bash
peach -p mypit.xml
```

### 6. spike — protocol fuzzing toolkit
```bash
generic_send_tcp 192.168.1.10 80 script.spk 0 0
```

## Workflow Rekomendasi
```
siapkan harness + seed corpus → fuzz (AFL++/honggfuzz) → triage crash → minimize → analisa (gdb/RE)
```
