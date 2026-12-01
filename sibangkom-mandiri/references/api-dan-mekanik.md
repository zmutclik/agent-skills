# SIBangkom — endpoint & mekanik (hasil observasi 2026-12)

SPA Nuxt di `https://sibangkom.lan.go.id`, API di `https://sibangkom-mandiri.lan.go.id`.
Semua request API pakai header:

```
Authorization: Bearer <localStorage.tokenBelajarWajib>
ngrok-skip-browser-warning: true
```

`tokenBelajarWajib` juga punya pasangan `refreshTokenBelajarWajib`; app otomatis refresh
saat 401 "Token is expired".

## Endpoint yang relevan
| Method | Path | Keterangan |
|---|---|---|
| GET | `/learning/api/belajar-mandiri/courses/detail/<slug>` | `progress`, `guid` (courseGuid), `uuidEnrollment`, `modules[].guid`, `modules[].lessons[].guid/type/isDone` — **dipakai untuk verifikasi** |
| GET | `/learning/api/belajar-mandiri/courses/<slug>` | struktur konten kelas |
| GET | `/learning/api/belajar-mandiri/files/view?fileName=...` | file PDF (202 + blob) |
| PUT | `/trans/api/progress/finished` | tandai lesson selesai. Body: `{lessonGuid, moduleGuid, courseGuid}` |
| POST | `/learning/api/belajar-mandiri/quiz/check-answer?enrollmentGuid=<uuid>&lastQuiz=<bool>` | submit kuis. Body: `[{quizGuid, selectedAnswer, progressGuid}]` (`progressGuid` = guid lesson kuis). UI memanggilnya **dua kali** per klik (yang pertama tanpa `enrollmentGuid`, sering 500) — yang menentukan adalah yang `lastQuiz=<bool>` + `enrollmentGuid` |
| POST | `/trans/api/comment/submit` | ulasan. Body: `{uuidEnrollment, rating, commentText}` — **tanya user dulu** |
| POST | `/trans/api/enroll/<uuidEnrollment>/generate-certificate-number` | generate sertifikat — **tanya user dulu** |

Catatan: `PUT /trans/api/progress/finished` di UI dipanggil untuk **setiap** lesson
(PDF/VIDEO/TEXT/SCORM maupun QUIZ) saat klik "Materi Selanjutnya"/"Selesai".

## Logika yang menentukan tombol next (dari bundle Nuxt)
```js
isNextBtnDisabled =
     (type === 'VIDEO' && !isDone && !isVideoFinished && !isGoogleDriveUrl)
  || (type === 'PDF'   && !isDone && !isPdfScrolledToEnd)
  || (type === 'QUIZ'  && (jumlahSoal === 0 || terjawab < jumlahSoal));
```
- PDF: `scrolledToEnd = scrollTop + clientHeight >= scrollHeight - 2` (event `scroll` pada
  `.pdf-scroll-container`, juga dipanggil sekali setelah render).
- VIDEO: YouTube `onStateChange` → `data === 0` ⇒ emit `video-finished`; Google Drive
  memakai `postMessage` (`event === 'ended'` / `currentTime >= duration - 1`).
- `nextBtn()` → `submitProgress()` lalu `getCourseDetailV2()`; error submit **ditelan**
  (hanya snackbar), jadi UI bisa pindah lesson padahal progres gagal tersimpan.

## Snipet `browser_evaluate`

### Baca status kelas (read-only)
```js
async () => {
  const token = localStorage.getItem('tokenBelajarWajib');
  const r = await fetch('https://sibangkom-mandiri.lan.go.id/learning/api/belajar-mandiri/courses/detail/<slug>', {
    headers: { Authorization: 'Bearer ' + token, 'ngrok-skip-browser-warning': 'true' }
  });
  const j = await r.json(); const d = j.data || j;
  return { status: r.status, progress: d.progress,
    modules: (d.modules || []).map(m => ({ guid: m.guid,
      lessons: (m.lessons || []).map(l => ({ guid: l.guid, type: l.type, isDone: l.isDone })) })) };
}
```

### PDF: picu "sudah dibaca sampai akhir"
```js
() => { const c = document.querySelector('.pdf-scroll-container');
  c.scrollTop = c.scrollHeight; c.dispatchEvent(new Event('scroll'));
  window.scrollTo(0, document.body.scrollHeight);
  return { st: c.scrollTop, sh: c.scrollHeight, ch: c.clientHeight }; }
```

### VIDEO: mainkan lalu biarkan sampai habis (paling andal)
1) klik tombol play di dalam iframe (snapshot menembus iframe: ref `button "Play video"`),
2) poll sampai tombol next aktif:
```js
() => { const b = [...document.querySelectorAll('button')].find(x => x.textContent.includes('Materi Selanjutnya'));
  return { btnDisabled: b ? b.disabled : 'none' }; }
```

Alternatif cepat (berisiko — lihat catatan di bawah):
```js
() => { const f = document.querySelector('iframe[title]');
  f.contentWindow.postMessage(JSON.stringify({ event: 'command', func: 'seekTo', args: [199, true] }), '*');
  f.contentWindow.postMessage(JSON.stringify({ event: 'command', func: 'playVideo', args: '' }), '*');
  return 'sent'; }
```
**Catatan penting (terbukti 2026-12):** `postMessage` `mute`/`seekTo` sering **mematikan**
player YouTube di embed ini — iframe jadi kosong/hitam, snapshot iframe hanya menyisakan
`generic "YouTube Video Player"`, dan event `ended` tidak pernah datang sehingga tombol
next tetap `disabled`. Kalau itu terjadi: reload halaman lesson, masuk lagi ke video, dan
putar penuh tanpa postMessage. **Jangan** kirim `{"event":"listening","id":...}`: widget
memindahkan channel pesannya ke id itu, komponen `YT.Player` berhenti menerima `onStateChange`.

### Cek durasi video YouTube dari shell
```bash
curl -s -A "Mozilla/5.0" "https://www.youtube.com/watch?v=<VIDEO_ID>" | grep -o '"lengthSeconds":"[0-9]*"' | head -1
```

### QUIZ: jawab semua soal sekaligus (timer 2 menit)
```js
() => {
  const answers = [ /* teks pilihan/awalan teks, urut Pertanyaan 1..N */ ];
  const groups = [...document.querySelectorAll('[role=radiogroup]')];
  const log = [];
  groups.forEach((g, i) => {
    const opts = [...g.querySelectorAll('.v-selection-control')];
    const hit = opts.find(o => (o.innerText || '').trim().startsWith(answers[i]));
    if (!hit) { log.push(i + ':MISS'); return; }
    const input = hit.querySelector('input');
    (input || hit).click();
    log.push(i + ':' + (hit.innerText || '').trim().slice(0, 28));
  });
  return { groups: groups.length, log };
}
```
Tanda semua terjawab: tombol "Selesai" tidak lagi `disabled` (penghitung "N/M soal terjawab"
muncul hanya saat masih ada yang kosong).

### Baca skor kuis dari state Pinia (setelah dialog skor lewat)
```js
() => { const app = document.querySelector('#__nuxt').__vue_app__;
  const pinia = app.config.globalProperties.$pinia;
  return pinia.state.value.belajarMandiri.resultQuiz; }
// → { score: 90, isPassed: true, correctAnswer: 9, wrongAnswer: 1, passingGrade: 70.1 }
```

### Cek status sertifikat (tanpa generate)
Field di GET detail: `hasPassedQuiz`, `certificateStatus` (mis. `PENDING`),
`hasGeneratedSertifikat`, `certificateNumber`, `comment.rating` (0 = belum diulas).

### Kirim ulang progres (kalau PUT dari UI kena 500/503)
```js
async () => {
  const token = localStorage.getItem('tokenBelajarWajib');
  const body = { lessonGuid: '<lesson>', moduleGuid: '<modul>', courseGuid: '<course>' };
  const out = [];
  for (let i = 0; i < 4; i++) {
    const r = await fetch('https://sibangkom-mandiri.lan.go.id/trans/api/progress/finished', {
      method: 'PUT',
      headers: { Authorization: 'Bearer ' + token, 'Content-Type': 'application/json',
                 'ngrok-skip-browser-warning': 'true' },
      body: JSON.stringify(body)
    });
    out.push(r.status + ':' + (await r.text()).slice(0, 120));
    if (r.ok) break;
    await new Promise(s => setTimeout(s, 3000));
  }
  return out;
}
```
Sukses = `200 {"message":"Progress pembelajaran berhasil diperbarui"}` dan GET detail
menunjukkan `progress` naik / `isDone: true`.

## Reminder parameter tool MCP neko-browser
- `browser_click` / `browser_snapshot` / `browser_take_screenshot` memakai **`target`**
  (bukan `ref`), dan `browser_take_screenshot` wajib `scale: "css"|"device"`.
- `browser_network_requests` wajib `static: true|false`; pakai `filter` regexp + `all: true`
  untuk melihat semua request sejak awal sesi.
- `browser_console_messages` wajib `level`. Error `ERR_BLOCKED_BY_CLIENT` untuk
  `youtube.com/log_event` itu adblock di profil neko — normal, bukan masalah.

## Tanda-tanda UI yang perlu dikenal
- `alert "Loading..."` berulang = masih fetch detail (bisa 10–60 detik).
- `Terjadi Kesalahan / Mungkin ada masalah dengan koneksi Anda… + tombol "Muat Ulang"` =
  detail endpoint 500 → klik Muat Ulang, ulangi.
- Setelah kuis: dialog "Selamat, Evaluasi Pembelajaran Anda Sudah Selesai!" berisi skor,
  Benar/Salah, lalu tombol "Lanjut".
- `progress < 100` di halaman review: "Progress pembelajaran Anda belum selesai."
  `progress 100`: "Selamat, Anda telah menyelesaikan pembelajaran ini!" + tombol "Beri Ulasan".
