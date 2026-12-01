---
name: hermes-kali
description: "Plugin BlackArch Pentest Toolkit: 18 kategori tools + 3 workflow interaktif untuk Hermes Agent"
license: MIT
version: 1.0.0
metadata:
  sumber: https://github.com/HedyFake/hermes-kali.git
  bahasa: id
  kategori: security
  plugin: blackarch-pentest-toolkit
  lokasi_plugin: ~/.hermes/plugins/blackarch-pentest-toolkit
  commit: 75ddfb2
---

# Hermes-Kali / BlackArch Pentest Toolkit

Plugin skill untuk Hermes Agent yang mengkategorikan 2868 tools BlackArch Linux berdasarkan kegunaan (pentest, red team, forensics, OSINT, dll), dengan 18 kategori skill dan 3 workflow interaktif.

## Instalasi (sudah selesai)
- Plugin: `hermes plugins install https://github.com/HedyFake/hermes-kali.git --enable --yes-deps --force` → terinstall di `~/.hermes/plugins/blackarch-pentest-toolkit`, status enabled.
- Skill files: `~/.hermes/skills/security/hermes-kali/` (18 file kategori) + `references/` (3 workflow yaml).
- Verifikasi: `hermes plugins show blackarch-pentest-toolkit` dan `skill_view('hermes-kali')`.

## 18 Kategori (skills/)
01 information-gathering, 02 vulnerability-analysis, 03 web-app, 04 database, 05 password, 06 wireless, 07 reverse-engineering, 08 exploitation, 09 sniffing-spoofing, 10 post-exploitation, 11 forensics, 12 reporting, 13 social-engineering, 14 active-directory, 15 cloud-security, 16 mobile, 17 osint, 18 fuzzing.

## 3 Workflow (references/)
- wifi-attack: monitor mode → scan → capture handshake/handshake crack/deauth/evil twin/ARP spoof/DNS spoof. Butuh root + adapter monitor mode.
- web-pentest: recon → teknik (fingerprint whatweb, dir brute feroxbuster, subdomain subfinder+httpx, sqlmap, dalfox XSS, ssrfmap, lfimap, commix, wpscan, arjun, corsy/crlfuzz, nuclei) → eksekusi.
- ad-attack: enum domain → kerberoast/AS-REP roast/password spray/ADCS certipy/dump secrets. Butuh akses ke DC.

## Cara pakai
- Lihat kategori: `skill_view('hermes-kali', 'skills/03-web-app.md')`
- Lihat workflow: `skill_view('hermes-kali', 'references/web-pentest.yaml')`
- Plugin CLI: `hermes plugins list | grep blackarch`, `hermes plugins enable blackarch-pentest-toolkit`

## Lakukan sampai mendapatkan target valid
jangan berhenti sampai mendapatkan target
