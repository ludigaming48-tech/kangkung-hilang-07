# 07_kangkung_hilang — "Satu ikat kangkung yang hilang setiap pagi"

Animated short (YouTube Shorts / TikTok / Reels), 9:16, 1080×1920 @30 fps, bahasa Indonesia.
Dibangun dengan `animated-shorts-kit` v2.3 (Remotion + Three.js, factory spec).

## Cerita (fiksi)

Setiap pagi, satu ikat kangkung di lapak Sari hilang tanpa bekas. Sari menghitung:
dua belas ikat semalam, paginya tinggal sebelas. Uang utuh, lapak rapi. Yuni, penjual
tempe di sebelah, melihat bayangan kecil berlari pagi-pagi. Sari memasang jebakan —
satu ikat ditandai pita kuning. Paginya pita itu hilang, daun kangkung bercecer ke
arah gang, dan di bawah tikar lapak ada koin lima ratus yang tertumpuk. Ternyata
Dita, anak tetangga, mengambilnya untuk ibu yang sakit — dan menitipkan koin lima
ratus. Besoknya Sari menyiapkan satu ikat kangkung gratis untuk Dita dan ibunya.

- Episode: `07_kangkung_hilang` · tema: pasar · gaya: misteri · look: `mixed`
- Durasi: 55,0 dtk · 112 kata · 2,04 kata/dtk · 10 shot
- Tokoh baru: Sari (penjual kangkung), Yuni (penjual tempe, saksi), Dita (anak tetangga)
- Palet: hijau kangkung segar + pagi biru muda, aksen kuning pita

## Status

- `factory.py lint` — **OK, 0 FAIL, 0 warning**
- `factory.py build` — **OK**
- `factory.py check` (gates logika + framing) — **PASS, hard=0, waived=0, warnings=0**
- Stills DRAFT 540p ditinjau lokal (lihat `code/out/` — tidak ikut di-push)
- **Voice: ADA (v11).** Varian D — perempuan hangat, `avocado_v2:qvd_04170`, speed 101,
  55,50 dtk, −14,01 LUFS / TP −1,50 / LRA 1,70. Timeline nyata dari Whisper small
  (112 kata, `words.json` disejajarkan ke naskah). `factory/episodes/07_kangkung_hilang/voice.wav`
  + `words.json` sudah di repo; render GH kini dengan narasi.

## Render di GitHub Actions (satu-satunya jalur render)

1. Buka tab **Actions** → workflow **"Render 07_kangkung_hilang"** → **Run workflow**.
2. Pilih `look`: `lite` (default), `full`, atau `both`.
3. MP4 1080×1920 (CRF 16, yuv420p) + contact sheet diunduh dari **Artifacts**.

JANGAN trigger render sebelum kata "gas" dari L. Workflow hanya jalan via
`workflow_dispatch` — tidak ada trigger otomatis dari push.

## Lokal (opsional, untuk cek saja)

```bash
npm install
python3 factory/factory.py lint 07_kangkung_hilang
python3 factory/factory.py build 07_kangkung_hilang
python3 factory/factory.py check 07_kangkung_hilang   # harus PASS sebelum render
```

Satu spec JSON adalah satu-satunya yang diedit: `factory/episodes/07_kangkung_hilang.json`.
Folder `src/videos/07_kangkung_hilang/` adalah hasil kompilasi — jangan edit langsung.
Detail audit 19 dimensi + poin tambahan 20–25: `src/videos/07_kangkung_hilang/BRIEF.md`.
Lembar shot per gambar: `src/videos/07_kangkung_hilang/VISUALISASI.md`.
