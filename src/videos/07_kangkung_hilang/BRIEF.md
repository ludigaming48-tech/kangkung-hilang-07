# BRIEF — 07_kangkung_hilang: "Satu ikat kangkung yang hilang setiap pagi"

- Episode: `07_kangkung_hilang` · tema dunia: pasar · gaya: misteri · bahasa: Indonesia
- Look: `mixed` · durasi perkiraan: **55,0 dtk** · **112 kata, 2,04 kata/dtk** · 10 shot, 18 setup kamera
- Judul: "Satu ikat kangkung yang hilang setiap pagi"
- Fiksi: YA — cerita rekaan, ditandai fiksi. Tidak ada klaim fakta nyata.
- Render: **GitHub public saja** (perintah L 10 Des 08:03 WIB). Jalur render komputer/Colab dibatalkan.
  Repo disiapkan terpisah; render GH TIDAK di-trigger sebelum kata "gas" L.
- Status suara: BELUM ada voice asli. Timeline memakai perkiraan tempo profil (2,4 kata/dtk).
  Full render R5/audio akan fail sampai L kirim `voice.wav` + `words.json`.

## Naskah final (112 kata)

1. [hook] "Setiap pagi, satu ikat kangkung di lapak ini hilang tanpa *bekas*."
2. [keanehan] "Sari menghitung *dua belas ikat* semalam, paginya tinggal *sebelas*."
3. [keanehan] "Uangnya utuh, lapaknya rapi, tidak ada yang rusak atau *berantakan*."
4. [saksi] "Yuni, penjual tempe di sebelah, melihat bayangan kecil berlari *pagi-pagi*."
5. [penyelidikan] "Sari memasang jebakan: ia menandai satu ikat dengan pita kuning, lalu pulang pura-pura tidak *peduli*."
6. [petunjuk] "Paginya, pita kuning itu hilang, dan daun kangkung bercecer ke arah *gang*."
7. [petunjuk] "Di bawah tikar lapak, Sari menemukan koin *lima ratus* yang tertumpuk."
8. [jawaban] "Ternyata Dita, anak tetangga, mengambilnya untuk ibu yang sakit, dan menitipkan koin *lima ratus*."
9. [penutup] "Besoknya, Sari menyiapkan satu ikat kangkung gratis untuk Dita dan *ibunya*."
10. [penutup] "Sejak itu, lapak Sari tidak pernah kehilangan kangkung *lagi*."

Beat misteri berurutan (wajib gaya `misteri`): hook → keanehan → saksi → penyelidikan → petunjuk → jawaban → penutup. ✔
Hitungan konsisten: 12 ikat semalam → 11 pagi (narasi + overlay counter "12 IKAT" → "11 IKAT"); koin Rp500 disebut 2× dengan angka sama (shot 7 + shot 8, overlay "Rp500").

## Cek fakta / orisinalitas (dicari di web, 10 Des 2026)

- Benih hook dari `ideas.json` ("Setiap pagi, satu ikat kangkung di lapak ini hilang tanpa bekas.") — belum dipakai episode lain.
- Hasil pencarian jujur:
  - YouTube Short "Kenapa Sayur Sisa di Pasar Ini Tidak Pernah Boleh Dibeli?" (https://www.youtube.com/shorts/OqM38YFx7U8) — PALING MIRIP di permukaan: satu ikat kangkung di ujung lapak pasar + misteri + tokoh Mang Usut. BEDANYA: di video itu penjual (Bi Enok) SENGAJA menyisakan satu ikat dan menolak menjualnya; tidak ada yang hilang, tidak ada penyelidikan, tidak ada anak tetangga/koin/ibu sakit. Premis, beat, dan jawaban 07 berbeda.
  - Facebook "MISTERI KANGKUNG YANG HILANG" (live-action, dapur rumah, kangkung terselip di bawah piring) — beda medium, beda cerita (kangkung salah letak, bukan diambil orang).
  - Short kangkung lain yang ditemukan: tawar-menawar harga kangkung, sayur bicara, kakek penjual kangkung — tidak ada yang memakai alur "hilang tiap pagi → pita kuning → koin Rp500 → anak tetangga untuk ibu sakit".
- Keputusan: LANJUT dengan catatan — judul/narasi tidak meniru kalimat video mana pun; twist (pelaku membayar diam-diam) adalah pembeda utama. Bila L menilai kemiripan permukaan dengan short Bi Enok/Mang Usut terlalu dekat, opsi ganti: ganti sayur (mis. bayam) atau ganti pelaku (tetap anak, tapi untuk neneknya).
- Frasa blocklist: tidak ada yang dipakai. Kostum blocklist: dicek mesin (lint) — 0 warning setelah perbaikan Yuni (lihat bawah).

## Audit 19 dimensi (dari `factory.py brief`, 10 Des 2026 — sesudah perbaikan)

| # | Dimensi | Nilai terukur | Status | Keputusan / alasan bila menyimpang |
|---|---|---|---|---|
| 1 | Resolusi 1080p 9:16 | output 1080×1920 @30, komposisi Video | LOLOS | — |
| 2 | Gerak kamera | push-in 29%, kamera bergerak 81% (target mixed 15–50% / 40–85%) | LOLOS | — |
| 3 | Pola kamera | 18 setup (FS 3, CU 4, MCU 3, ECU 4, MS 4), run identik maks 1 | LOLOS | Pola hook FS→CU, establishing FS, insert ECU benda di tiap petunjuk, pengungkapan pull-out (push 0,93–0,94) |
| 4 | Suara | 22 sfx (24/menit, target ≥8/menit); voice BELUM ada | LOLOS* | *SFX lolos; voice + words.json masih 0 — dicatat sebagai blocker render penuh, bukan kegagalan naskah. Bed musik -14 LUFS menunggu voice. |
| 5 | Caption/teks | 1–3 kata/tampilan, y 70%, 15 kata kuning, 2,04 kata/dtk | LOLOS | Kata kuning: bekas, dua belas ikat, sebelas, berantakan, pagi-pagi, peduli, gang, lima ratus, ibunya, lagi |
| 6 | Warna | palet hijau kangkung segar (#2f7a3a) + pagi biru muda (#bfe3f5 / langit day) + aksen kuning pita (#ffd83a); tod day → golden di penutup | LOLOS | Beda dari 04 (merah semangka), 05 (SPBU), 06 (kampung siang) |
| 7 | Karakter | cast 5: sari, yuni, dita (BARU) + pelanggan, rudi (figuran) | LOLOS | Tokoh utama BARU, id valid di kedua tier Lite+Full |
| 8 | Kostum karakter | dicek vs blocklist.json | LOLOS | Perbaikan: Yuni main #c98a2e → #7a5a9e (ungu lembayung) karena lint warning "mirip pengawas (ref) #e0a62a" (jarak 33 < 40). Sesudah perbaikan: 0 warning. Sari: cloche biru pagi #1f6f8b (bukan hijau ojol — jarak topi ke #2e8b57 > 40, jadi tidak warn). |
| 9 | Aksi karakter | 10 jenis: idle 7, point 4, think 3, present 3, cheer 3, talk 2, + slump/eureka/wink/wave | LOLOS | idle 7/~25 ≈ 28% (< 50%) |
| 10 | Latar tempat | pasar, lapak 2 "SAYUR SEGAR SARI" + lapak 1 "TEMPE BU YUNI" (baru, bukan lapak buah 04) | LOLOS | — |
| 11 | Efek | fx kick 1 (di "Ternyata"), transisi cut 7 / whip 1 / flash 1, overlay 3 | LOLOS | Kick + flash hanya di jawaban |
| 12 | Ekspresi wajah | 7 ekspresi: happy 9, worried 7, surprised 4, neutral 2, smirk 2, tired 1, sad 1 | LOLOS | Kontras per beat: worried → smirk (jebakan) → surprised/eureka (koin) → sad→happy (Dita) |
| 13 | Penambahan karakter | 3 id baru (sari, yuni, dita) di charparts.ts Lite+Full + library/characters | LOLOS | — |
| 14 | Adegan per shot | 10 shot, rata-rata 5,5 dtk/shot, 1 gagasan/shot | LOLOS | Kalimat 2 kejadian dipecah (hitung vs rapi; pita vs koin) |
| 15 | Property | 4 insert makro (prop: kangkung ×2, pita, koin), 3 overlay | LOLOS | Benda yang disebut narasi tampil saat kata diucapkan (ECU di kata kunci) |
| 16 | Komposisi | CU/ECU 44% (min 15%), FS/WS 17% (min 8%) | LOLOS | — |
| 17 | Visual HD tanpa blur | HD_STRICT true | LOLOS | Catatan: `look.ts` LOOK_DOF masih 0,47 di kode engine, TAPI `Video.tsx` memaksa `cInf = 0` bila HD_STRICT (baris ~140) + tanpa grain/whip-blur. Jadi HD_STRICT di look.ts episode sudah cukup; tidak perlu ubah LOOK_DOF global. |
| 18 | Ritme cut | hard cut 1,3/10 dtk (target 0,8–3,0), transisi halus 1,8/10 dtk (target 0,8–8) | LOLOS | look mixed |
| 19 | Grafik HD tanpa blur | 3 overlay vektor (12 IKAT, 11 IKAT, Rp500) + caption vektor | LOLOS | — |

Hasil mesin: `factory.py lint 07_kangkung_hilang` → **LINT OK (55,0 dtk, 112 kata, 2,04 kata/dtk, 10 shot), 0 FAIL, 0 warning**.
`factory.py build` → **build OK** → `src/videos/07_kangkung_hilang/`.

## Identitas visual — 8 sumbu vs 3 episode terakhir (syarat ≥5/8 beda)

| Sumbu | 04_tawar_semangka (pasar/komedi/hardcut) | 05_nama_pelanggan (spbu/hangat/hardcut) | 06_ojek_telepon (kampung/sejarah/continuous) | 07_kangkung_hilang | Beda? |
|---|---|---|---|---|---|
| 1. Siluet kepala & badan | penjual: bola kokoh rahang tegas, rompi kuning | operator: bola ramah, rompi putih | koordinator/rudi: bola dumpling/lelah | sari: bola bulat telur, dress; dita: kepala besar badan kecil (kid, scale 0,64) | YA |
| 2. Rambut & topi | penjual topi hijau; pelanggan wave | operator topi merah; kakek peci | rudi topi kuning; montir topi oranye | sari cloche biru pagi + bob; yuni sanggul (tanpa topi); dita topi pink | YA |
| 3. Pola baju | rompi kuning polos; dress biru pelanggan | rompi putih garis biru | jas biru koordinator | dress hijau kangkung + dots #cfe8c0; dress ungu yuni + dots; baju kid hijau muda | YA |
| 4. Gaya set | lapak buah 04 (stall 1, BUAH PAK JONO) | SPBU, pompa | warung/bengkel/jalan kampung | lapak sayur stall 2 + lapak tempe stall 1, pasar pagi | YA |
| 5. Palet & waktu | merah semangka, siang | SPBU siang | kampung siang → golden | hijau kangkung + biru muda pagi → golden penutup | YA |
| 6. Tanda tangan kamera | hardcut, CU menangis | hardcut, CU tebak nama | continuous, whip/dolly | mixed, ECU petunjuk/jejak + push pelan ke tempat kosong (push 0,93–0,94 pull-out pengungkapan) | YA |
| 7. Motif sisipan grafis | counter Rp (20rb→10rb→5rb), callout 12 BUAH | counter nama/tebakan | counter 20 pengemudi / 15 menit / 2 juta | counter hitung kangkung 12→11 IKAT + Rp500 (angka konsisten narasi) | YA (motif hitung, bukan harga tawar) |
| 8. Suara | tick/pop per tawar | tick/pop tebak | whoosh/whip telepon | tick + whoosh/jejak + ding koin (pola sfx misteri) | SEBAGIAN (sfx mirip kit, beda penempatan; voice belum ada — sama-sama menunggu voice) |

**Beda: 7/8 penuh + 1 sebagian → LOLOS (≥5/8).** Tokoh utama baru, kostum tidak mirip blocklist, palet/set/look berbeda dari ketiganya.

## Poin tambahan tema/narasi (20–25)

| # | Poin tambahan | Cara dipenuhi | Status |
|---|---|---|---|
| 20 | Hook misteri | 1 kalimat, 11 kata, paradoks "hilang tanpa bekas" di lapak ramai; FS pasar → CU Sari khawatir di kata "hilang" | LOLOS |
| 21 | Petunjuk terlihat SEBELUM jawaban | Shot 5 pita kuning (ECU + callout "PITA KUNING") → shot 6 pita hilang + daun bercecer (ECU) → shot 7 koin Rp500 (CU eureka Sari + counter "Rp500") → baru shot 8 jawaban | LOLOS |
| 22 | Hitungan kangkung konsisten | Narasi 12→11; overlay "12 IKAT" lalu "11 IKAT"; koin Rp500 konsisten di shot 7 & 8 | LOLOS |
| 23 | Palet pagi | tod day (langit #c3d6ec) untuk shot 1–8; golden hanya penutup (shot 9–10) sebagai "pagi → hangat" | LOLOS |
| 24 | Figuran pasar hidup | pelanggan + rudi di shot 1 & 10 (pasar ramai, bukan lapak kosong); Yuni di lapak sebelah shot 4 | LOLOS |
| 25 | Penutup memantulkan hook | Hook: "satu ikat kangkung hilang"; penutup: "Sari menyiapkan satu ikat kangkung gratis" + "tidak pernah kehilangan kangkung lagi" | LOLOS |

## Perbaikan yang dilakukan selama kerja

1. Kostum Yuni: main #c98a2e → #7a5a9e (lint warning kostum mirip "pengawas (ref)"; sesudahnya 0 warning).
2. Gates (check) — riwayat perbaikan spec (semua di `factory/episodes/07_kangkung_hilang.json`, build ulang tiap putaran):
   - v1: **FAIL hard=288** (11 kelompok). Akar: pelanggan/dita berdiri segaris tepat di depan Sari dari kamera (pasar.2.C vs pasar.2.s, x sama −8) → OCCL/FGBLOCK di hook/rapi/pagi/jawab/hadiah; ECU koin/pita + FS saksi crop tepi.
   - v2: pelanggan dx +1,4 (hook/rapi/pagi/kembali), dita dx +1,4 (jawab/hadiah/kembali), rudi kembali dx −0,5, saksi FS az −20→0 fov 48 + CU az −10 + Sari dx +1,0, koin: Sari dx −1,0 + ECU el 32, prop pita → [−6,7; 1,25; 3,2], koin → [−6,6; 0,95; 4,4]. Hasil: **FAIL hard=19**, warnings 114→3.
   - v3: rudi hook pindah ke pasar.aisle.A, Yuni saksi dx +1,2 + FS fov 50 el 7, koin ECU fov 26, koin prop z → 5,0. Hasil: **FAIL hard=7**, warnings 2.
   - v4: koin key0 CU fov 38 push 1,02 el 5; saksi FS push 0,90. Hasil: **FAIL hard=5**, warnings 2.
   - v5: koin key0 CU→MS fov 42 (settle-in kamera 6% di awal take: `camera.ts` frameAt `settle [0,06; 0,45]` — key pertama tiap take mulai 6% lebih dekat selama 0,45 dtk); saksi FS push 0,85 fov 54. Hasil: **FAIL hard=1**, warnings 0.
   - v6: Yuni saksi dx 2,2, FS push 0,82 fov 56. Hasil: tetap **FAIL hard=1** (1 frame f450, pipi Yuni −1,02) → framing bukan penyebab.
   - v7: saksi transition whip→cut. Penyebab akhir: ayunan yaw whip (±0,6·u² ≈ ±15°) di frame cut melempar Yuni keluar frame kiri. Hasil: **GATES PASS hard=0, waived=0, warnings=0.**
   - v8 (perbaikan visual pasca-stills, lihat § Tinjauan stills): Sari pindah ke sisi pelanggan (pasar.2.C dx −1,4) di 9 shot close; radius anchor prop diperkecil (kangkung 0,55→0,32; pita 0,3→0,2; koin 0,25→0,18); callout "PITA KUNING" di jebakan; koin ECU→CU Sari. Hasil: **FAIL hard=10** — FGBLOCK saksi1 f578–596: Sari di depan menutupi CU Yuni.
   - v9: Sari di saksi kembali ke belakang meja (pasar.2.s dx 1,0; ia hanya pendengar di shot itu). Hasil: **GATES PASS hard=0, waived=0, warnings=0.** (v8 gagal membuktikan: posisi tokoh yang lolos di satu shot bisa memblokir shot lain — gates wajib jalan tiap putaran.)
   - v10: counter "Rp500" pos mid→low (di CU koin, chip di 24% menutupi mata Sari; di 50% chip jatuh di dada, wajah eureka utuh). Hasil: **GATES PASS hard=0, waived=0, warnings=0.** Spec final = v10.
   - Catatan kalibrasi: episode contoh 04/05/06 JUGA gagal gates saat dicek 10 Des (04 hard=397, 05 hard=103, 06 hard=14) — 07 adalah satu-satunya yang lolos 0 hard fail.
3. Lint akhir: **LINT OK (55,0 dtk, 112 kata, 2,04 kata/dtk, 10 shot), 0 FAIL, 0 warning.** Brief akhir (v10): 19/19 OK — push-in 29%, kamera bergerak 81%, 18 setup (FS 3, CU 4, MCU 3, ECU 3, MS 5), 22 sfx, 15 kata kuning, 10 jenis aksi, 7 ekspresi, 3 insert makro (prop:), 4 overlay, CU/ECU 39%, FS/WS 17%, hard cut 1,4/10 dtk, transisi halus 1,6/10 dtk (target mixed 0,8–3,0 / 0,8–8).

## Tinjauan stills (verifikasi visual firsthand, 10 Des)

Stills DRAFT 540p via `npx remotion still` (komposisi Preview), 14 frame v7 + 10 frame v9 (re-render pasca-perbaikan). File: `code/out/07_kangkung_hilang/stills/` (v7 tersimpan di `stills_v7/`). Render preview penuh 1650 frame GAGAL lokal (browser crash di frame 17, estimasi 3 jam 18 mnt — software WebGL; jalur render lokal full DIBATALKAN L, pindah ke GitHub Actions).

- **Temuan kit (faktual, dari kode + stills): `props` factory HANYA jangkar kamera (pusat + radius) — TIDAK dirender sebagai benda.** ECU pita (still 07 v7) menampilkan meja + bola dagangan saja, tanpa pita kuning; ECU koin (still 10 v7) menampilkan lantai kosong/oranye saja. Gates tidak menangkap ini (checker tidak memodelkan benda tak terlihat). Konsekuensi: pita disampaikan lewat callout overlay "PITA KUNING"; koin lewat counter "Rp500" + CU eureka Sari (v9).
- **Cacat v7 (diperbaiki di v8/v9):** bola dagangan hijau di atas meja lapak (goods `sayur`, z 3,05) berada di antara kamera dan Sari yang berdiri di belakang meja (z 2,3) → menutupi wajah Sari di CU hook (still 02: bola menutup seluruh wajah), MS rapi (04: setengah wajah), MS koin (09: hanya mata + topi terlihat), MS jawab (12: bola di pipi Sari), CU hadiah (13: bola menutup seluruh wajah). Perbaikan: Sari melangkah ke sisi pelanggan (pasar.2.C, z 4,4) di shot close — bola dagangan kini di belakangnya. Pengecualian: shot saksi (Sari tetap di belakang meja — v8 sempat memindahkannya ke depan dan memblokir CU Yuni, FGBLOCK hard=10) dan shot kembali (FS penutup — komposisi tableau dengan papan "SAYUR SEGAR SARI" utuh sudah bagus).
- **Bagus v7 (tidak diubah):** CU Yuni saksi (06: wajah besar, ekspresi terkejut, dress ungu polkadot, lengan menunjuk), MCU Dita jawab (11: topi pink, baju hijau garis, ekspresi sedih, seluruh badan terlihat bersih), FS kembali (14: tableau lengkap — rudi melambai kiri, Dita melambai tengah, Sari di balik meja, pelanggan kanan), ECU kangkung (03/08: bola hijau + overlay "11 IKAT" tajam).
- **Nit (dibiarkan):** papan "SAYUR SEGAR SARI" terpotong "S" di FS hook/saksi (kamera FS lebar); FS saksi (05) subyek kecil, setengah bawah frame lantai kosong; FS hook (01) 2/3 bawah lantai kosong. Bukan cacat gates; tidak diubah supaya tidak merusak PASS.
- **Hasil v9/v10 (10 stills re-render + 1 re-render):** SEMUA CACAT TERVERIFIKASI PERBAIKAN. CU hook (02): wajah Sari utuh, cloche + dress hijau polkadot + lengan menunjuk terlihat jelas; bola dagangan tinggal kecil di tepi kanan. MS rapi (04): Sari utuh di depan meja, pose berpikir. FS hook (01): Sari di depan lapak, papan "SAYUR SEGAR SARI" utuh. MS koin (09): Sari utuh di depan meja. CU koin v10 (10): wajah eureka utuh, chip "Rp500" di dada (bukan mata), caption "ratus" terbaca. MS jawab (12): Sari + Dita utuh berdua di depan lapak, papan utuh (subyek agak kecil — nit). CU hadiah (13): Sari tersenyum, dress hijau, lengan menyerahkan. ECU kangkung v9 (03/08): lebih rapat, counter "11 IKAT" tajam. ECU pita v9 (07): callout "PITA KUNING" besar kuning terbaca. **Kesimpulan stills: LOLOS — tidak ada lagi wajah tertutup bola dagangan atau frame kosong; 1 nit tersisa (chip "Rp500" vs caption "ratus" berdekatan di dada, masih terbaca).**
- Stills final: 14 file JPEG 540×960 di `code/out/07_kangkung_hilang/stills/` (10 v9 + 4 v7 yang tak berubah: 05 saksi FS, 06 saksi CU Yuni, 11 jawab MCU Dita, 14 kembali FS; still 10 versi v10). Total 732 KB. v7 yang diganti tersimpan di `stills_v7/` (10 file).

## Yang belum / butuh L

1. **Voice**: `voice.wav` + `words.json` (Whisper `--language id`) untuk `code/factory/episodes/07_kangkung_hilang/` → build ulang → timeline nyata. Tanpa ini, render penuh gagal di R5/audio (bukan kegagalan naskah/gambar).
2. **Kata "gas"**: trigger render GitHub Actions setelah repo siap (repo disiapkan, workflow TIDAK di-dispatch).

## File

- Spec: `code/factory/episodes/07_kangkung_hilang.json`
- Hasil build: `code/src/videos/07_kangkung_hilang/` (timeline.ts, stage.ts, takes.ts, set.tsx, look.ts, solids.ts, script.txt)
- Karakter baru: `code/src/engine/chars/charparts.ts` + `code/src/engine/chars_full/charparts.ts` (sari, yuni, dita), `library/characters/characters.json`, `library/characters/CHARACTERS_KAMPUNG.md`
- Visualisasi: `code/src/videos/07_kangkung_hilang/VISUALISASI.md`
