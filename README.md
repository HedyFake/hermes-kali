# 🔧 Hermes Agent Plugin: BlackArch Pentest Toolkit

Plugin skill untuk **Hermes Agent** yang mengkategorikan tools BlackArch Linux
berdasarkan kegunaan, lengkap dengan contoh penggunaan dan workflow interaktif
(khususnya WiFi attack dengan banyak pilihan).

## 📁 Struktur Direktori

```
hermes-plugin-blackarch/
├── plugin.yaml
├── workflows/
│   ├── wifi-attack.yaml
│   ├── web-pentest.yaml
│   └── ad-attack.yaml
├── skills/
│   ├── 01-information-gathering.md
│   ├── 02-vulnerability-analysis.md
│   ├── 03-web-app.md
│   ├── 04-database.md
│   ├── 05-password.md
│   ├── 06-wireless.md
│   ├── 07-reverse-engineering.md
│   ├── 08-exploitation.md
│   ├── 09-sniffing-spoofing.md
│   ├── 10-post-exploitation.md
│   ├── 11-forensics.md
│   ├── 12-reporting.md
│   ├── 13-social-engineering.md
│   ├── 14-active-directory.md
│   ├── 15-cloud-security.md
│   ├── 16-mobile.md
│   ├── 17-osint.md
│   └── 18-fuzzing.md
└── README.md
```

## 🧩 Ringkasan Kategori & Tools Utama (18 Kategori)

| #  | Kategori | Contoh Tools Kunci |
|----|----------|--------------------|
| 1  | 🔍 Information Gathering | nmap, amass, subfinder, theHarvester, httpx, dnsx, whatweb, maltego |
| 2  | 🛡️ Vulnerability Analysis | nikto, nuclei, openvas, lynis, bed, sfuzz |
| 3  | 🌐 Web App Analysis | burpsuite, sqlmap, ffuf, feroxbuster, wpscan, xsstrike, dalfox, commix |
| 4  | 🗄️ Database Assessment | sqlmap, sqlninja, jsql-injection, bbqsql, oscanner |
| 5  | 🔑 Password | hashcat, john, hydra, medusa, ncrack, crunch, cewl, responder |
| 6  | 📡 Wireless | aircrack-ng, airodump-ng, reaver, wifite, fluxion, wifiphisher, hostapd-mana |
| 7  | 🔬 Reverse Engineering | ghidra, radare2, cutter, jadx, apktool, frida, objection |
| 8  | 💥 Exploitation | metasploit, armitage, searchsploit, beef, termineter, routersploit |
| 9  | 🕵️ Sniffing & Spoofing | wireshark, tcpdump, bettercap, ettercap, responder, macchanger |
| 10 | 🚪 Post Exploitation | meterpreter, veil, powersploit, empire, mimikatz |
| 11 | 🔎 Forensics | autopsy, volatility, binwalk, foremost, guymager |
| 12 | 📊 Reporting | dradis, faraday, pipal, magictree, metagoofil |
| 13 | 🎭 Social Engineering | set, gophish, evilginx, king-phisher |
| 14 | 🏢 Active Directory | bloodhound, impacket, crackmapexec, rubeus, certipy, kerbrute |
| 15 | ☁️ Cloud Security | cloud_enum, scoutsuite, pacu, trufflehog, awscli |
| 16 | 📱 Mobile | apktool, jadx, frida, mobsf, objection, drozer |
| 17 | 🌍 OSINT | sherlock, maigret, theHarvester, ghunt, holehe, spiderfoot |
| 18 | 🎯 Fuzzing | afl++, boofuzz, honggfuzz, radamsa, peach, spike |

## 🚀 Contoh Dialog dengan Hermes Agent

**User:** scan wifi sekitar, cari IP, lalu saya mau sniffing/spoofing

**Hermes (via workflow wifi-attack):**

```
[1/4] Mengaktifkan monitor mode...
      airmon-ng start wlan0 ✓  → wlan0mon

[2/4] Scanning dengan airodump-ng (15 detik)...

BSSID              ESSID         CH  ENC   PWR  CLIENTS
AA:BB:CC:DD:EE:FF  MyHomeWiFi    6   WPA2  -45  3
11:22:33:44:55:66  OfficeNet     11  WPA2  -61  0
99:88:77:66:55:44  FreeWiFi      1   OPEN  -70  5

[3/4] Target mana yang dipilih?  → 1
      Host scan 192.168.1.0/24:
      192.168.1.1   (router)
      192.168.1.10  (laptop)
      192.168.1.15  (phone)

[4/4] Pilih aksi (bisa banyak, pisah koma):
  [1] Capture handshake   [13] Sniff traffic
  [4] Deauth attack       [14] ARP spoof
  [9] Evil Twin           [15] DNS spoof
  [20] Crack handshake    [18] Credential harvest
  ... (30+ opsi lain)

→ User: 13,14,18
   [13] tcpdump -i wlan0mon -w traffic.pcap          ✓ running
   [14] bettercap arp.spoof on 192.168.1.0/24        ✓ active
   [18] responder -I wlan0mon -wrf                   ✓ capturing NTLM
```

## 📝 Cara Install ke Hermes Agent

```bash
# 1. Clone/copy folder ke direktori skills hermes
cp -r hermes-plugin-blackarch ~/.hermes/plugins/

# 2. Register plugin
hermes plugin install ~/.hermes/plugins/hermes-plugin-blackarch

# 3. Verifikasi
hermes plugin list | grep blackarch
# → blackarch-pentest-toolkit  v1.0.0  [18 skills, 3 workflows] ✓

# 4. Test workflow
hermes run workflow wifi-attack
```

## ⚠️ Catatan Etika

Plugin ini **hanya** untuk:

- ✅ Penetration testing pada sistem milik sendiri / berizin tertulis
- ✅ CTF, lab, dan pelatihan (HTB, THM, VulnHub)
- ✅ Bug bounty program yang resmi

Jangan digunakan untuk menyerang jaringan tanpa izin — melanggar **UU ITE (Indonesia)**
& hukum siber internasional.
