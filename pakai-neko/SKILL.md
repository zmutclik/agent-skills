---
name: pakai-neko
description: Mengendalikan browser Brave di VM neko (192.168.100.101) dari VM ini lewat MCP "neko-browser" (Playwright via tunnel SSH ke CDP localhost:9222). Gunakan saat user minta membuka situs, mengisi form, mengambil data dari web, atau mengerjakan sesuatu "lewat browser/neko".
---

# Pakai browser neko

Browser yang dikendalikan ada di VM neko, bukan di VM ini. Profilnya tersimpan, jadi
situs yang pernah di-login user biasanya masih login. User bisa melihat setiap gerakanmu
di layar neko (<http://192.168.100.101:8080>).

## Sebelum mulai
1. Cek CDP lewat tunnel: `curl -sf http://localhost:9222/json/version` (harus keluar JSON versi Chrome).
   - Gagal → `systemctl --user restart neko-tunnel` (export `XDG_RUNTIME_DIR=/run/user/$(id -u)`
     dulu kalau dipanggil dari shell non-login), tunggu 5 detik, cek lagi.
   - Masih gagal → laporkan ke user (VM neko mati atau jaringan ke 192.168.100.101 putus). Jangan lanjut.
2. Buka tab sendiri dulu: `browser_tabs` dengan `action: "new"`.
   Playwright MCP defaultnya memakai tab yang sedang aktif — tanpa ini kamu akan menimpa
   tab milik user. Tutup hanya tab yang kamu buat sendiri, itu pun kalau sudah selesai.
3. Panggil tool MCP `neko-browser` (browser_navigate, browser_snapshot, browser_click, dst),
   mis. `mcp({ server: "neko-browser", tool: "browser_navigate", args: { url: "..." } })`
   atau namespace `mcp__neko_browser`.

## Aturan
- Ketemu login, OTP, captcha, atau pembayaran: BERHENTI. Minta user mengerjakannya sendiri
  di layar neko (<http://192.168.100.101:8080>), lalu tunggu user bilang "lanjut".
- Jangan pernah membaca, menyalin, atau mengisi field password.
- Ekstensi password manager (Bitwarden) aktif di profil itu. Jangan klik/isi apa pun yang
  memicu autofill password.
- Browser itu juga dipakai agen di VM neko dan user lewat layar neko. Kalau halaman berubah
  sendiri, berhenti dan tanya user.
- Jangan me-restart container `neko` atau mengubah `docker-compose.yml` di VM neko untuk
  "memperbaiki" browser: profil login ada di volume itu.
- Selesai: laporkan hasilnya, biarkan tab tetap terbuka kecuali user minta ditutup.
