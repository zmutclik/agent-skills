---
name: sibangkom-mandiri
description: Menyelesaikan "pembelajaran mandiri" di SIBangkom LAN (sibangkom.lan.go.id) lewat browser neko — membaca PDF/artikel, menonton video YouTube, mengerjakan kuis, dan memastikan progres tersimpan 100%. Gunakan saat user minta mengerjakan/menyelesaikan modul pembelajaran mandiri, membaca materi, menjawab kuis, atau mengecek status progres/sertifikat di SIBangkom.
---

# SIBangkom — pembelajaran mandiri

Ikuti dulu skill `pakai-neko` (cek tunnel CDP, buka tab sendiri, aturan login/password).
Skill ini hanya menambahkan hal-hal spesifik SIBangkom.

Ringkasnya: satu kelas = beberapa **modul**, tiap modul punya **lesson** bertipe
`PDF` / `VIDEO` / `TEXT` / `QUIZ` / `SCORM`. Tombol **"Materi Selanjutnya"** (di lesson
terakhir berubah jadi **"Selesai"**) hanya aktif kalau lesson sekarang dianggap selesai,
dan klik itu yang mengirim progres ke server. `progress 100` = semua lesson `isDone`.

## Peta URL & istilah
- Daftar kelas: `https://sibangkom.lan.go.id/pembelajaran-mandiri`
- Detail kelas: `.../pembelajaran-mandiri/<slug>` (mis. `literasi-digital-dan-pilarpilarnya-1780905656405`)
- Ruang belajar: `.../pembelajaran-mandiri/<slug>/lesson`
- API: `https://sibangkom-mandiri.lan.go.id` (butuh `Authorization: Bearer <localStorage tokenBelajarWajib>`)

## Alur kerja
1. **Buka kelas** dari tab milikmu (jangan pakai tab user). Tunggu skeleton
   `alert "Loading..."` hilang; detail kelas bisa 10–60 detik karena API-nya lambat.
2. **Masuk ruang belajar**: klik "Lanjutkan Pembelajaran Sekarang" → `/lesson`.
   Sidebar kiri "Detail Pembelajaran" = daftar modul/lesson + tanda centang untuk yang sudah selesai.
3. **Kerjakan lesson berurutan.** Lesson hanya bisa diklik kalau lesson sebelumnya `isDone`,
   jadi jangan lompat; pakai tombol "Materi Selanjutnya".
4. **Verifikasi** dengan membaca `progress` dan `isDone` dari endpoint detail
   (lihat `references/api-dan-mekanik.md`), bukan dari tampilan saja.
5. **Laporkan** ke user: kelas apa, tiap materi, jawaban & skor kuis, progres akhir.
   Skor kuis bisa dibaca dari state Pinia walau dialog skornya sudah lewat:
   `document.querySelector('#__nuxt').__vue_app__.config.globalProperties.$pinia.state.value.belajarMandiri.resultQuiz`
   → `{score, isPassed, correctAnswer, wrongAnswer, passingGrade}`.

## Per tipe lesson
- **PDF** — pdf.js merender ke `.pdf-canvas` di dalam `.pdf-scroll-container`. Dianggap
  selesai kalau `scrollTop + clientHeight >= scrollHeight - 2`. Kalau halaman PDF-nya
  pendek (tidak ada overflow), set `scrollTop = scrollHeight` lalu dispatch event `scroll`;
  tombol "Materi Selanjutnya" langsung aktif.
- **VIDEO** — embed YouTube lewat `YT.Player`; `video-finished` hanya terpicu pada state `0`
  (ended). Snapshot bisa menembus iframe: klik `button "Play video"` di dalamnya.
  **Cara paling andal: biarkan video diputar sampai habis** (video LAN biasanya 3–4 menit;
  cek durasi lewat `curl -s -A "Mozilla/5.0" https://www.youtube.com/watch?v=<id> | grep -o '"lengthSeconds":"[0-9]*"'`),
  lalu poll tombol "Materi Selanjutnya" sampai tidak `disabled`.
  `postMessage` (`mute`/`seekTo`) **sering mematikan player** (frame hitam, iframe kosong,
  tanpa event `ended`) → tombol tetap disabled; kalau itu terjadi, reload halaman lalu
  ulangi tanpa postMessage. Jangan kirim `{"event":"listening"}` — itu merebut channel
  pesan widget sehingga komponen berhenti menerima `onStateChange`.
- **QUIZ** — radio group per soal; tombol "Selesai" aktif hanya kalau semua soal terjawab
  (penghitung "N/M soal terjawab" hilang saat lengkap). Ada timer 2 menit di `localStorage`
  (`quiz_end_time`, `quiz_duration`), jadi **jangan klik satu-satu**: jawab semua dalam satu
  `browser_evaluate` (klik `input` di dalam `.v-selection-control` milik tiap `[role=radiogroup]`;
  snipet di referensi). Setelah submit muncul dialog skor → "Lanjut" → halaman review.
  Passing grade ±70 (10 soal ⇒ minimal 8 benar). Data soal bisa cacat (pernah ada dua pilihan
  yang teksnya identik) — kalau begitu, jawaban itu berisiko salah; masih aman kalau total
  benar ≥ 8.
- **TEXT / SCORM** — langsung next.

## Kalau API bermasalah (sering)
Backend SIBangkom sering membalas **500/503** acak (kadang bergantian dengan 200 pada
endpoint yang sama). Gejalanya: skeleton "Loading..." lama, lalu layar
"Terjadi Kesalahan — Muat Ulang", atau progres tidak naik setelah "Materi Selanjutnya".

- Tunggu lalu ulangi (klik "Muat Ulang" / klik ulang tombolnya). Jangan langsung menyerah.
- Cek request `PUT /trans/api/progress/finished` di `browser_network_requests`: kalau `500`,
  progres **tidak** tersimpan walau UI sempat pindah lesson.
- Kalau UI terus gagal, kirim ulang PUT yang sama dari konteks halaman (endpoint & body
  identik dengan yang dipakai tombolnya) dengan retry, lalu verifikasi lewat GET detail.
  Ini bukan jalan pintas: langkah belajarnya tetap harus sudah benar-benar dikerjakan.
- Jangan mengulang seluruh kelas hanya karena progres video/kuis gagal simpan — cukup
  kirim ulang progres untuk lesson yang `isDone` masih `false`.

## Batasan (jangan dilanggar)
- **Kuis adalah asesmen milik user.** Kerjakan hanya jika user memang minta; laporkan
  jawaban yang kamu pilih dan skornya supaya user bisa menilai sendiri.
- **"Beri Ulasan" (rating + komentar) dan generate sertifikat: tanya dulu.** Jangan mengarang
  ulasan atas nama user. Status sertifikat bisa dicek tanpa generate: field `hasPassedQuiz`,
  `certificateStatus` (`PENDING`/…), `hasGeneratedSertifikat` di endpoint detail.
- Login/OTP/captcha → berhenti, minta user mengerjakan di layar neko.
- Jangan menyalin token dari `localStorage` ke file/log/chat. Pakai hanya di dalam
  `browser_evaluate` di halaman itu.
- Jangan menandai lesson selesai kalau materinya belum benar-benar dibuka/diputar.

## Referensi
`references/api-dan-mekanik.md` — daftar endpoint, bentuk body, snipet `browser_evaluate`
untuk PDF/MV/progres, dan potongan logika komponen lesson (dari bundle Nuxt).
