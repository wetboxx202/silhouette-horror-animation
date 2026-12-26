---
name: silhouette-horror-animation
description: >-
  Membuat video cerita horor vertikal 9:16 (30/60/90 detik hingga episode panjang 3–6 menit, berseri maupun pola meta/loop) bergaya animasi bayangan / teater wayang digital yang bergerak lambat namun selalu hidup (WAJIB 3 lapis gerak bersamaan di setiap shot: tokoh berengsel, kamera bergerak, dan lingkungan/cahaya hidup; dilarang diam >1 detik): manusia siluet hitam pekat DENGAN rim light tipis satu sisi mengikuti gerak sendi (opsi konsisten maupun rim natural tidak seragam), sistem 9 arketipe tokoh & 19 aksi rig berengsel, 14 set lokal tradisional hingga sekolah kosong dan kamar modern + laptop (termasuk palet dual-tone biru malam + amber), pencahayaan low-key diegetik (11 sumber cahaya), teknik layar-sebagai-portal & zoom rekursif Droste, 8 varian entitas termasuk inversi hantu putih bercahaya serta hantu rambut menjuntai + jari cakar, 26 katalog shot, efek atmosfer deterministik, mixing audio -14 s.d. -16 LUFS (termasuk opsi VO perempuan santai conversational), tiga varian subtitle tanpa kotak (A: label pembicara & highlight oranye-amber; B: bold putih polos dengan gradasi gelap bawah; C: sans membulat putih outline gelap tipis tanpa header/label dengan highlight selektif), arsitektur Remotion/SVG, dan QA gerak wajib (freezedetect, frame-difference, contact sheet). Pakai untuk kisah horor tradisional Indonesia interior/eksterior, kamar modern/meta layar, aturan misterius, hitungan berhantu, atau serial cliffhanger POV maupun orang ketiga; JANGAN dipakai untuk horor siluet datar tanpa outline di langit gradasi ungu-oranye (pakai siluet-horor-motion), misteri poster detektif berwarna berkotak subtitle (pakai noir-poster-motion), demo FX chibi berwarna tanpa dialog (pakai chibi-fx-showcase), iklan/demo produk AI, gaya fotorealistik, slideshow/gambar diam, animasi penuh 24fps ala anime, atau kartun lincah penuh warna.
---

# Silhouette Horror Animation

Panduan produksi lengkap video horor vertikal **9:16** bergaya **animasi bayangan / teater wayang digital bergerak lambat** pada kanvas **`1080×1920` (30 fps)**: manusia **siluet hitam pekat (`#050606`) dengan *rim light* tipis satu sisi** (konsisten maupun *rim light* natural tidak seragam) yang digerakkan lewat **rig berengsel per sendi** di dalam 14 set horor (13 set lokal tradisional seperti rumah kayu teal-charcoal, gedek anyaman bambu amber hangat, eksterior kampung Jawa navy-teal berkabut, sumur tua, jembatan bambu, kuburan tua, sekolah kosong — serta set **kamar tidur modern + laptop** berpalet **dual-tone biru malam + amber** dengan teknik **layar-sebagai-portal / Droste**), pencahayaan *low-key* diegetik yang selalu hidup, opsi **inversi hantu putih bercahaya** maupun **hantu rambut menjuntai + jari cakar** disorot *backlight* bulan, serta ketegangan yang dibangun lewat gerak merayap, narasi (POV orang pertama, monolog *conversational* meta, atau orang ketiga), dialog hemat, jeda hening (*dead silence*), dan permainan bayangan.

> **ATURAN KERAS WAJIB BERGERAK:** Video ini adalah **animasi**, BUKAN kumpulan gambar diam atau *slideshow*. **Tidak boleh ada adegan yang benar-benar diam lebih dari ±1 detik** (satu-satunya pengecualian adalah *blackout* penuh disengaja maks **±0,7 detik**). **Setiap shot WAJIB memiliki minimal 3 lapis gerak bersamaan**: **(a) gerak tokoh berengsel** (minimal napas mikro, kepala, tangan, atau rambut/kain), **(b) gerak kamera** (*dolly*, *pan parallax*, *tilt*, *orbit tipis*, atau *micro-sway*), dan **(c) gerak lingkungan/cahaya** (*flicker*, kabut, debu, bayangan, pintu, jam, atau riak air). Gerakannya lambat teatrikal ala wayang — **dilarang keras diam total** DAN **dilarang gerak kartun lincah/memantul**.

Komunikasi dengan pengguna memakai Bahasa Indonesia.

---

## 1. Konsep Panggung Bayangan, Perbedaan Skill, Spesifikasi & Palet

### 1.1 Batas Gaya Gerak & Pembedaan Tegas dari Skill Lain
- **Identitas gerak**: animasi bayangan lambat, berat, dan penuh tekanan ala **teater wayang kulit digital** (rig *cut-out* berengsel deterministik berbasis `frame`). Dua ekstrem yang sama-sama **dilarang**: (1) **frame beku / *slideshow* diam >1 detik**, dan (2) **gerak kartun lincah/memantul** (*squash-and-stretch*, *bounce/elastic*, *lip-sync* mulut kartun, atau animasi penuh 24fps ala anime).

| Skill | Gaya Visual Utama | Palet & Pencahayaan | Teks & Subtitle | Kapan Dipakai |
|---|---|---|---|---|
| **`silhouette-horror-animation`** (skill ini) | Siluet hitam pekat ber-**rim light tipis** (konsisten atau natural tak seragam) bergerak berengsel + opsi inversi hantu putih / hantu rambut menjuntai | Sangat gelap *low-key* diegetik: teal-charcoal kayu, gedek amber, kampung navy-teal berkabut, atau **dual-tone biru malam + amber** | Header serif atas (Varian A/B) atau tanpa header (Varian C) + subtitle **tanpa kotak** (Varian A, B, atau C) | Kisah horor tradisional/lokal berseri, kamar modern/meta layar, aturan misterius, hitungan berhantu, POV/orang ketiga |
| `siluet-horor-motion` | Siluet hitam datar **tanpa outline** di ruang luar | Langit gradasi **ungu-oranye** senja/malam dramatis | Label episode + label pembicara bawah bergaya siluet datar | Narasi horor bergaya langit ungu-oranye tanpa rig wayang/rim light |
| `noir-poster-motion` | Ilustrasi vektor flat berwarna + *cel shading* dua-tone | Palet poster terbatas **merah-krem-emas-hitam**, *venetian blinds* | **Kotak hitam bertepi ganda** merah-krem + *nameplate* emas typewriter | Misteri detektif, interogasi, kasus kriminal noir |
| `chibi-fx-showcase` | Tokoh chibi/blocky berwarna berjubah di padang rumput | Efek FX portal lubang hitam emas-ungu-magenta-cyan, petir, kristal | **Tanpa teks, judul, subtitle, maupun dialog** | Demo FX fantasi sinematik murni visual-audio loop ±10–15 dtk |

### 1.2 Anatomi Panggung Bayangan Berlapis & Urutan `z-index`
- **Panggung 4 lapis (*deep parallax* — rumah kayu, lorong, eksterior kampung, sekolah, kuburan)**:
  1. **Background (`parallax 0,25–0,45×`)**: dinding papan/koridor belakang atau langit navy-teal + bulan pucat + siluet jauh.
  2. **Bayangan & cahaya dasar (`0,60–0,80×`)**: proyeksi bayangan di dinding (sinkron atau tak sinkron), berkas celah pintu, genangan cahaya lantai/tanah.
  3. **Midground tokoh & properti (`1,00×`)**: karakter siluet berengsel + *rim light* + properti interaktif (lentera, pintu, ranjang, tangga, sumur, meja).
  4. **Foreground & atmosfer (`1,20–1,45×`)**: tiang/kusen/dedaunan tepi (*proscenium*), *glow* cahaya (`mix-blend-mode: screen`), kabut dekat, debu, **vignette berat `#030404`**, *grain*, dan lapis tipografi.
- **Prinsip panggung 2 lapis (interior datar seperti dapur gedek bambu)**: (1) lapis latar pola anyaman gedek amber berpendar hangat yang bernapas, langsung diikuti (2) lapis siluet properti & karakter hitam pekat berlapis dangkal — menjaga keterbacaan instan ala kelir wayang sekaligus tetap hidup saat kamera *push-in* atau *sway*.
- **Urutan `z-index` wajib di kanvas `1080×1920`**:
  1. `z=10`: Dinding utama (papan kayu, gedek bambu, tembok kusam sekolah/musholla) ATAU langit eksterior + bulan + siluet jauh.
  2. `z=20`: Kabut jauh (`opacity 0.06–0.12`), bayangan proyeksi dinding (`#050606`), garis cahaya celah pintu (`#8fb5a7`), genangan cahaya lantai.
  3. `z=30`: Properti latar/midground (ranjang, rak kendi, wajan gantung, tangga, jam dinding, bangku, sumur, nisan) & entitas samar di kejauhan.
  4. `z=40`: Tokoh manusia siluet hitam pekat (`#050606`) berengsel + *rim light* satu sisi + lentera/senter, ATAU **inversi hantu putih bercahaya** (`#eff4ef` + rambut `#050606`).
  5. `z=50`: Pendaran *glow* (`screen`), berkas senter, riak air, asap dupa, kabut dekat, hujan/debu, napas berkabut.
  6. `z=60`: Bingkai *foreground* tiang/kusen/daun gelap (`#1b140e`/`#050606`) dengan blur tipis opsional (`2–4 px`).
  7. `z=70`: **Vignette berat `#030404`**, gradasi gelap bawah (wajib di Varian B), *film grain* (`opacity 0.03–0.05`), *chromatic aberration* / *glitch* (khusus momen kejut).
  8. `z=80`: Header seri persisten (`±4–6%` atas, **khusus Varian A/B; dinonaktifkan penuh pada Varian C**), judul pembuka (`0–3,5 dtk`, khusus Varian A/B; tidak dipakai pada Varian C), teks hitungan/bisikan, dan subtitle tengah-bawah tanpa kotak.

### 1.3 Spesifikasi Teknis & Input Awal
- **Format target**: `1080×1920` (9:16), **`30 fps`**, H.264 (`yuv420p`, `-crf 18–20`), AAC `192 kbps` `48 kHz` stereo, `-movflags +faststart`.
- **Rentang durasi**: **30 dtk** (teaser/aturan tunggal), **40–60 dtk** (standar 1 lokasi atau meta loop kamar modern), **90 dtk** (berseri lintas interior–eksterior), hingga **3–6 menit** (episode panjang multi-babak). Durasi video wajib cocok dengan audio master (`±0,1 dtk`).
- **Input awal yang dikumpulkan singkat sekali**: (1) premis/naskah orisinal (atau audio VO + SRT), (2) judul seri + nomor bagian (kosongkan bila memakai Subtitle Varian C tanpa header), (3) sudut pandang (POV orang pertama, monolog *conversational* meta, atau orang ketiga + dua suara) & pilihan Subtitle (**Varian A, B, atau C**), (4) daftar tokoh/entitas, pilihan palet (tradisional vs dual-tone modern) & set lokasi, (5) watermark/handle milik pengguna sendiri (opsional).

### 1.4 Palet Warna Terukur & Kontras Suhu Dua Dunia
Jaga **85–90% luas frame** di wilayah hitam pekat, charcoal, teal gelap, navy gelap, atau cokelat tua. Dilarang memakai warna neon, biru-abu terang, atau langit ungu-oranye.

| Peran Visual | Hex Utama | Variasi & Rentang | Aturan Pakai |
|---|---|---|---|
| **Vignette, blackout & tepi gelap** | `#030404` | `#000000`–`#050606` | Pojok layar, gradasi bawah subtitle, blackout `≤0,7 dtk` |
| **Siluet manusia, properti & rambut hantu** | `#050606` | Flat tanpa gradien dalam | Dilarang menggambar mata/mulut/lipatan baju di dalam siluet manusia |
| **Charcoal & kayu balok/kusen** | `#121515` | Kayu `#1b140e` (`#120d09`–`#2a1f16`) | Tiang *foreground*, palang pintu, bangku, jembatan bambu |
| **Dinding papan kayu (teal-charcoal)** | `#182421` | `#111a18`–`#23332f`, celah `#090d0c` | Interior rumah kayu, kamar, lorong, tangga, musholla |
| **Dinding gedek bambu (amber-karamel)** | `#3a2211` | Dasar `#2b190d`, bilah `#6b3e1c`–`#945b28`, nat `#170d06` | Dapur Jawa, rumah gedek, warung malam hangat |
| **Tembok kusam / sekolah kosong** | `#161e20` | Plafon `#0d1314`, papan tulis `#0f1b17`, keramik `#1b2424` | Koridor/kelas sekolah kosong, kamar lembap |
| **Eksterior kampung (navy-teal dingin)** | `#122630` | Langit `#162d38` → `#0f2128` → `#060c0d`, jauh `#0d181b` | Halaman kampung, sumur, jembatan bambu, kuburan tua |
| **Kabut malam & asap dingin** | `#89a8ab` | Asap dupa `#a8bdb9` (`opacity 0.06–0.18`) | 2–3 lapis *parallax* dekat tanah/air/nisan |
| **Bulan pucat krem** | `#ebe5d0` | Inti `#f2ede0`, halo `#a6c2bd` (`opacity 0.14–0.22`) | Eksterior malam, diameter `150–240 px`, `y = 14%–26%` |
| **Cahaya lentera, lilin & warung (hangat)** | `#e59238` | Inti `#f6c471`, luar `#b8641d`, genangan `#c97a2b` | Sumber diegetik hangat interior & jangkar di luar |
| **Rim light hangat (krem-amber)** | `#ebd09e` | Halo stroke `#e59238` (`opacity 0.20–0.30`) | Sisi profil tubuh menghadap api/lentera/lampu hangat |
| **Cahaya celah pintu, senter & rim dingin** | `#8fb5a7` | Celah `#b7d6ca`, senter `#dcebe4`, rim `#7d998f`–`#9db8bd` | Lentera padam, cahaya bulan, senter, petir, celah pintu |
| **Inversi hantu (putih bercahaya)** | `#eff4ef` | Glow `#b8d8d0`–`#d7ebe3`, rambut `#050606` | Khusus penampakan puncak, kemunculan dari gelap, cliffhanger |
| **Teks dialog, header & narasi** | `#f0e7d5` | Header `#dcd2be` (`0.75`), narasi A `#b3ab9c`, Varian B `#f5f5f2`, Varian C `#ffffff` + outline `#070b14` | Kontras tinggi di atas latar gelap tanpa kotak |
| **Label pembicara & highlight (Varian A / C)** | `#eb943c` | Varian A `#eb943c`; Varian C selektif `#f59e38` | Label & highlight A; khusus hook/punchline pada Varian C |
| **Aksen bahaya merah (sangat hemat)** | `#c92a2a` | Maks **≤2–3% luas frame** | Hanya angka terlarang puncak / 1 kata ancaman ekstrem |

- **Kontras suhu & 3 cara berpindah suhu warna**:
  1. **Melintasi ambang/pintu**: tokoh melewati kusen *foreground* atau pintu berderit membuka menyibak malam navy-teal, diikuti *fade through black* `0,25–0,5 dtk` atau *whip pan* `6–10 frame`.
  2. **Lentera sebagai jangkar hangat di eksterior dingin**: saat melangkah keluar, ~80% frame tetap navy-teal dingin; *halo* + genangan elips amber (`rx 220–300, ry 45–70`) bergerak bersama langkah membentuk kantong hangat kecil.
  3. **Lentera padam mendadak**: potong seluruh *glow* amber dalam `2–4 frame` → ruangan jatuh instan ke teal-hitam dingin (`#09100f`–`#182421`) dan *rim light* beralih dari `#ebd09e` ke `#7d998f`.

### 1.5 Varian Palet Dual-Tone Biru Malam + Amber (Alternatif Resmi Set Modern / Meta)
Sebagai alternatif resmi dari palet tradisional (teal-charcoal kayu, gedek amber-karamel, kampung navy-teal), gunakan palet **Dual-Tone Biru Malam + Amber** untuk set kamar tidur modern, begadang, atau cerita meta layar. Gaya permukaannya tetap **ilustrasi datar dengan sapuan tekstur *painterly* halus** (`opacity 0.04–0.08`, tanpa fotorealisme 3D).

| Peran Visual (Dual-Tone Modern) | Hex Utama | Variasi & Rentang | Proporsi & Aturan Pakai |
|---|---|---|---|
| **Dinding kamar navy-indigo** | `#162238` | `#10192b` (sudut) – `#223454` (kena bias bulan) | Bidang dominan latar belakang (`45–55%` frame) |
| **Bayangan sudut, vignette & furnitur jauh** | `#070c17` | Vignette `#050812` (`opacity 0.85–0.94`), bayangan `#0b1222` | Membingkai 4 sudut layar & kedalaman kolong/rak (`25–30%` frame) |
| **Cahaya bulan, kaca jendela & layar laptop** | `#5cc2d6` | Bulan bias `#7fd1de`, tirai kena bulan `#2b556e`, layar `#8de4f2` | Sumber dingin dari belakang/kiri & pantulan layar (`5–10%` frame) |
| **Bulan purnama krem pucat** | `#ece8d5` | Inti `#f7f4e8`, halo luar `#7fd1de` (`opacity 0.18–0.28`) | Terlihat penuh lewat jendela besar; jangkar *backlight* hantu |
| **Lampu meja amber-oranye & highlight teks** | `#f09a36` | Inti `#ffd38a`, pool meja `#d97c24`, highlight subtitle `#f59e38` | Kontras hangat fokus di area kerja meja (`10–14%` frame) |
| **Cokelat kayu tua (meja, rak, kursi, lantai)** | `#3a261b` | Sisi gelap `#1f140f`, sisi kena lampu `#5c3b26` | Memisahkan bidang meja belajar, buku, rak, & bingkai |
| **Siluet tokoh, rambut hantu & properti depan** | `#050606` | Flat pekat `#050606`–`#080a0f` tanpa fitur wajah | Gadis ponytail, hantu rambut menjuntai, bodi laptop/kursi |
| **Rim light natural putih-biru / cyan** | `#cfeef4` | Variasi tipis `#8ad4e0` (`opacity 0.35–0.85`), sisi lampu `#f4b15c` | Tidak seragam (`1,0–2,2 px`), hanya di tepi yang tersapu jendela/layar |

- **Proporsi warna & aturan kontras dingin–hangat**: kunci **75–82%** frame pada spektrum dingin gelap (navy-indigo + bayangan + teal-cyan), **10–15%** pada kantong hangat amber lampu meja (membentuk "zona aman" tempat tokoh bekerja), dan **5–8%** pada krem bulan + putih-cyan layar. Kontras suhu membagi ruang secara psikologis: **area kerja hangat di depan** berhadapan langsung dengan **ruang tidur/jendela dingin biru di belakang** tempat hantu muncul.
- **Kapan dipilih & larangan campur**: pilih palet ini hanya untuk kisah horor modern/urban/kamar tidur/layar. **Dilarang mencampur sembarangan** palet dual-tone biru-indigo ini dengan dinding gedek amber-karamel atau teal-charcoal kampung di dalam satu ruang/video yang sama (kecuali ada perpindahan lokasi eksplisit antar-babak, mis. keluar rumah modern menuju desa tradisional lewat transisi gelap penuh).

---

## 2. Sistem Tokoh Lengkap, Ekspresi Kontur & Rig Berengsel

### 2.1 Proporsi Terukur 9 Arketipe Tokoh (Kanvas `1080×1920`, Skala `1.0×` Full-Body)
Setiap tokoh berupa siluet hitam pekat (`#050606`) tanpa fitur wajah bagian dalam. Pembedaan tokoh dilakukan lewat tinggi, rasio bahu-kepala, kontur rambut/busana, dan satu properti penanda.

| Arketipe | Tinggi (px) & Rasio Kepala | Lebar Bahu (px) | Rasio Torso : Kaki | Kontur Kepala & Rambut | Siluet Pakaian & Penanda Khas |
|---|---|---|---|---|---|
| **Anak (6–10 th)** | `440–520 px` (`5,2–5,5` kepala) | `105–125 px` | `46% : 54%` | Kepala membulat besar, poni pendek atau kuncir kecil | Kaus/gamis longgar selutut, sering memeluk boneka/bantal atau menarik baju orang tua |
| **Remaja / Protagonis** | `680–740 px` (`6,8–7,2` kepala) | `145–168 px` | `44% : 56%` | Dahi-hidung tegas, rambut pendek bertekstur atau sebahu | Jaket tipis/kemeja lengan gulung, celana lurus; sering memegang lentera/senter |
| **Ibu / Perempuan Dewasa** | `690–750 px` (`7,0` kepala) | `138–156 px` | `43% : 57%` | Sanggul rendah rapi atau rambut ikat/kerudung jatuh ke bahu | Kebaya/daster panjang jatuh hingga mata kaki, selendang menjuntai (ikut berayun) |
| **Nenek / Tetua** | `610–670 px` (`6,4` kepala, bahu bungkuk `12°–18°`) | `132–148 px` | `45% : 55%` | Sanggul kecil miring atau kerudung longgar menutup leher | Kain jarik/sarung sempit, selendang, kadang tongkat kayu tipis |
| **Penjaga / Ronda / Bapak** | `750–820 px` (`7,3–7,5` kepala) | `178–205 px` | `45% : 55%` | Rahang tegas, peci/kopiah atau topi rimba/rambut cepak | Sarung dikalungkan di bahu, baju koko/jaket tebal, pentungan/senter/lentera besar |
| **Dukun / Sesepuh Mistis** | `700–760 px` (`7,0` kepala, postur sangat tenang) | `155–175 px` | `44% : 56%` | Udeng/blangkon/rambut panjang terikat belakang, janggut lancip tipis | Jubah/beskap longgar dengan tepi lengan lebar, tasbih/dupa/kain penutup |
| **Sosok Tinggi Kurus (Entitas)** | `880–1060 px` (`8,5–9,5` kepala, janggal) | `118–138 px` (sempit) | `38% : 62%` (tungkai & lengan terlalu panjang) | Kepala memanjang, leher miring `18°–40°`, rambut panjang tergerai tak beraturan | Gaun/kain compang-camping menjuntai menggantung, jemari panjang runcing |
| **Gadis Ponytail Modern** | `670–720 px` (`6,8–7,0` kepala; proporsi semi-realistis anime lembut) | `132–148 px` | `44% : 56%` (saat duduk tinggi efektif `440–490 px`) | Dahi-hidung halus, poni tipis, **ponytail tinggi** terikat di puncak-belakang kepala | Sweater/kaus lengan panjang kasual, kursi belajar; dikenali instan dari kontur ponytail + pose mengetik |
| **Hantu Rambut Menjuntai + Jari Cakar** | `920–1080 px` (`1,35–1,55×` tinggi protagonis; `8,8–9,5` kepala) | `120–136 px` (ramping sempit) | `36% : 64%` (siluet vertikal menjulang) | Kepala sedikit menunduk/miring `10°–22°`, **rambut lurus sangat panjang** menutupi wajah & tubuh hingga `15–35 px` di atas lantai | Rambut menyatu mulus ke gaun panjang jatuh; **lengan sangat kurus** (`14–18 px`), **5 jari cakar runcing melengkung** (`38–52 px`) |

### 2.2 Lembar Konsistensi Tokoh Antar-Episode (*Character Sheet Lock*)
Sebelum memproduksi Episode 1, buat satu berkas JSON/TS `characters.ts` yang **dikunci** untuk seluruh seri agar kontur tokoh tidak melenceng antar-shot:
1. `id` & `archetype` (mis. `protagonis_raka`, `nenek_sari`).
2. `heightPx` & `shoulderWidthPx` pada skala `1.0×` (dilarang mengubah rasio antar-shot; perubahan ukuran hanya lewat `scale` kamera/jarak).
3. `headProfileSvg`: path profil dahi–hidung–bibir–dagu yang sama persis di setiap shot.
4. `hairOrHeadwearSvg` + `hairPivot`: bentuk sanggul/peci/poni + titik engsel ayunan rambut.
5. `garmentSilhouette`: batas ujung baju/sarung/rok dan apakah ada elemen sekunder (selendang/kain).
6. `rimWidthPx` (`2.5 px` standar, `2.0 px` anak, `3.0 px` close-up) & `rimHaloPx` (`7 px`).
7. `dominantHand` (`left` atau `right`) untuk memegang lentera/senter agar tidak berpindah tangan tanpa alasan cerita.
8. `breathPeriodF` (`96–135 f` — anak lebih cepat `84–96 f`, tetua lebih lambat `125–145 f`).
9. `walkPeriodF` (`44–62 f`) & `strideDeg` agar gaya jalan tiap tokoh punya karakter konsisten.
10. `voiceProfile`: catatan warna suara (pitch, tempo, jarak mikrofon) untuk produksi VO.

```ts
// Contoh Lembar Konsistensi Tokoh Terkunci (src/data/characters.ts)
export interface CharacterSheet {
  id: string; archetype: "anak" | "remaja" | "ibu" | "nenek" | "penjaga" | "dukun" | "entitas" | "gadis_ponytail" | "hantu_rambut";
  heightPx: number; shoulderWidthPx: number; rimMode: "consistent" | "natural"; rimWidthPx: number; rimHaloPx: number;
  dominantHand: "left" | "right"; breathPeriodF: number; walkPeriodF: number; strideDeg: number;
  hairPivot: [number, number]; secondaryLagF: number; voiceProfile: string;
}
export const CAST: Record<string, CharacterSheet> = {
  damar: {
    id: "damar", archetype: "remaja", heightPx: 715, shoulderWidthPx: 158, rimMode: "consistent", rimWidthPx: 2.5, rimHaloPx: 7,
    dominantHand: "right", breathPeriodF: 108, walkPeriodF: 50, strideDeg: 18,
    hairPivot: [-14, -255], secondaryLagF: 8, voiceProfile: "dekat, tenang sedikit tegang, 125 kpm",
  },
  nenekSari: {
    id: "nenekSari", archetype: "nenek", heightPx: 635, shoulderWidthPx: 140, rimMode: "consistent", rimWidthPx: 2.5, rimHaloPx: 7,
    dominantHand: "left", breathPeriodF: 134, walkPeriodF: 62, strideDeg: 13,
    hairPivot: [-22, -238], secondaryLagF: 11, voiceProfile: "rendah, sedikit serak, tempo lambat 110 kpm",
  },
};
```

### 2.3 Variasi Rambut, Busana & Penanda Kontur (Keterbacaan Tanpa Wajah)
Saat dua tokoh berdiri berdekatan atau bersilangan, bedakan keduanya secara instan lewat kontur kepala, tepi pakaian, dan elemen sekunder berayun tertinggal (*follow-through*):

| Elemen Kontur | Variasi Siluet yang Disarankan | Gerak Sekunder (*Follow-Through*) | Catatan Pemisahan Visual |
|---|---|---|---|
| **Rambut pendek / cepak** | Tepi poni sedikit bergerigi di dahi, tengkuk bersih | Hampir kaku (`±1°–2°`) | Cocok untuk protagonis/penjaga agar profil hidung-dagu sangat tajam |
| **Rambut sebahu / panjang** | Menjuntai di belakang leher; untuk entitas menutupi sebagian wajah | Ayun `±4°–9°`, fase tertinggal `7–12 f` | Pisahkan jadi sub-grup pivot di tengkuk agar bergerak saat menoleh |
| **Sanggul rendah / konde** | Tonjolan oval tegas di belakang-bawah kepala (`38×28 px`) | Kaku menempel pada grup `head` | Penanda instan untuk arketipe ibu/nenek meski di shot jauh |
| **Peci / kopiah / blangkon** | Garis atas rata miring tipis (`peci`) atau simpul belakang (`blangkon`) | Kaku mengikuti rotasi `head` | Membedakan penjaga/ronda/sesepuh secara cepat dari remaja |
| **Kerudung / selendang** | Kain jatuh menutup bahu ke punggung dengan ujung lancip/melengkung | Ayun ujung `±5°–10°`, tertinggal `9–14 f` | Beri jarak celah tipis antara bahu dan selendang agar *rim light* terbaca |
| **Sarung / kain jarik** | Siluet bawah menyempit ke mata kaki (langkah pendek `12°–15°`) | Lipatan ujung bawah bergeser tipis saat melangkah | Cegah sudut paha >`20°` agar tidak terlihat seperti celana |
| **Kebaya / gamis / jubah** | Garis pinggang ramping lalu melebar lembut ke bawah | Ujung kain tertinggal `6–10 f` saat berjalan/berhenti | Jangan menambah lipatan dalam; seluruh bentuk terbaca dari tepi luar |
| **Ponytail tinggi modern** | Ikatan di puncak-belakang kepala, ekor rambut melengkung lembut (`95–130 px`) | Ayun `±3°–11°`, fase tertinggal `7–10 f` saat menoleh/kaget | Penanda instan protagonis modern dari tampak belakang, OTS, maupun miniatur di layar |
| **Rambut menjuntai menyatu gaun** | Tirai rambut lurus pekat menutupi bahu–torso hingga hampir menyentuh lantai | Ujung rambut mengayun pelan `±3°–5°` (`3,6–4,8 dtk`, *lag* `10–14 f`) | Kontur atas-bawah menyatu vertikal; pisahkan lengan kurus + jari cakar keluar dari sisi tubuh agar siluet tangan terbaca |
| **Tumpang tindih 2 tokoh** | Pisahkan kontur saat berdekatan dengan *rim light* tipis di tokoh depan | Tokoh belakang sedikit lebih kecil (`0.92×`) & *rim* lebih redup (`0.55`) | Mencegah dua siluet `#050606` menyatu menjadi satu gumpalan hitam |

### 2.4 Ekspresi Emosi Tanpa Fitur Wajah (Kontur Kepala–Bahu–Tangan)
Karena wajah bagian dalam selalu hitam pekat (`#050606`), emosi dibaca 100% dari **sudut kepala, elevasi bahu, kurva punggung, gestur tangan, dan tempo napas**:

| Emosi / Kondisi | Sudut Kepala | Posisi Bahu & Torso | Gestur Tangan | Tempo Napas (`scaleY` / Periode) |
|---|---|---|---|---|
| **Tenang / Waspada Awal** | `0°` hingga `+3°` | Torso tegak `0°–2°`, bahu rileks | Lengan jatuh alami atau pegang lentera setinggi pinggang | `1.000–1.012` / `3,8–4,4 dtk` |
| **Curiga / Menguping** | Miring maju `+8°–14°` | Condong depan `6°–10°`, bahu sedikit naik `4 px` | Satu tangan dekat kusen/dinding atau menahan kain | `1.000–1.010` / `4,2–5,0 dtk` (tertahan) |
| **Terkejut Mendadak** | Sentak mundur `-10°–16°` (`3–5 f`) | Bahu terangkat `10–14 px`, torso mundur `4°–7°` | Lengan refleks naik ke dada atau lentera berayun keras `±9°` | Jeda napas `0,4 dtk` lalu cepat `1,8 dtk` |
| **Takut Berat / Terpojok** | Menunduk lalu mendongak patah | Punggung melengkung protektif, bahu terangkat `8–12 px` | Kedua tangan di depan dada/wajah atau meremas pegangan | `1.000–1.020` / `1,6–2,2 dtk` (pendek) |
| **Memperingatkan / Tegas** | Tegak sedikit mendongak `-4°` | Torso tegak berat, bahu mantap | Satu jari/tangan menunjuk lurus lambat (`0,9–1,3 dtk`) | `1.000–1.014` / `3,5 dtk` |
| **Sedih / Pasrah / Berlutut** | Menunduk dalam `+22°–32°` | Bahu turun `6–10 px`, torso bungkuk `14°–22°` | Tangan bertumpu di paha/lantai atau menutupi dahi | `1.000–1.018` / `4,6–5,5 dtk` (hela dalam) |
| **Mengintip / Ragu** | Menjulur perlahan `4–8 px` dari kusen | Hanya 35–50% torso terlihat di tepi pintu | Jari mencengkeram tepi daun pintu | `1.000–1.008` / `4,5 dtk` |
| **Terhipnotis / Kosong** | Lurus kaku `+2°` tak berkedip posisi | Torso sangat tegak, bahu jatuh mati | Lengan menggantung lurus kaku di sisi tubuh | `1.000–1.005` / `5,5–6,0 dtk` (nyaris datar) |

### 2.5 Hierarki Rig Berengsel Per Sendi & Dua Mode Rim Light Resmi
Setiap sendi memakai `transform-origin` tepat di pusat bulatan sendi (`stroke-linecap="round"`, tumpang-tindih segmen `10–14 px` agar sendi tidak pernah renggang saat diputar). **ATURAN WAJIB**: *rim light* TIDAK BOLEH diletakkan sebagai garis luar terpisah yang diam — setiap `<LimbPart />` membungkus stroke *rim light*-nya sendiri di dalam grup pivot sendi yang sama, dengan *offset* `(dx, dy)` ke arah sumber cahaya.

**Dua Opsi Resmi Rim Light (Kunci Satu Mode Per Video):**
- **Mode A — Rim Konsisten Satu Sisi (Default Wayang / Tradisional)**: garis tipis merata (`2,0–3,0 px`, *halo* `7 px` `opacity 0.22`, inti `opacity 0.88–0.95`) di satu sisi profil yang menghadap sumber api/lentera/celah pintu. Cocok untuk set rumah kayu, gedek, kampung, sumur, dan dialog wayang 2 lapis.
- **Mode B — Rim Natural Tidak Seragam (Opsi Resmi Modern / Multi-Sumber)**: garis amat tipis dan **tidak seragam** (`1,0–2,2 px`, `opacity 0.35–0.85`), **bukan outline neon tebal melingkar penuh**. Cahaya hanya menyapu tepi-tepi yang benar-benar terekspos arah fisik sumber cahaya (puncak kepala, bahu atas, tepi luar ponytail, dan punggung tangan dari jendela/bulan/layar berwarna putih-biru/cyan `#cfeef4`–`#8ad4e0`; tepi bahu/lengan dekat lampu meja boleh mendapat bias amber amat tipis `#f4b15c` `1,0–1,6 px` `opacity 0.45–0.70`). Untuk **hantu rambut menjuntai**, keterbacaan utama berasal dari ***backlight* bulan jendela** di belakang tubuhnya, ditambah *rim* tipis putus-putus `0,8–1,5 px` (`opacity 0.30–0.55`) di helaian terluar.
- **Aturan pemilihan & larangan campur**: pilih Mode A untuk gaya wayang tradisional atau Mode B untuk kamar modern dual-tone. **Dilarang mencampur** outline konsisten tebal dan rim natural putus-putus pada tokoh di dalam shot yang sama tanpa alasan fisik perubahan sumber cahaya (mis. lampu mati total atau tersorot langsung senter/inversi).

| Sendi / Grup | Induk (*Parent*) | Pivot Relatif (skala dewasa `720 px`) | Batas Rotasi Aman | Urutan Render (Belakang → Depan) |
|---|---|---|---|---|
| `root` | Panggung (`midground`) | `(0, 0)` di pusat panggul | Translasi `x, y + bobY`, flip `scaleX(±1)` | Wadah seluruh tokoh |
| `backArm` → `backForearm` | `torso` | Bahu `(4, -185)`, Siku `(4, -90)` | Bahu `-65°..+85°`, Siku `-110°..0°` | 1 (paling belakang) |
| `backThigh` → `backCalf` → `backFoot` | `root` (pinggul) | Pinggul `(-4, 0)`, Lutut `(-4, 138)`, Mata kaki `(-4, 272)` | Paha `-35°..+45°`, Lutut `0°..+65°` | 2 |
| `torso` (+ `garmentTail`) | `root` | Pinggul `(0, 0)` | Condong `-15°..+30°`, napas `scaleY(1..1.018)` | 3 |
| `neck` → `head` → `hair/scarf` | `torso` | Pangkal leher `(0, -212)`, Rambut `(-14, -255)` | Leher `-20°..+32°`, Rambut `±12°` (fase tertinggal) | 4 |
| `frontThigh` → `frontCalf` → `frontFoot` | `root` (pinggul) | Pinggul `(4, 0)`, Lutut `(4, 138)`, Mata kaki `(4, 272)` | Paha `-35°..+45°`, Lutut `0°..+65°` | 5 |
| `frontArm` → `frontForearm` → `handProp` | `torso` | Bahu `(12, -185)`, Siku `(12, -90)`, Gagang `(18, -10)` | Bahu `-75°..+110°`, Siku `-120°..0°`, Lentera `±12°` | 6 (paling depan) |

### 2.6 Tabel 19 Aksi Rig Berengsel Terukur (Durasi, Sudut, Easing)

| # | Aksi Tokoh | Durasi / Periode (`30 fps`) | Parameter Sudut & Translasi Sendi | Easing & Catatan Teknis |
|---|---|---|---|---|
| 1 | **Napas diam (wajib)** | `3,2–4,5 dtk` (`96–135 f`) | Torso `scaleY 1.000–1.016`, bahu naik `2–5 px`, kepala `±1,2°`, lengan `±1,5°` | Sinusoidal halus; wajib aktif di setiap shot agar tokoh tak pernah beku |
| 2 | **Jalan pelan** | 1 siklus `1,4–2,0 dtk` (`42–60 f`) | Paha `±14°–22°`, lutut `0°–26°`, lengan `±10°–16°`, *bob* `-4..-8 px`, maju `45–85 px/dtk` | Sinusoidal *ease-in-out*; lentera pendulum tertinggal `7–9 f` |
| 3 | **Lari kecil / bergegas** | 1 siklus `0,65–0,85 dtk` (`20–26 f`) | Condong torso `+14°–18°`, paha `±28°–36°`, lutut `10°–48°`, lengan `±26°–34°`, maju `140–210 px/dtk` | Kurva kuat tanpa *bounce* kartun; jaga bobot kaki tetap berat |
| 4 | **Naik tangga satu-satu** | `0,9–1,3 dtk` (`27–39 f`) / anak tangga | Paha depan `+26°–36°`, lutut `+38°–52°`, torso condong `+6°–10°`, naik `Y -32..-42 px`, maju `X +28..38 px` | Kubik *ease-in-out* + jeda tumpuan `5–7 f` tiap pijakan |
| 5 | **Mengetuk pintu** | 3 ketukan dalam `1,1–1,4 dtk` | Bahu tetap `-48°`, siku ayun `-68° → -42°` (`3–4 f` maju, `5–6 f` tarik), torso ikut dorong `+1,5°` | *Ease-out* tegas saat bentur, sinkron tepat frame dengan SFX ketuk |
| 6 | **Membuka pintu berpalang** | `1,6–2,8 dtk` (`48–84 f`) | Tangan angkat palang (`bahu -40°→-62°`, `18 f`), lalu dorong/tarik bahu `-55°→-22°`, torso mundur `4°` | Kubik lambat; sinkronkan lebar celah cahaya `#8fb5a7` & derit pintu |
| 7 | **Memegang / angkat lentera** | Angkat `0,9–1,5 dtk` (`27–45 f`) | Bahu `-25°→-58°`, siku `-55°→-35°`, gagang lentera pendulum `±3°–6°` (periode `1,8–2,4 dtk`) | *Ease-out* lambat; pindahkan pusat *halo* + genangan cahaya mengikuti koordinat tangan |
| 8 | **Menyorot senter** | Sapuan `1,8–3,2 dtk` (`54–96 f`) | Bahu `-35°→-68°`, pergelangan `±18°`, kerucut cahaya ikut rotasi lengan + *micro-tremor* `±0,6°` | *Ease-in-out* lambat dengan jeda `0,4 dtk` saat menyapu sudut gelap |
| 9 | **Mundur ketakutan** | 1 langkah `0,8–1,1 dtk` (`24–33 f`) | Torso miring belakang `-6°..-10°`, bahu naik `10 px`, kaki seret mundur `X -35..-55 px`, lengan naik bertahan `-55°` | *Ease-out* berat; kepala tetap terkunci menghadap ancaman |
| 10 | **Berlutut / bersimpuh** | Turun `1,3–2,0 dtk` (`39–60 f`) | Root turun `Y +180..220 px`, paha depan `+78°`, lutut `+95°`, torso condong `+18°–26°`, kepala tunduk `+24°` | *Ease-in-out* berat; saat sudah berlutut, bahu tetap bernapas naik-turun |
| 11 | **Menoleh patah (horor)** | `0,10–0,17 dtk` (`3–5 f`) | Kepala sentak `14°–24°` lalu tahan; bahu ikut `2°–3°`; rambut berayun tertinggal `6–10 f` | *Ease-out* tajam (`cubic-bezier(0.1, 0.9, 0.2, 1)`), **nol *bounce***; kamera tetap push-in |
| 12 | **Menoleh halus (waspada)** | `0,8–1,5 dtk` (`24–45 f`) | Leher berputar perlahan `±8°–18°`, bahu mengikuti tipis `1°–2°`, dagu sedikit turun `+2°` | Kubik *ease-in-out*; dipakai saat dialog atau mengecek bunyi pelan |
| 13 | **Menunjuk pelan** | `0,9–1,4 dtk` (`27–42 f`) | Bahu naik `-10°→-82°`, siku melurus `-70°→-8°`, torso condong `+4°`, jari/lengan tahan sambil gemetar mikro `±0,5°` | *Ease-out* khidmat ala dalang wayang |
| 14 | **Menggendong anak** | Kontinu (`walk` `1,7–2,2 dtk`) | Kedua lengan melingkar (`bahu -35°`, `siku -88°`), rig anak jadi *child* grup `torso` dengan *bob* tertinggal `3 f` | Torso condong belakang `-4°` menahan beban; kepala anak bersandar di bahu |
| 15 | **Menyeret kaki / benda berat** | 1 tarikan `1,5–2,2 dtk` (`45–66 f`) | Kaki sehat melangkah `+18°`, kaki/benda seret tertinggal `-8°` meluncur di lantai (`Y` tetap), torso miring `+14°` | Kurva asimetris (tarikan berat `65%` siklus, jeda napas `35%`); sinkron SFX gesekan |
| 16 | **Mengetik di laptop (duduk)** | Ritmis kontinu `4–6 ketukan/dtk` (`5–7 f`/ketuk) | Torso condong `+6°–9°`, kepala tunduk `+14°–18°`, bahu `-30°`, siku `-86°`, pergelangan & jari bergantian `±3–5 px`, ponytail goyang `±1,5°` | Deterministik sinkron karakter di layar; bahu tetap bernapas (`100–118 f`) |
| 17 | **Tangan terangkat kaget (di meja)** | Sentak `0,13–0,20 dtk` (`4–6 f`) lalu tahan gemetar | Kedua siku naik cepat `-85° → -115°`, tangan terangkat `45–75 px` di atas keyboard, bahu naik `10–14 px`, kepala sentak mundur `-8°..-12°` | *Ease-out* tajam tanpa *bounce* kartun; jeda napas `0,35 dtk` lalu pendek cepat |
| 18 | **Menoleh dari layar ke belakang/samping** | Curiga `0,9–1,4 dtk` (`27–42 f`) / klimaks `4–5 f` | Leher berputar `±16°–26°`, bahu ikut memutar `4°–6°`, ponytail ayun tertinggal `7–10 f` (`±8°–12°`) | Kubik *ease-in-out* saat curiga, *ease-out* tajam tanpa pantulan saat kaget |
| 19 | **Mundur dari kursi / mendorong kursi** | `0,8–1,3 dtk` (`24–39 f`) | Torso condong belakang `-10°..-14°`, pinggul & kursi meluncur mundur `X -45..-85 px`, satu tangan mendorong tepi meja lalu terangkat bertahan | *Ease-out* berat sinkron SFX gesekan kursi; pandangan tetap terkunci ke layar/hantu |

- **Gerak khas Hantu Rambut Menjuntai (Aksi Entitas Modern)**: tidak berjalan berkaki; gunakan **melayang mikro** (*hover* `±5–10 px`, periode `3,2–4,4 dtk`), **membesar bertahap** antar-cut atau di dalam layar (`scale 0.28× → 0.58× → 0.95× → 1.15×`), **lengan kurus & jari cakar terangkat pelan** (`16–28 px/dtk`, siku melurus `-45° → -18°`), serta **ayunan tirai rambut tertinggal** (`±3°–5°`, *lag* `10–14 f`).

```tsx
{/* Komponen Segmen Berengsel: mendukung rim konsisten (Mode A) & rim natural tak seragam (Mode B) */}
interface LimbPartProps {
  d: string;
  rimColor: string;
  dx: number; // +2.5 bila cahaya di kanan, -2.5 bila di kiri
  dy: number; // -1.5 bila cahaya di atas
  rimWidth?: number;
  rimMode?: "consistent" | "natural";
  naturalMaskDash?: string; // mis. "46 18 28 24" agar rim hanya menyapu tepi terekspos cahaya
  naturalOpacity?: number;  // 0.35..0.85 untuk Mode B
}
export const LimbPart: React.FC<LimbPartProps> = ({
  d, rimColor, dx, dy, rimWidth = 2.5, rimMode = "consistent",
  naturalMaskDash = "52 22 30 28", naturalOpacity = 0.72,
}) => {
  const isNat = rimMode === "natural";
  const w = isNat ? Math.min(2.2, rimWidth * 0.72) : rimWidth;
  return (
    <>
      <path d={d} fill="none" stroke={rimColor} strokeWidth={w * (isNat ? 2.1 : 2.8)}
            opacity={isNat ? naturalOpacity * 0.22 : 0.22} strokeDasharray={isNat ? naturalMaskDash : undefined}
            strokeLinecap="round" strokeLinejoin="round" transform={`translate(${dx * (isNat ? 0.65 : 1)},${dy * (isNat ? 0.65 : 1)})`} />
      <path d={d} fill="none" stroke={rimColor} strokeWidth={w}
            opacity={isNat ? naturalOpacity : 0.92} strokeDasharray={isNat ? naturalMaskDash : undefined}
            strokeLinecap="round" strokeLinejoin="round" transform={`translate(${dx * (isNat ? 0.65 : 1)},${dy * (isNat ? 0.65 : 1)})`} />
      <path d={d} fill="#050606" stroke={rimColor} strokeWidth={isNat ? 0.7 : 1} strokeOpacity={isNat ? 0.1 : 0.16}
            strokeLinecap="round" strokeLinejoin="round" />
    </>
  );
};

{/* Rig Manusia Berengsel: pinggul -> tungkai & torso -> kepala/rambut + lengan -> lentera */}
<g transform={`translate(${x}, ${y + bobY}) scale(${facing}, 1)`}>
  <g style={{ transformOrigin: "0px 0px", transform: `rotate(${backHip}deg)` }}>
    <LimbPart d={PATHS.thigh} rimColor={rim} dx={dx} dy={dy} />
    <g style={{ transformOrigin: "0px 138px", transform: `rotate(${backKnee}deg)` }}>
      <LimbPart d={PATHS.calf} rimColor={rim} dx={dx} dy={dy} />
    </g>
  </g>
  <g style={{ transformOrigin: "0px 0px", transform: `rotate(${lean}deg) scale(1,${breathScaleY})` }}>
    <LimbPart d={PATHS.torso} rimColor={rim} dx={dx} dy={dy} />
    <g style={{ transformOrigin: "0px -212px", transform: `rotate(${headDeg}deg)` }}>
      <LimbPart d={PATHS.head} rimColor={rim} dx={dx} dy={dy} />
      <path d={PATHS.hair} fill="#050606"
            style={{ transformOrigin: "-14px -255px", transform: `rotate(${hairLagDeg}deg)` }} />
    </g>
    <g style={{ transformOrigin: "12px -185px", transform: `rotate(${shoulderDeg}deg)` }}>
      <LimbPart d={PATHS.upperArm} rimColor={rim} dx={dx} dy={dy} />
      <g style={{ transformOrigin: "12px -90px", transform: `rotate(${elbowDeg}deg)` }}>
        <LimbPart d={PATHS.forearm} rimColor={rim} dx={dx} dy={dy} />
        <g style={{ transformOrigin: "18px -10px", transform: `rotate(${lanternSwing}deg)` }}>
          {lanternNode}
        </g>
      </g>
    </g>
  </g>
  <g style={{ transformOrigin: "4px 0px", transform: `rotate(${frontHip}deg)` }}>
    <LimbPart d={PATHS.thigh} rimColor={rim} dx={dx} dy={dy} />
    <g style={{ transformOrigin: "4px 138px", transform: `rotate(${frontKnee}deg)` }}>
      <LimbPart d={PATHS.calf} rimColor={rim} dx={dx} dy={dy} />
    </g>
  </g>
</g>
```

---

## 3. Katalog Latar & Set Rinci (14 Set Produksi)

Garis lantai konsisten pada **`y = 66%–72%`** (`y ≈ 1270–1380 px`), kecuali shot *top-down* atau tangga diagonal. Semua set wajib memisahkan lapisan kedalaman agar *parallax* kamera bekerja alami.

**Skala Penempatan Tokoh Berdasarkan Kedalaman Set:**
- **Dekat / Close-Up (`scale 1.25–1.45×`)**: `rimWidth = 3.0 px`, kabut di belakang tokoh, fokus profil kepala–bahu–tangan.
- **Sedang / Midground Inti (`scale 0.95–1.08×`)**: `rimWidth = 2.5 px`, seluruh atau 3/4 tubuh bertumpu tepat di garis lantai `y = 1290–1360 px`.
- **Jauh / Latar Dalam (`scale 0.50–0.75×`)**: `rimWidth = 1.6–2.0 px` (`opacity 0.65`), tambahkan kabut tipis di depan tokoh (`opacity 0.12–0.22`) untuk kedalaman atmosfer.

| # | Nama Set | Lapisan Kedalaman & Faktor *Parallax* | Properti Kunci | Sumber Cahaya Utama | Palet Hex Khas | Gerak Lingkungan Khas |
|---|---|---|---|---|---|---|
| 1 | **Rumah kayu utama** | BG dinding papan vertikal (`0,35×`), bayangan (`0,65×`), MG tokoh+bangku (`1,0×`), FG tiang/balok (`1,35×`) | Tiang kayu `#1b140e`, pintu palang Z, bangku panjang, jam bandul, tirai pintu | Lentera gantung / celah pintu `#8fb5a7` | `#182421`, `#141e1c`, `#1b140e`, `#090d0c` | Jam berdetak `6°/dtk`, bandul `±10°`, tirai berkibar, *flicker* lentera |
| 2 | **Interior gedek bambu** | Panggung 2 lapis: BG pola anyaman gedek (`0,4×`), MG properti+tokoh datar (`1,0×`), FG kusen (`1,25×`) | Dinding belah ketupat, jendela kayu kecil, dipan bambu, kalender/jimat kertas | Lentera minyak hangat `#e59238` | `#2b190d`, `#3a2211`, `#6b3e1c`, `#945b28` | Denyut hangat di anyaman, kertas/jimat bergetar, bayangan dinding membesar |
| 3 | **Dapur Jawa tradisional** | Panggung 2 lapis di depan gedek (`0,4×` / `1,0×` / `1,25×`) | Rak kendi/botol tanah liat, wajan & panci gantung, tungku bara redup, tirai dapur | Bara tungku + lentera gantung | `#2b190d`, `#573114`, `#e59238`, `#050606` | Wajan gantung berayun mikro `±1,5°`, asap tipis naik, tirai dapur berkibar |
| 4 | **Kamar tidur gelap** | BG papan + jendela malam (`0,35×`), MG ranjang kayu+kelambu (`1,0×`), FG tepi lemari (`1,3×`) | Ranjang kayu, kelambu/tirai transparan, lampu meja redup, cermin dinding | Lampu meja `#e59238` / bulan lewat jendela | `#121a18`, `#182421`, `#8fb5a7`, `#030404` | Kelambu mengembang pelan, lampu meja berkedip drop `3 f`, bayangan melintas di jendela |
| 5 | **Lorong rumah / kayu** | Perspektif 1 titik: pintu ujung (`0,25×`), papan samping (`0,6×`), tokoh (`1,0×`), kusen dekat (`1,4×`) | Deretan pintu kamar kiri-kanan, lampu gantung jauh, papan lantai memanjang | Celah pintu ujung `#8fb5a7` / lentera tangan | `#111918`, `#1a2523`, `#8fb5a7` | Pintu di ujung berderit membuka `2°→9°`, debu melintas berkas cahaya |
| 6 | **Tangga kayu / loteng** | BG dinding tinggi (`0,3×`), MG anak tangga diagonal + pagar kayu (`1,0×`), FG balok atas (`1,35×`) | 7–9 anak tangga berderit, pegangan kayu, pintu loteng setengah terbuka di atas | Cahaya dingin dari celah loteng / lentera | `#141c1a`, `#1b140e`, `#7d998f` | Debu jatuh dari celah loteng, bayangan memanjang di dinding mengikuti pijakan |
| 7 | **Sumur tua (samping & top-down)** | Samping: langit (`0,25×`), pohon (`0,5×`), sumur+tokoh (`1,0×`), daun FG (`1,35×`). Top-down: 4 cincin bata konsentris + air | Atap pelana 2 tiang, katrol kayu + tali + timba, dinding bata melingkar, lilin bibir sumur | Bulan `#ebe5d0` + lilin kecil + glow hantu | `#122630`, `#161c1d`, `#040708`, `#8fb5a7` | Tali/timba berayun `±3°`, lilin berkedip rapuh, 3 cincin riak air konsentris |
| 8 | **Halaman & jalan kampung** | Langit+bulan (`0,2×`), atap genteng+kelapa (`0,45×`), pagar bambu+tiang kabel (`0,75×`), jalan+tokoh (`1,0×`), daun (`1,35×`) | Rumah limasan/pelana, 1 jendela redup amber, pagar bambu, tiang listrik+kabel Bezier | Bulan pucat + lentera di tangan | `#162d38`, `#0f2128`, `#0d181b`, `#081012` | Kabut melayang `8–16 px/dtk`, pucuk kelapa goyang `±2,5°`, genangan lentera maju |
| 9 | **Warung malam / pos ronda** | BG jalan gelap (`0,3×`), MG atap seng/terpal + bangku panjang (`1,0×`), FG tiang bambu (`1,3×`) | Gelas/termos siluet, tirai terpal/karung, kentongan bambu tergantung, lampu bohlam redup | Bohlam tunggal hangat `#e59238` (radius sempit) | `#1b140e`, `#2a1b0e`, `#101d22`, `#e59238` | Bohlam berayun `±3°`, serangga kecil melingkari lampu, terpal berkibar angin |
| 10 | **Musholla / langgar tua** | BG dinding kayu & kisi ventilasi (`0,35×`), MG mimbar/bedug/tirai saf (`1,0×`), FG tiang teras (`1,3×`) | Bedug gantung + kentongan, tirai pembatas saf, rak mukena/kitab, serambi panggung | Lampu serambi redup + cahaya bulan lewat kisi | `#15201e`, `#1b140e`, `#8fb5a7`, `#ebd09e` | Tirai saf melambai pelan, kisi cahaya bulan menggeser tipis, debu melayang |
| 11 | **Jembatan bambu berkabut** | BG bulan+pepohonan seberang (`0,25×`), kabut kali (`0,6×`), MG gelagar+pegangan bambu (`1,0×`), ilalang FG (`1,35×`) | Batang bambu horizontal, ikatan tali, tiang miring, permukaan sungai gelap di bawah | Bulan pucat + lentera tangan | `#122630`, `#0a1518`, `#89a8ab`, `#e59238` | Kabut tebal menyapu sungai, ilalang tepi goyang `±5°`, riak permukaan kali |
| 12 | **Kuburan tua / keramat** | BG bukit+bulan (`0,2×`), nisan jauh+kamboja (`0,5×`), MG nisan utama+pagar tua (`1,0×`), ranting FG (`1,4×`) | Nisan batu/kayu miring, pohon kamboja berliku, cungkup kecil, sesajen/dupa | Bulan pucat + bara dupa / senter | `#0f1f26`, `#091215`, `#89a8ab`, `#d7ebe3` | Asap dupa meliuk naik, daun kamboja jatuh pelan, 4–6 kunang-kunang redup |
| 13 | **Sekolah kosong malam** | BG papan tulis+jendela koridor (`0,35×`), MG deret meja-kursi kayu (`1,0×`), FG kusen pintu kelas (`1,35×`) | Papan tulis, jam kelas mati/berdetak, deret bangku kosong, pintu kelas berjendela atas | Bulan lewat jendela + senter / neon rusak | `#161e20`, `#0f1b17`, `#8fb5a7`, `#050606` | Tirai jendela berkibar, kerucut senter menyapu bangku, debu kapur melayang |
| 14 | **Kamar tidur modern + laptop** | BG dinding navy-indigo + jendela besar + bulan + rak/tempat tidur (`0,35×`), bayangan/pool cahaya (`0,65×`), MG meja belajar kayu + laptop + kursi + tokoh (`1,0×`), FG tepi lampu/buku/kursi (`1,28×`) | Meja belajar kayu, laptop terbuka, lampu meja berkaki lentur, mug, tumpukan buku, kursi, jam dinding bundar (`02:00`), jendela bertirai + bulan purnama, rak buku/tanaman/bingkai, tempat tidur, karpet | 3 sumber: bulan biru jendela + lampu meja amber + layar laptop cyan | `#162238`, `#070c17`, `#5cc2d6`, `#ece8d5`, `#f09a36`, `#3a261b`, `#050606` | Isi layar berubah/ketik, jam dinding berdetak `6°/dtk`, tirai bergoyang, pantulan layar berkedip halus, uap mug naik, daun tanaman goyang mikro |

### 3.1 Detail Set 14 (Kamar Modern + Laptop), Tekstur *Painterly* & *Prop Sheet Lock*
Berbeda dari 13 set tradisional kayu/gedek, Set 14 merepresentasikan **kamar tidur modern anak muda yang terasa dihuni (*lived-in*)** dalam gaya **ilustrasi datar dengan tekstur sapuan kuas (*painterly*) amat halus** (`opacity 0.04–0.08`, tanpa fotorealisme 3D atau refleksi PBR).

- **Prop Sheet Lock Wajib Antar-Shot (Koordinat Acuan Wide `1080×1920`, Garis Lantai `y = 1360 px`)**:
  Kunci posisi objek berikut di `src/data/sets/modernRoomLock.ts` agar semua sudut kamera (wide belakang, OTS, top-down, mirror di layar laptop, wide akhir) **100% konsisten**:
  1. **Jendela besar bertirai + bulan purnama**: sisi kiri-tengah dinding belakang (`x = 120..500 px`, `y = 260..880 px`), bulan diameter `155–185 px` di `(285, 430)`, tirai dua helai menjuntai di kedua tepi jendela.
  2. **Jam dinding bundar**: dinding tengah-kanan (`cx = 760 px`, `cy = 340 px`, diameter `110 px`), jarum awal menunjukkan **`02:00`** (jarum detik bergerak nyata `6°/dtk`).
  3. **Rak dinding + tanaman pot + bingkai foto**: di bawah/samping jam (`x = 640..940 px`, `y = 510..670 px`), 1 pot tanaman berdaun menjuntai, 2 bingkai foto kecil, 5–7 punggung buku miring.
  4. **Tempat tidur + bantal + karpet lantai**: sudut belakang-kiri di bawah jendela (`x = 40..440 px`, `y = 940..1330 px`), karpet bundar/oval datar di lantai (`cx = 510 px`, `cy = 1440 px`).
  5. **Meja belajar kayu + kursi + properti kerja**: kanan-tengah foreground/midground (`x = 340..1020 px`, permukaan meja `y = 1040..1120 px`), **laptop** tepat di depan tokoh (`x = 580..800 px`, layar `16:10` miring `12°`), **lampu meja berkaki lentur** di kanan atas meja (`x = 850..960 px`, kap mengarah kiri-bawah ke area ketik), **mug keramik hangat** di kiri laptop (`x = 455..510 px`), **tumpukan 3 buku** di ujung kanan/kiri meja, **kursi belajar** tepat di depan meja (`x = 590..770 px`).
- **3 Sumber Cahaya Terkunci di Set 14**: (1) **Bulan biru-cyan dari jendela** (`#5cc2d6` / `#ece8d5`) membentuk cahaya isi dingin ruangan & ***backlight* halo di belakang hantu**, (2) **Lampu meja amber** (`#f09a36` / `#ffd38a`) membentuk *pool* hangat terfokus pada meja, buku, mug, dan sisi kanan tokoh, (3) **Layar laptop cyan-putih** (`#8de4f2` / `#5cc2d6`) menerangi jari, pergelangan tangan, keyboard, dan dagu tokoh; seluruh sudut ditutup vignette berat `#050812` (`opacity 0.85–0.94`).
- **Gerak Lingkungan Wajib Set 14 (Anti-Statis)**: meski kamar modern tampak tenang, aturan **3 lapis gerak** tetap ketat — kombinasikan minimal 3 gerak aktif tiap shot: (a) isi layar laptop mengetik/berubah + pantulan cyan di tangan/meja berdenyut `±4%`, (b) jarum jam dinding berdetak `6°/dtk`, (c) tirai jendela bergoyang lembut `±2,5°–5°` (periode `3,6–4,4 dtk`), (d) uap tipis dari mug naik `14–22 px/dtk` (`opacity 0.08–0.14`, 2 pita Bezier), (e) daun tanaman rak bergoyang mikro `±1,2°` (`4,8 dtk`).
- **4 Framing Khas Set 14**: (1) *Wide* belakang/3-perempat tokoh menatap laptop (memperlihatkan kamar utuh + jendela bulan), (2) *Over-the-shoulder* & *top-down* keyboard–layar (menekankan aktivitas mengetik), (3) *Zoom* masuk ke isi layar (*mirror set* / Droste), (4) *Wide* akhir berdampingan saat hantu sudah berdiri di dunia nyata.

```tsx
{/* Pola SVG Gedek Anyaman Bambu (Diamond Weave Amber) */}
<pattern id="gedekWeave" width="48" height="48" patternUnits="userSpaceOnUse">
  <rect width="48" height="48" fill="#2b190d" />
  <path d="M-12,12 L12,-12 M0,48 L48,0 M36,60 L60,36" stroke="#7d4a20" strokeWidth="14" />
  <path d="M-12,36 L12,60 M0,0 L48,48 M36,-12 L60,12" stroke="#573114" strokeWidth="14" opacity="0.88" />
  <path d="M0,48 L48,0 M0,0 L48,48" stroke="#170d06" strokeWidth="2" />
</pattern>

{/* Konstruksi Top-Down Mulut Sumur Konsentris (Air Hitam + 3 Riak Cincin) */}
<g transform="translate(540, 960)">
  <circle r={420} fill="#161c1d" stroke="#050606" strokeWidth={10} />
  <circle r={355} fill="#111718" stroke="#050606" strokeWidth={8} strokeDasharray="58 6" />
  <circle r={295} fill="#0b1011" stroke="#050606" strokeWidth={6} strokeDasharray="44 5" />
  <circle r={255} fill="#040708" />
  {[0, 1, 2].map((i) => {
    const p = ((frame + i * 25) % 75) / 75;
    return <circle key={i} r={24 + p * 215} fill="none" stroke="#8fb5a7"
                   strokeWidth={2.2 - p * 1.1} opacity={(1 - p) * 0.36} />;
  })}
</g>

{/* Dinding Papan Kayu Vertikal Deterministik + Pintu Palang Z & Celah Cahaya */}
<g>
  {Array.from({ length: 12 }, (_, i) => {
    const tones = ["#141e1c", "#182421", "#1c2926", "#16211f"];
    return (
      <g key={i}>
        <rect x={i * 92} y={0} width={90} height={1340} fill={tones[(i * 7 + 3) % tones.length]} />
        <rect x={i * 92 + 90} y={0} width={2} height={1340} fill="#090d0c" />
        <line x1={i * 92 + 28 + (i % 3) * 14} y1={40} x2={i * 92 + 26 + (i % 3) * 14} y2={1320}
              stroke="#0c1211" strokeWidth={1.2} opacity={0.14} />
      </g>
    );
  })}
  {/* Pintu papan palang Z dengan celah cahaya #8fb5a7 yang melebar sesuai crackPx */}
  <rect x={350} y={420} width={380} height={900} fill="#121a18" stroke="#070a09" strokeWidth={6} />
  <path d="M365,610 H715 M365,1120 H715 M375,620 L705,1110" stroke="#1b140e" strokeWidth={24} />
  <rect x={730} y={420} width={crackPx} height={900} fill="#b7d6ca" opacity={0.44} />
  <polygon points={`730,1320 ${730 + crackPx},1320 ${730 + crackPx + 140},1520 670,1520`}
           fill="#8fb5a7" opacity={0.22} />
</g>
```

---

## 4. Sistem Cahaya Sinematik Diegetik

Prinsip: **semua cahaya wajib memiliki sumber fisik di dalam dunia cerita** (*diegetic*), selalu bergerak/berdenyut halus, dan selalu dibingkai vignette berat (`#030404`, sudut `opacity 0.88–0.96`).

### 4.1 Tabel 11 Sumber Cahaya Diegetik (Parameter Terukur)

| Sumber Cahaya | Inti / Halo Hex | Radius / Lebar (`1080×1920`) | Opasitas Halo | Rim Light Manusia | Pola *Flicker* / Gerak | Perilaku Bayangan |
|---|---|---|---|---|---|---|
| **1. Lentera minyak (tangan)** | `#f6c471` / `#e59238` | Halo `220–360 px` + genangan `rx 250, ry 55` | `0.26–0.38` | `#ebd09e` (`2.5 px`) | Ayun `±3°–6°`, flicker `0.88–1.04` | Bayangan kaki memanjang & bergeser berlawanan ayunan |
| **2. Lampu minyak gantung** | `#f6c471` / `#d9822b` | Radius `340–520 px` dari atas | `0.22–0.34` | `#ebd09e` (sisi atas-samping) | Pendulum lambat `±2°–4°` (`3,5 dtk`) | Bayangan di dinding bawah berayun `±5–10%` |
| **3. Lilin kecil** | `#ffe09e` / `#e89c3e` | Radius sempit `85–160 px` | `0.24–0.36` | `#ebd09e` (`1.8 px`, tipis) | Flicker rapuh tak teratur `0.78–1.06` | Bayangan amat tajam & bergetar di dekat api |
| **4. Senter (kerucut)** | `#eef7f2` / `#a9c9be` | Panjang `550–950 px`, sudut buka `22°–32°` | `0.16–0.28` | `#c8e3dc` (hanya yang tersorot) | Sapuan tangan + *micro-tremor* `±0,6°` | Di luar kerucut jatuh pekat `#050606`; debu tampak di berkas |
| **5. Cahaya bulan pucat** | `#f2ede0` / `#a6c2bd` | Disk `150–240 px`, halo `340–480 px` | `0.14–0.22` | `#9db8bd` (`2.0 px`) | Stabil sangat lembut (`±2%` tertutup kabut) | Siluet berlapis datar, bayangan tanah tipis (`opacity 0.25`) |
| **6. Celah pintu pucat** | `#d0e8de` / `#8fb5a7` | Garis celah `6–36 px` + sebaran lantai `220 px` | `0.22–0.50` | `#8fb5a7` (sisi menghadap pintu) | Melebar-menyempit saat pintu berderit | Siluet melintas di luar memutus garis celah `8–18 f` |
| **7. Jendela menyala / luar** | `#e59238` (dalam) / `#8fb5a7` (luar) | Persegi kisi `180×260 px` + proyeksi dinding | `0.18–0.32` | Sesuai suhu jendela | Tirai bergoyang memotong kotak cahaya | Kisi jendela terproyeksi miring di dinding/lantai |
| **8. Kilatan petir** | `#e8f3f5` / `#8fb5a7` | Seluruh frame (latar & jendela) | `0.45–0.75` (singkat) | `#dcebe4` (`3.5 px` sesaat) | Double-flash: `2 f` terang → `2 f` gelap → `3 f` terang → pudar `6 f` | Mengungkap entitas tersembunyi di latar belakang selama `<0,4 dtk` |
| **9. Glow hantu inversi** | `#eff4ef` / `#b8d8d0` | Ellipse `rx 220, ry 350` di belakang sosok | `0.22–0.38` | `#c8e3dc` (menghadap sosok) | Denyut lambat `±8%` (`2,8–3,6 dtk`) | Menghapus bayangan gelap di sekitar sosok; menerangi wajah korban |
| **10. Lampu meja berkaki lentur (amber)** | `#ffd38a` / `#f09a36` | Kerucut kap + *pool* meja `rx 280, ry 145` | `0.28–0.42` | `#f4b15c` (`1,0–1,8 px`, natural) | Sangat stabil (`0.97–1.02`), drop `2–3 f` saat anomali | Memproyeksikan bayangan pendek mug/buku di atas meja kayu |
| **11. Layar laptop / monitor (cyan)** | `#d8f6fb` / `#5cc2d6` | Pantulan tangan/meja `180–280 px` | `0.18–0.32` | `#cfeef4` (`1,2–2,0 px`, natural) | Kedipan halus sinkron teks/isi layar (`0.92–1.05`) | Menerangi punggung jari, keyboard & dagu; redup bila layar digelapkan |

### 4.2 Transisi Cahaya Sebagai Pencerita & Teknik Bayangan Khusus
- **Kombinasi 3 sumber cahaya kamar modern (Set 14)**: pisahkan fungsi tiap lampu secara disiplin — **bulan biru jendela** mengisi latar navy-indigo dan menjadi ***backlight* halo** di belakang hantu tanpa butuh outline tebal; **lampu meja amber** membuat kantong hangat sempit di area belajar; **layar laptop** memberi cahaya dingin ke tangan & meja. Jaga sudut frame tetap dikunci vignette `#050812` (`opacity 0.85–0.94`) agar perhatian langsung tertuju ke layar dan ruang gelap di belakang kursi.
- **Lentera ditiup/padam**: 1) *flicker* panik `6–8 f` (`0.95 → 0.45 → 0.85 → 0.20`), 2) potong *glow* amber total dalam **`2–4 frame`**, 3) ruangan langsung jatuh ke teal-hitam dingin (`#09100f`–`#182421`), 4) sisakan *rim light* dingin `#7d998f` (`opacity 0.45–0.65`) atau celah pintu.
- **Lampu menyala sendiri / berpindah**: nyalakan bertahap `4–6 f` dengan 1 kedipan awal (seperti bohlam/sumbu tua) disertai bunyi *klik* atau desis api untuk menarik mata penonton ke sudut ruang yang baru saja kosong.
- **Bayangan raksasa di dinding**: proyeksikan duplikat siluet tokoh/entitas di `z=20` dengan `scale(1.35..2.35)` dan `fill="#050606"` `opacity: 0.45–0.62`, sedikit blur (`2–4 px`). Untuk anomali horor, beri *lag* `12–24 frame` (`0,4–0,8 dtk`) atau gerakkan leher/tangan bayangan secara mandiri saat tokoh fisik masih diam bernapas.
- **Siluet di balik jendela / kain**: letakkan entitas di antara latar jendela dan kisi kayu (`opacity 0.78–0.92`, blur `1,5–2,5 px`) sehingga hanya bahu dan kepala yang tampak bergeser perlahan melewati kaca.
- **Cahaya bawah celah pintu**: garis horizontal tipis di dasar pintu (`height: 6–14 px`, `#b7d6ca` + gradien menyebar ke lantai `60–110 px`); potong 2 segmen gelap di garis tersebut selama `15–45 frame` untuk menandakan **dua kaki berdiri diam tepat di luar pintu**.
- ***Blackout* disengaja**: layar jatuh ke `#030404` penuh selama **`0,25–0,70 detik`** (`8–21 frame`, JANGAN melebihi `0,7 dtk`) tepat sebelum klimaks, pergantian lokasi, atau bunyi ketukan.

- **Matriks Offset Rim Light `(dx, dy)` Berdasarkan Posisi Sumber Cahaya** (dipasang ke props `<LimbPart />`):

| Posisi Sumber Cahaya | `dx` (px) | `dy` (px) | Warna Rim | Opasitas Rim | Contoh Adegan |
|---|---|---|---|---|---|
| **Kanan (lentera tangan / pintu kanan)** | `+2.5` | `-0.8` | `#ebd09e` / `#8fb5a7` | `0.90–0.95` | Protagonis menghadap kanan memegang lentera atau pintu di kanan |
| **Kiri (lampu meja / celah kiri)** | `-2.5` | `-0.8` | `#ebd09e` / `#8fb5a7` | `0.90–0.95` | Dialog profil kiri-ke-kanan dengan sumber api di kiri |
| **Atas-tengah (lentera gantung / bulan tinggi)** | `±0.8` | `-2.6` | `#ebd09e` / `#9db8bd` | `0.78–0.88` | Dapur gedek berlampu gantung atau eksterior bawah bulan |
| **Depan-bawah (lilin sumur / bara tungku)** | `±2.0` | `+2.0` | `#ebd09e` | `0.80–0.90` | Menunduk di tepi sumur berlilin atau dekat tungku dapur |
| **Depan-dekat (inversi hantu putih)** | `±2.8` | `-0.5` | `#c8e3dc` | `0.95` | Reaksi profil tokoh saat sosok putih naik tepat di depannya |
| **Sangat gelap (lentera padam)** | `±1.8` | `-1.0` | `#7d998f` | `0.45–0.65` | Sisa cahaya dingin sesudah api padam total |

```tsx
{/* Flicker Lentera Deterministik + Transisi Padam 3 Frame + Bayangan Raksasa Dinding */}
export const lanternState = (frame: number, seed = 0, outStartF?: number) => {
  const f = frame + seed * 17;
  let power = 1;
  if (outStartF !== undefined) {
    const dt = frame - outStartF;
    if (dt >= -6 && dt < 0) power = dt % 2 === 0 ? 0.55 : 0.92; // flicker panik 6 f
    else if (dt >= 0 && dt < 3) power = 1 - dt / 3;             // padam total dalam 3 frame
    else if (dt >= 3) power = 0;
  }
  return {
    power,
    swingDeg: Math.sin(f * 0.055) * 4.2 + Math.sin(f * 0.021) * 1.4,
    flicker: (0.91 + 0.06 * Math.sin(f * 0.27) + 0.04 * Math.sin(f * 0.71)) * power,
    haloScale: 1 + 0.055 * Math.sin(f * 0.08),
  };
};

export const LanternHaloAndSpill: React.FC<{
  x: number; y: number; groundY: number; frame: number; outStartF?: number;
}> = ({ x, y, groundY, frame, outStartF }) => {
  const { flicker, haloScale, power } = lanternState(frame, 1, outStartF);
  if (power <= 0.01) return null;
  return (
    <g style={{ mixBlendMode: "screen" }}>
      <defs>
        <radialGradient id="lanHalo">
          <stop offset="0%" stopColor="#f6c471" stopOpacity={0.55 * flicker} />
          <stop offset="45%" stopColor="#e59238" stopOpacity={0.26 * flicker} />
          <stop offset="100%" stopColor="#b8641d" stopOpacity={0} />
        </radialGradient>
      </defs>
      <circle cx={x} cy={y} r={290 * haloScale} fill="url(#lanHalo)" />
      <ellipse cx={x} cy={groundY} rx={260 * haloScale} ry={56} fill="#c97a2b" opacity={0.24 * flicker} />
    </g>
  );
};

export const WallGiantShadow: React.FC<{ d: string; frame: number; x: number; y: number; scale?: number }> = ({
  d, frame, x, y, scale = 1.65,
}) => {
  const lagHeadDeg = Math.sin((frame - 20) * 0.045) * 11; // tertinggal 0,67 dtk dari tokoh asli
  const swayX = Math.sin(frame * 0.055) * 18;             // bergeser berlawanan ayunan lentera
  return (
    <g transform={`translate(${x + swayX}, ${y}) scale(${scale}) rotate(${lagHeadDeg * 0.35})`}
       opacity={0.52} style={{ filter: "blur(3px)" }}>
      <path d={d} fill="#050606" />
    </g>
  );
};
```

---

## 5. Katalog Shot Diperluas (26 Shot Produksi)

Pilih **8–14 shot** untuk episode 60–90 detik (atau **22–36 shot** untuk 3–6 menit). Setiap shot di bawah sudah memenuhi syarat **3 lapis gerak bersamaan**.

| # | Nama Shot | Komposisi & Framing | Lapis 1: Gerak Tokoh | Lapis 2: Gerak Kamera | Lapis 3: Lingkungan & Cahaya | Kapan Dipakai | Durasi Khas |
|---|---|---|---|---|---|---|---|
| 1 | **Establishing kampung malam** | Wide, bulan `y=18%`, atap genteng & jalan | Siluet jauh berjalan pelan / jendela redup | *Push-in* `5%` + *micro-sway* | Kabut `10 px/dtk`, pucuk kelapa goyang, halo bulan | Pembuka episode + judul besar serif | `4,5–6,5 dtk` |
| 2 | **Profil-ke-profil interior** | Medium 2-shot hadap-hadapan (wayang) | Napas, kepala menoleh, tangan menunjuk/pegang lentera | *Push-in* `4–6%` + *sway* tipis | Lentera ayun + *flicker*, bayangan dinding bergoyang | Dialog aturan, peringatan tetua | `5,0–9,0 dtk` |
| 3 | **Close-up pintu berpalang Z** | Tight pada daun pintu & celah `#8fb5a7` | Bayangan kaki melintas di celah / tangan mendekati palang | *Push-in* lambat `6–8%` | Pintu berderit `2°→5°`, celah cahaya melebar, debu | Motif berulang pengingat bahaya | `3,0–5,0 dtk` |
| 4 | **Celah bawah pintu (kaki)** | Low-angle menyusur lantai ke bawah pintu | 2 bayangan kaki berhenti mendadak memutus cahaya | *Dolly-in* rendah `6%` | Garis cahaya `#b7d6ca` berkedip terpotong, debu lantai | Tanda ada yang berdiri di luar kamar | `2,8–4,5 dtk` |
| 5 | **Lentera ditiup padam** | Medium close-up tokoh + lentera di depan dada | Bahu tersentak, kepala menoleh patah saat gelap | *Pull-out* `4%` atau *push-in* rapat | *Flicker* cepat → padam `3 f` → teal-hitam dingin | Titik balik menuju puncak horor | `3,0–4,5 dtk` |
| 6 | **Jalan kampung berlentera** | Medium-wide profil berjalan horizontal | *Walk cycle* berengsel + rambut/sarung ayun | *Pan parallax* mengikuti langkah | Lentera pendulum + genangan cahaya tanah + kabut | Perpindahan dari rumah ke lokasi mistis | `4,5–7,5 dtk` |
| 7 | **Dapur gedek dua lapis** | Medium datar di depan anyaman belah ketupat | Menyiapkan kendi / berhenti mendengar suara | *Push-in* `4%` + *sway* | Wajan gantung ayun `±1,5°`, bara tungku & gedek bernapas | Setup suasana "aman semu" hangat | `4,5–7,0 dtk` |
| 8 | **Naik tangga kayu** | Diagonal 3/4 dari bawah ke atas | Melangkah naik satu-satu bertumpu berat | *Tilt* naik `80–130 px` + *push-in* `4%` | Debu jatuh dari loteng, bayangan memanjang di dinding | Investigasi lantai atas / sumber bunyi | `4,0–6,5 dtk` |
| 9 | **Low-angle bawah tangga** | Kamera menengadah ke celah anak tangga | Sosok/kaki berdiri diam di puncak tangga | *Tilt* lambat `40 px` + *push-in* `5%` | Cahaya dingin loteng menembus celah papan | Momen menyadari ada yang mengawasi | `3,0–4,5 dtk` |
| 10 | **Bayangan raksasa dinding** | Medium samping: tokoh kecil, bayangan `1,8×` | Tokoh bernapas tegang; bayangan menoleh/mengangkat tangan sendiri | *Push-in* `5%` ke arah bayangan | *Flicker* lentera membuat tepi bayangan bergetar | Anomali psikologis sebelum penampakan | `3,5–5,5 dtk` |
| 11 | **Over-the-shoulder mengintip** | Bahu tokoh di FG (`blur 3 px`), celah pintu di MG | Kepala tokoh menjulur `6 px` perlahan | *Rack-focus* semu FG→MG + *push-in* `5%` | Ruang luar berkabut, siluet jauh melintas | Rasa penasaran melanggar aturan | `3,5–5,5 dtk` |
| 12 | **Siluet di balik jendela** | Medium dari dalam ruang menghadap jendela | Sosok tinggi bergeser lambat di luar kaca | *Push-in* `6%` | Tirai berkibar, cahaya bulan/petir menyorot siluet | Kehadiran pengintai dari luar rumah | `3,0–5,0 dtk` |
| 13 | **POV menyorot senter lorong** | Perspektif 1 titik, kerucut cahaya dari bawah-tengah | Tangan menyapu senter kiri→kanan→ujung lorong | *Dolly-in* pelan `7%` + *handheld sway* | Partikel debu di berkas, pintu ujung terbuka sedikit | Eksplorasi lorong kayu / sekolah kosong | `4,5–7,0 dtk` |
| 14 | **Set sumur tua (3/4 samping)** | Medium-wide sumur beratap pelana & tokoh | Melangkah mendekat lalu menunduk ke bibir sumur | *Push-in* `5%` + *tilt* tipis turun | Lilin berkedip rapuh, tali katrol ayun `±3°`, kabut | Tiba di pusat misteri kampung | `4,0–6,0 dtk` |
| 15 | **Top-down mulut sumur** | Tegak lurus ke lingkaran bata & air `#040708` | Kain putih / wajah samar / tangan naik perlahan | *Push-in* `7%` + rotasi *sway* `0,25°` | 3 cincin riak pucat terus melebar | Klimaks penemuan di dalam sumur | `3,5–5,5 dtk` |
| 16 | **Penampakan Inversi Hantu** | Medium-wide / low-angle sosok putih bercahaya | Naik melayang `24 px/dtk`, lengan terulur, rambut hitam goyang | *Tilt* naik + *push-in* `6–8%` | *Glow* `#b8d8d0` berdenyut menerangi wajah korban + kabut | Puncak teror / pengungkapan penuh | `3,5–5,5 dtk` |
| 17 | **Refleksi cermin / permukaan air** | Split komposisi: tokoh & bayangannya di cermin | Tokoh menunduk; refleksi di cermin tetap menatap/tersenyum kontur | *Push-in* rapat `6%` ke kaca | Lampu kamar berkedip `3 f`, kabut halus di tepi cermin | Twist identitas atau kerasukan | `3,5–5,0 dtk` |
| 18 | **Extreme close-up tangan/grendel** | Tight pada jari siluet menyentuh grendel/benda | Jari gemetar mikro `±1,5 px` lalu menggeser palang | *Push-in* `4%` + *micro-sway* | *Rim light* kuat di kontur jari, debu tipis | Ketegangan keputusan fatal | `2,2–3,5 dtk` |
| 19 | **Jembatan bambu berkabut** | Wide profil tokoh kecil di tengah jembatan | Jalan hati-hati berengsel memegang pegangan | *Pan parallax* lambat + *push-in* `4%` | Kabut tebal menyapu sungai, ilalang goyang | Perjalanan menuju desa/kuburan | `4,5–6,5 dtk` |
| 20 | **Koridor / kelas sekolah kosong** | Wide deret bangku + 1 sosok duduk di baris belakang | Baris depan kosong; satu kepala di baris akhir menoleh patah | *Dolly-in* `7%` menyusuri lorong bangku | Cahaya bulan lewat jendela, tirai berkibar, jam berdetak | Cerita horor sekolah / hitungan bangku | `4,5–6,5 dtk` |
| 21 | **Warung malam / musholla sepi** | Medium-wide 1 lampu bohlam redup di tengah gelap | Pemilik/tokoh duduk bernapas; sosok lewat di batas cahaya | *Pull-out* lambat `5%` (rasa terisolasi) | Bohlam ayun `±3°`, serangga kecil, terpal/tirai berkibar | Setup dialog malam / saksi warga | `4,5–7,0 dtk` |
| 22 | **Reaksi profil dingin & cliffhanger** | Close-up profil tokoh di 1/3 kiri atau kanan | Dada bernapas cepat mikro, kepala menoleh patah ke ancaman | *Push-in* rapat `7–9%` (tanpa berhenti) | *Rim light* dingin/glow hantu bergetar di profil + napas kabut | Penutup cliffhanger menuju loop | `2,5–4,0 dtk` |
| 23 | **Over-shoulder mengetik di laptop** | Bahu & ponytail di FG (`blur 1,5–2,5 px`), layar laptop + lampu meja di MG | Jari mengetik ritmis, bahu bernapas, kepala menunduk sedikit bergeser | *Push-in* lambat `4–6%` + *micro-sway* | Teks/kursor muncul di layar, pantulan layar berkedip halus, uap mug & jam dinding | Membangun aktivitas begadang & prompt/tampilan awal | `3,5–6,0 dtk` |
| 24 | **Top-down keyboard & tepi layar** | Sudut tinggi `55°–75°` ke kedua tangan, keyboard, tepi layar, mug & buku | Jari mengetik lalu berhenti mendadak / tangan terangkat kaget (`4–6 f`) | *Dolly-in* `5%` + *tilt* tipis ke layar | Pantulan cyan layar berubah di punggung tangan, *pool* amber lampu meja | Sinkronisasi ketikan–teks–VO & momen layar merespons aneh | `2,5–4,5 dtk` |
| 25 | **Zoom layar rekursif (Droste)** | Layar laptop memenuhi frame menembus miniatur kamar identik bersarang (2–3 lapis) | Tokoh miniatur bergeser; siluet hantu di belakang layar membesar bertahap | *Scale* eksponensial mulus `1.0× → 3.4×` | Bezel layar meluncur keluar tepi, cahaya layar & bulan miniatur berdenyut sinkron | Eskalasi meta "ruangan di layar adalah kamar ini sendiri" | `3,0–5,5 dtk` |
| 26 | **Wide akhir berdampingan (hantu nyata)** | Wide belakang/3-perempat kamar: tokoh di meja & hantu rambut panjang sudah di samping/belakang kursi | Tokoh menoleh patah / membeku bernapas cepat; hantu melayang mikro, rambut ayun & jari cakar terangkat pelan | *Pull-out* lambat `5%` atau *push-in* `6%` + *sway* | *Backlight* bulan jendela membentuk halo belakang hantu, tirai goyang, lampu meja bergetar tipis | Reveal puncak dunia nyata via komposisi (tanpa jumpscare flash) + jembatan loop | `3,5–5,5 dtk` |

---

## 6. Bahasa Kamera, Komposisi Vertikal & Safe Area

### 6.1 Tabel 8 Gerak Kamera Wajib (Larangan Frame Terkunci `0%`)
Setiap shot (di luar *blackout* `≤0,7 dtk`) wajib memakai minimal satu gerak utama + *micro-sway* tipis.

| Gerak Kamera | Rentang Nilai (`1080×1920`) | Durasi Khas | Kurva Easing | Efek Psikologis |
|---|---|---|---|---|
| **Dolly In / Push-In** | `scale 1.00 → 1.04..1.09` | Sepanjang shot (`3–8 dtk`) | Linear / *ease-in* tipis | Tekanan merayap, menutup ruang napas penonton |
| **Dolly Out / Pull-Out** | `scale 1.08 → 1.00` | `4–7 dtk` | *Ease-out* lembut | Mengungkap ancaman di sekeliling / rasa terisolasi |
| **Pan Parallax Berlapis** | Geser X `80–260 px` (`BG 0,3×`, `MG 1,0×`, `FG 1,35×`) | `4–8 dtk` | Linear / *ease-in-out* | Mengikuti langkah tokoh atau menyapu ruang gelap |
| **Tilt Vertikal** | Geser Y `45–150 px` | `3–6 dtk` | *Ease-in-out* kubik | Mengikuti tangga, menunduk ke sumur, atau sosok tinggi naik |
| **Orbit Tipis (2.5D)** | Geser X berlawanan: BG `+22 px`, FG `-38 px` + `scale +3%` | `4–6 dtk` | Sinusoidal lambat | Kedalaman ruang dramatis di sekitar tokoh yang terpojok |
| **Handheld Micro-Sway** | `X ±2–5 px`, `Y ±2–4 px`, `rot ±0,15°–0,35°` | Kontinu (2 sinus periode `4,2` & `6,8 dtk`) | Non-harmonik halus | Menghilangkan kesan kaku digital tanpa membuat pusing |
| **Whip Pan (Transisi)** | Geser X `320–540 px` + *blur* horizontal `12–18 px` | `6–10 frame` (`0,20–0,33 dtk`) | *Ease-in-out* tajam | Pindah sudut pandang cepat mengikuti suara tiba-tiba |
| **Push-In Jumpscare** | `scale 1.00 → 1.16..1.24` + getar `±6 px` | `5–9 frame` (`0,17–0,30 dtk`) | Eksponensial (`t^3`) lalu tahan bergerak | Kejutan puncak penampakan / kepala menoleh patah |

### 6.2 Rack-Focus Semu, Framing Sepertiga, Sumbu Pandang & Safe Area UI
- **Rack-focus semu antarlapisan**: geser fokus perhatian tanpa kamera 3D dengan menganimasikan `filter: blur(...)` dan kontras antar lapis selama `0,6–1,2 dtk`: saat fokus di tokoh (`MG blur 0 px`, `FG blur 4 px`, `BG blur 2,5 px`), lalu saat entitas muncul di pintu belakang (`MG blur 3,5 px`, `BG blur 0 px`, tingkatkan kontras BG `+8%`).
- **Framing sepertiga vertikal (`1080×1920`)**:
  - **Zona Atas (`y = 0%–24%` / `0–460 px`)**: header seri persisten (`4–6%`, khusus Varian A/B; kosong bersih pada Varian C), bulan, plafon/balok kayu, ruang kosong menekan.
  - **Zona Aksi Inti (`y = 24%–72%` / `460–1380 px`)**: profil kepala tokoh di sekitar garis sepertiga atas-tengah (`y = 32%–48%`), lentera/properti utama (`y = 45%–62%`), garis lantai (`y = 66%–72%`).
  - **Zona Bawah (`y = 72%–100%` / `1380–1920 px`)**: gradasi gelap bawah, subtitle (`78%–85%` untuk A/B; `78%–88%` untuk C), ruang napas aman UI platform.
- **Safe Area UI Platform Vertikal (TikTok / Reels / Shorts pada `1080×1920`)**:
  - **Margin Atas aman**: hindari konten penting di `y < 140 px` (`7,3%`) — khusus header seri Varian A/B boleh berada tipis di `y = 78–115 px` (`4%–6%`, rata tengah agar aman dari ikon pojok); pada Varian C biarkan zona ini 100% kosong.
  - **Margin Bawah aman**: hindari teks di `y > 1650 px` (`86%`) untuk Varian A/B (tempatkan di **`y = 1495–1635 px` / `78%–85%`**). Khusus Varian C tanpa kotak, rentang resminya **`y = 1498–1690 px` (`78%–88%`)**, dengan rekomendasi aman `80%–86%` bila caption platform padat.
  - **Margin Kanan aman**: kolom ikon *like/comment/share* menutup **`x > 910 px`** (`150–170 px` kanan, pada `y = 850–1680 px`). Jaga lebar subtitle maksimal **`≤820–860 px`** (`76%–80%`, rata tengah `x = 110..970 px`, atau geser sedikit kiri `maxWidth: 780 px` jika teks panjang) dan jangan meletakkan wajah/petunjuk vital di pojok kanan bawah.
  - **Margin Kiri aman**: minimal **`60–80 px`** (`6%–7%`).
- **Aturan Sumbu Pandang Profil (180-Degree Rule Wayang)**: dalam dialog profil-ke-profil, jika Tokoh A menghadap **kanan** dan Tokoh B menghadap **kiri**, pertahankan arah hadap yang sama saat *cut* ke *close-up* masing-masing. Untuk perjalanan di eksterior, pertahankan arah jalan konsisten (mis. selalu kiri → kanan menuju sumur) kecuali ada shot transisi berbalik arah.
- **Transisi Bergerak & *Loop* Mulus**: utamakan (1) *whip pan* `6–10 f`, (2) *fade through black* `0,25–0,60 dtk` (`8–18 f`, puncak gelap `≤0,5 dtk`), (3) **cahaya padam** `3–6 f` → buka dari sumber cahaya baru, (4) **tokoh melewati kusen/tiang FG** (*wipe* organik), atau (5) **zoom masuk layar** (*screen-zoom* menembus bezel laptop pada pola meta modern). Gunakan *hard cut* bersih antar-sudut (wide ↔ OTS ↔ top-down) untuk ritme modern yang lebih sering berganti sudut, atau untuk kejut audio/reveal komposisi. Untuk *loop* mulus, tahan ketegangan `1,2–2,2 dtk` terakhir dengan kamera tetap bergerak, lalu *crossfade* `6–12 f` atau *cut* ritmis menyambung langsung ke frame/kalimat hook awal.

```text
PETA SAFE AREA & FRAMING VERTIKAL (1080 x 1920 px)
┌─────────────────────────────────────────────────┐ y = 0 px (0%)
│          [ HEADER SERI: y = 80..115 px ]        │ 4,2%–6,0% (rata tengah)
├─────────────────────────────────────────────────┤ y = 140 px (7,3% — batas UI atas)
│   Zona Langit / Plafon / Judul Pembuka (22-34%) │
│   & Teks Hitungan / Bisikan (26-40%)            │
├────────────────────────────────────────┬────────┤ y = 460 px (24%)
│                                        │ IKON   │
│   ZONA AKSI INTI (Profil Tokoh,        │ KANAN  │ x > 910 px (150-170 px kanan)
│   Lentera, Pintu, Sumur, Entitas)      │ UI     │ JANGAN taruh wajah/teks vital
│   Garis Lantai: y = 1270..1380 px      │        │
├────────────────────────────────────────┤        │ y = 1495 px (78%)
│   [ SUBTITLE: y=1495..1635, w<=820px ] │        │ 78%–85% (A/B) / 78%–88% (C), tanpa kotak
├────────────────────────────────────────┴────────┤ y = 1650 px (86% — batas UI bawah)
│   ZONA CAPTION / NAMA AKUN PLATFORM (18-22%)    │
└─────────────────────────────────────────────────┘ y = 1920 px (100%)
```

```tsx
{/* CameraRig Parallax Multi-Lapis + Rack-Focus Semu (blur antar-lapisan) */}
export const ParallaxLayer: React.FC<{
  camX: number; camY: number; scale: number; rotDeg: number;
  factor: number; blurPx?: number; children: React.ReactNode;
}> = ({ camX, camY, scale, rotDeg, factor, blurPx = 0, children }) => (
  <g
    transform={`translate(540,960) scale(${1 + (scale - 1) * Math.max(0.6, factor)}) rotate(${rotDeg}) translate(${-540 - camX * factor},${-960 - camY * factor})`}
    style={blurPx > 0.1 ? { filter: `blur(${blurPx.toFixed(1)}px)` } : undefined}
  >
    {children}
  </g>
);
```

### 6.3 Teknik Layar-Sebagai-Portal (Mirror Set, Zoom Rekursif Droste, UI Generik & Hantu Bocor)
Khusus kisah horor modern/meta di Set 14, layar laptop berfungsi sebagai **portal visual** yang mencerminkan ruang nyata lalu menembus ke dalam dirinya sendiri tanpa efek *glitch* murahan atau *jumpscare flash*.

1. **Mirror Set (Isi Layar Meniru Ruangan Nyata)**:
   - Render ulang komponen kamar yang sama persis (`<SetModernRoom />` berbasis *Prop Sheet Lock* Bab 3.1) di dalam `<clipPath>` persegi layar laptop (`aspect 16:10`, mis. `360×225 px` pada OTS atau `720×450 px` saat close-up layar).
   - Tambahkan *tint* kaca/layar cyan tipis (`#5cc2d6`, `opacity 0.08–0.12`) + garis *scanline* amat halus (`opacity 0.03–0.05`) agar mata penonton langsung membedakan "di dalam layar" vs "dunia nyata", namun langsung mengenali posisi jendela, bulan, lampu meja, dan siluet punggung tokoh yang identik.
2. **Zoom Rekursif Droste (Video-di-Dalam-Video) di Remotion/SVG**:
   - **Skala eksponensial (WAJIB, bukan linear)**: gunakan `scale = Math.pow(zoomRatio, p)` (dengan `zoomRatio` = rasio lebar kanvas terhadap lebar layar inner, biasanya `3.0–3.8×`, dan `p ∈ [0, 1]` memakai *easing* `cubic-bezier(0.32, 0, 0.25, 1)` selama **`2,2–3,8 dtk`** / `66–114 f`). Skala linear akan terasa cepat di awal lalu melambat janggal di akhir; skala eksponensial menjaga kecepatan persepsi menembus layar tetap stabil.
   - **Tingkat rekursi aman**: render hanya **`2–3 tingkat` aktif sekaligus** (`depth = 0, 1, 2`). Lapisan di bawah `depth = 2` ukurannya sudah `<8 px` sehingga memicu *aliasing* dan membebani DOM SVG tanpa manfaat visual. Saat `p` mencapai `1.0`, lakukan *handoff* mulus (atau *modulo wrap*) sehingga layar `depth = 1` kini menjadi `depth = 0`.
   - **Menjaga keterbacaan**: kunci *anchor* zoom tepat di titik pusat layar `(screenCx, screenCy)`, pudarkan overlay UI chat (`opacity 1 → 0`) begitu `scale > 1.55×` agar teks UI tidak raksasa mengaburkan siluet, dan perbesar skala hantu sedikit demi sedikit di tiap lapisan dalam (`0.38× → 0.68× → 1.00×`).
3. **4 Tahapan Reveal Hantu Bocor ke Dunia Nyata (Tanpa Glitch / Flash)**:
   - *Tahap 1 — Ruangan identik*: layar menampilkan kamar yang sama persis dari sudut belakang tokoh (termasuk jam `02:00` dan lampu amber).
   - *Tahap 2 — Sosok muncul di layar*: siluet **hantu rambut menjuntai** muncul berdiri di belakang kursi *hanya di dalam layar*, terbaca dari *backlight* bulan miniatur.
   - *Tahap 3 — Membesar via cut / Droste*: setiap pergantian sudut atau lapisan zoom, sosok di layar melangkah/membesar mendekati punggung tokoh; saat tokoh berhenti mengetik atau layar diredupkan, kamar nyata masih tampak sepi sesaat.
   - *Tahap 4 — Bocor ke dunia nyata*: lakukan *cut* tenang ke **Shot 26 (wide akhir berdampingan)** — hantu kini berdiri utuh di samping/belakang kursi di dunia nyata, terungkap murni lewat **komposisi & *backlight* bulan jendela** (nol *flash* putih, nol *glitch* berat, nol partikel mencolok).
4. **UI Chat / Prompt Generik (TANPA Merek / Logo AI)**:
   - Bangun antarmuka bersih netral: panel gelap `#0b1220`, batas `#26384d` (`1,5 px`), gelembung pengguna rata kanan `#1b2d42`, panel hasil/pratinjau kiri `#121e30`, *input bar* bawah membulat (`rx 12`), teks sans/monospace `#d8e9f0` (`18–22 px` pada skala layar penuh), kursor vertikal berkedip deterministik (`Math.floor(frame / 15) % 2 === 0`), tombol kirim panah polos.
   - **Larangan keras UI**: nol logo, nol nama merek/model AI, nol warna khas produk komersial, nol bilah alamat URL atau ikon platform apa pun.
5. **Aturan Sinkron Ketikan – Teks – VO**:
   - Hitung jumlah karakter tampil dengan `visibleChars = Math.floor(clamp01((frame - typeStartF) / typeDurF) * promptText.length)` pada laju **`14–22 karakter/dtk`** (`1,4–2,1 f`/karakter) agar selaras tepat dengan frasa yang dibacakan VO.
   - Sinkronkan SFX ketikan lembut hanya selama `visibleChars` bertambah dan hentikan tepat di frame karakter terakhir, diikuti jeda **`6–10 frame`** sebelum tombol kirim ditekan (*klik*) dan isi layar berubah ke *mirror set*.

```tsx
{/* Zoom Rekursif Droste (2-3 Lapis Aman, Skala Eksponensial) + UI Chat Generik Tanpa Merek */}
export const DrostePortalZoom: React.FC<{
  frame: number; startF: number; durF: number; screenRect: { x: number; y: number; w: number; h: number };
  renderRoom: (depth: number, ghostScale: number) => React.ReactNode;
}> = ({ frame, startF, durF, screenRect, renderRoom }) => {
  const t = Math.max(0, Math.min(1, (frame - startF) / Math.max(1, durF)));
  const eased = t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;
  const zoomRatio = 1080 / screenRect.w; // mis. 1080 / 320 = 3.375x
  const scale = Math.pow(zoomRatio, eased);
  const cx = screenRect.x + screenRect.w / 2;
  const cy = screenRect.y + screenRect.h / 2;
  const renderLevel = (depth: number): React.ReactNode => (
    <g>
      {renderRoom(depth, 0.35 + depth * 0.32)}
      {depth < 2 && (
        <g clipPath={`url(#screenClip-${depth})`}>
          <defs><clipPath id={`screenClip-${depth}`}><rect {...screenRect} rx={6} /></clipPath></defs>
          <g transform={`translate(${screenRect.x},${screenRect.y}) scale(${screenRect.w / 1080},${screenRect.h / 1920})`}>
            {renderLevel(depth + 1)}
          </g>
          <rect {...screenRect} fill="#5cc2d6" opacity={0.1} />
        </g>
      )}
    </g>
  );
  return (
    <g transform={`translate(${540 - cx * scale}, ${960 - cy * scale}) scale(${scale})`}>
      {renderLevel(0)}
    </g>
  );
};

export const GenericPromptBar: React.FC<{ frame: number; startF: number; durF: number; text: string }> = ({
  frame, startF, durF, text,
}) => {
  const n = Math.floor(Math.max(0, Math.min(1, (frame - startF) / Math.max(1, durF))) * text.length);
  const cursorOn = Math.floor(frame / 15) % 2 === 0;
  return (
    <g>
      <rect x={40} y={330} width={640} height={68} rx={12} fill="#0b1220" stroke="#26384d" strokeWidth={1.5} />
      <text x={62} y={371} fill="#d8e9f0" fontSize={20} fontFamily="'JetBrains Mono', sans-serif">
        {text.slice(0, n)}{cursorOn ? "|" : ""}
      </text>
      <circle cx={648} cy={364} r={18} fill="#1b2d42" />
      <path d="M642,364 H654 M649,359 L654,364 L649,369" stroke="#8de4f2" strokeWidth={2} fill="none" />
    </g>
  );
};
```

---

## 7. Efek, Atmosfer & Post-Processing Ringan

Semua efek wajib **deterministik berbasis `frame`** (dilarang `Math.random()` langsung di render) dan mematuhi anggaran performa agar render tetap cepat.

| # | Efek / Atmosfer | Warna Hex & Opasitas | Kecepatan / Periode | Batas Elemen | Catatan Implementasi (SVG/CSS/Canvas) |
|---|---|---|---|---|---|
| 1 | **Kabut berlapis (3 lapis)** | `#89a8ab` (`0.06` / `0.10` / `0.15`) | Lapis jauh `5`, tengah `11`, dekat `18 px/dtk` | Maks `3` lapis | Path gelombang lebar `2160 px` di-loop modulo `1080 px` + gradien vertikal |
| 2 | **Debu di berkas cahaya** | `#ebd09e` (hangat) / `#b7d6ca` (dingin), `0.06–0.14` | Melayang miring `4–10 px/dtk` + sinus X | Maks `25–35` titik | `<circle r="1.5..3.2">` dibatasi *clipPath* kerucut lentera/senter/celah pintu |
| 3 | **Hujan atap / jendela** | `#9db8bd`, `0.14–0.28` | Jatuh miring `12°`, `650–900 px/dtk` | Maks `40` garis | Garis panjang `28–55 px` (`strokeWidth 1.2`) + tetes air meluncur pelan di kaca |
| 4 | **Riak air (sumur / genangan)** | `#8fb5a7` / `#d7ebe3`, `0.34 → 0` | Periode `2,5 dtk` (`75 f`), offset fase `25 f` | `2–4` cincin | Lingkaran/elips membesar linear, `strokeWidth 2.2 → 0.8` |
| 5 | **Asap dupa / kemenyan** | `#a8bdb9`, `0.10–0.20` | Naik `22–38 px/dtk`, meliuk sinus `2,8 dtk` | `2–3` pita | Path Cubic Bezier dengan titik kontrol bergeser sinus + `strokeWidth 8–18` |
| 6 | **Kunang-kunang** | `#e8c670`, inti `0.85`, halo `0.22` | Drift pelan `12–22 px/dtk`, kedip `2,4–4,0 dtk` | `4–7` titik | Khusus eksterior kuburan/jembatan/kebun; jangan terlalu terang |
| 7 | **Daun jatuh & daun tepi** | `#050606` (rim `#7d998f` tipis) | Daun tepi goyang `±3°–6°` (`3,5 dtk`); jatuh `35 px/dtk` | `3–5` daun | Daun jatuh berputar lambat + ayun horizontal sinusoidal |
| 8 | **Kain / tirai / kelambu / jimat** | `#0a0e0e` / `#141c1b` (`0.75–0.92`) | Periode `2,2–3,8 dtk`, ayun `±4°–10°` | `1–3` bidang | Pivot di tepi atas; bisa **mendadak berhenti** saat *dead silence* |
| 9 | **Film grain halus** | Monokrom netral, `opacity 0.03–0.05` | Ganti offset X/Y setiap `2 frame` (`15 fps` tekstur) | `1` overlay PNG | Pakai 1 tile PNG noise `512×512` yang digeser koordinatnya (jauh lebih ringan dari `feTurbulence`) |
| 10 | **Vignette berat (wajib)** | `#030404` (`0%` tengah → `92%` sudut) | Bernapas tipis `±2%` saat ketegangan naik | `1` radial gradient | Selalu aktif di `z=70` di semua set |
| 11 | **Chromatic aberration tipis** | Channel R `#ff3b3b` / C `#5ce1e6`, `opacity 0.25` | Geser `±2–5 px` selama `3–6 frame` | Hanya saat kejut | Khusus momen jumpscare / kepala patah / penampakan puncak; dilarang permanen |
| 12 | **Glitch halus / distorsi dingin** | Slice horizontal `2–4` strip, geser `±6–14 px` | Durasi `2–4 frame` (`0,07–0,13 dtk`) | `1–2×` per episode | Khusus anomali cermin, foto berubah, atau entitas berpindah posisi |
| 13 | **Napas berkabut dingin** | `#b8d8d0`, `opacity 0.16 → 0` | Embusan `0,9–1,3 dtk` sinkron siklus napas | `1–2` kepulan | Muncul tepat di depan mulut profil saat udara dingin (eksterior / hantu dekat) |
| 14 | **Hitungan & teks bisikan** | Hitungan `#eb943c`/`#c92a2a`; bisikan `#dcd2be` `0.45–0.65` | Hitungan *scale* `0.88 → 1.06` (`10 f`); bisikan drift `8 px/dtk` | `1` angka / `1–2` bisikan | Diletakkan di ruang gelap `y = 24%–40%` tanpa menutupi profil tokoh |

```tsx
{/* Kabut Berlapis Deterministik 3 Lapis (Parallax + Loop Mulus 1080 px) */}
export const LayeredFog: React.FC<{ frame: number; intensity?: number }> = ({ frame, intensity = 1 }) => {
  const layers = [
    { y: 1240, speed: 0.22, opacity: 0.07 * intensity, amp: 24, dir: 1 },
    { y: 1360, speed: 0.42, opacity: 0.11 * intensity, amp: 32, dir: -1 },
    { y: 1490, speed: 0.68, opacity: 0.15 * intensity, amp: 38, dir: 1 },
  ];
  return (
    <g>
      <defs>
        <linearGradient id="fogMistGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stopColor="#89a8ab" stopOpacity={0} />
          <stop offset="45%" stopColor="#89a8ab" stopOpacity={0.85} />
          <stop offset="100%" stopColor="#060c0d" stopOpacity={0} />
        </linearGradient>
      </defs>
      {layers.map((l, idx) => {
        const shift = ((frame * l.speed * l.dir) % 1080 + 1080) % 1080 - 1080;
        const bob = Math.sin(frame * 0.025 + idx * 2) * 8;
        return (
          <g key={idx} transform={`translate(${shift}, ${l.y + bob})`} opacity={l.opacity}>
            <path d={`M0,80 Q270,${80 - l.amp} 540,80 T1080,80 T1620,80 T2160,80 L2160,360 L0,360 Z`}
                  fill="url(#fogMistGrad)" />
          </g>
        );
      })}
    </g>
  );
};

{/* Partikel Debu Deterministik dalam Berkas Cahaya (tanpa Math.random) */}
const hash01 = (n: number) => {
  const s = Math.sin(n * 127.1 + 311.7) * 43758.5453;
  return s - Math.floor(s);
};
export const DustInBeam: React.FC<{ frame: number; count?: number; color?: string }> = ({
  frame, count = 26, color = "#ebd09e",
}) => (
  <g>
    {Array.from({ length: count }, (_, i) => {
      const bx = 180 + hash01(i * 3 + 1) * 720;
      const by = 360 + hash01(i * 3 + 2) * 980;
      const speed = 0.25 + hash01(i * 3 + 3) * 0.45;
      const y = ((by - frame * speed) % 1100 + 1100) % 1100 + 300;
      const x = bx + Math.sin(frame * 0.025 + i * 1.9) * 16;
      const r = 1.4 + hash01(i * 5) * 1.8;
      const op = 0.06 + 0.07 * (0.5 + 0.5 * Math.sin(frame * 0.06 + i * 2.3));
      return <circle key={i} cx={x} cy={y} r={r} fill={color} opacity={op} />;
    })}
  </g>
);

{/* Napas Berkabut Dingin (sinkron siklus napas) & Chromatic Aberration Tipis Saat Jumpscare */}
export const ColdBreathPuff: React.FC<{ frame: number; mouthX: number; mouthY: number; dir: 1 | -1; periodF?: number }> = ({
  frame, mouthX, mouthY, dir, periodF = 110,
}) => {
  const phase = (frame % periodF) / periodF;
  if (phase > 0.36) return null; // embusan aktif selama ~36% siklus (~1,3 dtk)
  const p = phase / 0.36;
  return (
    <ellipse cx={mouthX + dir * (14 + p * 68)} cy={mouthY - p * 20}
             rx={12 + p * 34} ry={8 + p * 18} fill="#b8d8d0"
             opacity={Math.sin(p * Math.PI) * 0.16} style={{ filter: "blur(6px)" }} />
  );
};

export const ChromaticPulseStyle = (frame: number, hitFrame: number, durF = 5): React.CSSProperties => {
  const dt = frame - hitFrame;
  if (dt < 0 || dt >= durF) return {};
  const px = Math.round((1 - dt / durF) * 4.5);
  return { filter: `drop-shadow(${px}px 0 0 rgba(255,59,59,0.28)) drop-shadow(${-px}px 0 0 rgba(92,225,230,0.28))` };
};
```

---

## 8. Hantu, Entitas & Eskalasi Kemunculan

### 8.1 Tabel 8 Varian Wujud Entitas

| # | Varian Wujud | Warna, Outline & Glow | Proporsi / Ciri Khas | Kapan Dipakai | Batas Durasi Layar |
|---|---|---|---|---|---|
| 1 | **Siluet hitam ber-rim dingin** | Isi `#050606`, rim `#7d998f` (`2 px`), tanpa glow kuat | Tinggi `880–1020 px`, bahu sempit, leher miring `22°–38°` | Kehadiran samar di lorong, celah pintu, kejauhan kampung | `2,0–6,0 dtk` |
| 2 | **Inversi hantu putih bercahaya** | Tubuh/gaun `#eff4ef`, rambut `#050606`, glow `#b8d8d0` (`0.22–0.36`) | Sumber cahaya mandiri; gaun panjang menjuntai, lengan terulur | **Khusus penampakan puncak**, naik dari sumur/gelap, cliffhanger | `2,5–5,0 dtk` (jangan diobral di awal) |
| 3 | **Bayangan tanpa tubuh fisik** | `#050606`, `opacity 0.50–0.68`, blur `2–4 px` | Merayap di dinding/lantai tanpa ada orang di depan sumber cahaya | Awal eskalasi, di tangga/kamar/dapur gedek | `2,5–4,5 dtk` |
| 4 | **Sepasang mata di gelap** | `#d7ebe3` (dingin) atau `#ebd09e` (samar), `6–10 px`, halo `18 px` (`0.25`) | Jarak antar-mata `22–30 px`, kedip sangat jarang (`3 f` tiap `4 dtk`) | Celah loteng, balik lemari, semak kuburan, kolong ranjang | `1,8–3,5 dtk` |
| 5 | **Tangan / lengan panjang** | `#050606` + rim `#8fb5a7` (atau `#eff4ef` saat inversi) | Jari panjang kurus melengkung, merayap keluar pelan `25 px/dtk` | Celah pintu, bibir sumur, tepi ranjang, bahu tokoh | `1,5–3,5 dtk` |
| 6 | **Sosok di cermin** | Sedikit desaturasi + lapisan kaca `#8fb5a7` (`opacity 0.08`) | Tidak sinkron dengan tokoh fisik (kepala tetap menatap/tangan terangkat) | Kamar tidur, koridor, adegan cuci muka/menoleh | `2,5–4,5 dtk` |
| 7 | **Sosok di foto / lukisan** | Bingkai kayu tua di dinding BG; siluet dalam foto `#0a0f0e` | Di shot pertama menghadap depan; di shot berikutnya menoleh/kosong | Ruang tamu rumah kayu, sekolah kosong, rumah tua | `1,5–3,0 dtk` per kemunculan |
| 8 | **Hantu rambut menjuntai + jari cakar (backlight)** | Isi `#050606` flat, rim natural tipis `#8ad4e0`/`#cfeef4` (`0,8–1,5 px`, `0.30–0.55`), terbaca via ***backlight* bulan** `#7fd1de`/`#ece8d5` | Tinggi `920–1080 px` (`1,35–1,55×` tokoh), rambut lurus sangat panjang menyatu gaun hampir ke lantai, lengan kurus (`14–18 px`), jari cakar (`38–52 px`) | Set kamar modern / meta layar; muncul bertahap dari layar ke dunia nyata | `2,5–6,0 dtk` |

### 8.2 Tangga Eskalasi 4 Tahap, Aturan Gerak, Bayangan & Suara Entitas
- **Tangga eskalasi wajib (jangan langsung loncat ke tahap 4 di detik ke-10)**:
  1. **Tahap 1 — Jejak indikasi (0–30% cerita)**: hanya suara (ketukan, katrol, langkah) atau reaksi cahaya (lilin berkedip, tirai berhenti berkibar).
  2. **Tahap 2 — Samar / periferal (30–60%)**: bayangan tanpa tubuh, kaki di bawah celah pintu, mata di gelap, atau siluet kabur di jendela.
  3. **Tahap 3 — Terbaca jelas / anomali (60–82%)**: siluet hitam ber-rim dingin muncul di kedalaman, refleksi cermin tak sinkron, atau lentera ditiup padam.
  4. **Tahap 4 — Penampakan puncak (82–100%)**: **inversi hantu putih bercahaya** naik perlahan, entitas berpindah dekat dalam 1 kedipan gelap, ATAU (khusus pola modern/meta) **Varian 8 (hantu rambut menjuntai)** terungkap tenang berdiri di dunia nyata lewat komposisi & *backlight* bulan tanpa *jumpscare flash*.
- **Aturan gerak entitas (membedakannya dari manusia)**:
  - **Melayang tanpa langkah**: naik vertikal `18–40 px/dtk` atau meluncur horizontal tanpa *walk cycle* manusia, ditambah *hover* sinusoidal `±6–12 px` (`3,0–4,2 dtk`) dan ayunan rambut/gaun tertinggal `0,4–0,6 dtk`.
  - **Berkedip posisi (*step-blink*)**: saat lampu *flicker* drop `2–3 frame`, geser posisi entitas maju `120–240 px` (skala membesar `1.0× → 1.35×`) tanpa animasi jalan di antaranya — menimbulkan rasa tak masuk akal.
  - **Kaki tidak menyentuh tanah**: pada shot lebar, ujung gaun/kaki entitas mengambang `20–55 px` di atas garis lantai (`y = 66%–72%`).
- **Aturan bayangan & suara entitas**:
  - Entitas **Varian 1 (hitam)** dapat melempar bayangan dinding yang terlalu panjang atau berlawanan arah cahaya. Entitas **Varian 2 (inversi putih)** **tidak melempar bayangan gelap** — ia menjadi sumber cahaya dingin yang membalik arah *rim light* pada wajah manusia dan tepi sumur menjadi `#c8e3dc`.
  - **Suara entitas**: gunakan (1) bisikan dekat stereo *panning* kiri↔kanan lembut (`-18 dB` di bawah VO, *high-pass* `250 Hz`, *reverb* ruangan kayu/sumur), (2) hitungan berjarak ritmis makin dekat, atau (3) **meniru suara tokoh lain** dengan *pitch* turun `1–2 semitone` dan sedikit *reverb* dingin — dilarang efek monster kartun/teriakan *clipping*.

```tsx
{/* Inversi Hantu Putih Bercahaya: self-lit glow berdenyut + rambut hitam bergoyang */}
export const InvertedGhost: React.FC<{
  frame: number; x: number; baseY: number; risePxPerSec?: number; bodyPath: string; hairPath: string;
}> = ({ frame, x, baseY, risePxPerSec = 26, bodyPath, hairPath }) => {
  const riseY = -(frame / 30) * risePxPerSec;
  const hoverY = Math.sin(frame * 0.055) * 9;
  const glowPulse = 1 + 0.07 * Math.sin(frame * 0.068);
  const hairSway = Math.sin((frame - 12) * 0.05) * 5.5;
  return (
    <g transform={`translate(${x}, ${baseY + riseY + hoverY})`}>
      <defs>
        <radialGradient id="invGhostGlow" cx="50%" cy="48%" r="50%">
          <stop offset="0%" stopColor="#d7ebe3" stopOpacity={0.36} />
          <stop offset="55%" stopColor="#b8d8d0" stopOpacity={0.16} />
          <stop offset="100%" stopColor="#b8d8d0" stopOpacity={0} />
        </radialGradient>
      </defs>
      <ellipse cx={0} cy={-140} rx={210 * glowPulse} ry={330 * glowPulse}
               fill="url(#invGhostGlow)" style={{ mixBlendMode: "screen" }} />
      <path d={bodyPath} fill="none" stroke="#c8e3dc" strokeWidth={18} opacity={0.15} />
      <path d={bodyPath} fill="none" stroke="#e4f2ee" strokeWidth={7} opacity={0.34} />
      <path d={bodyPath} fill="#eff4ef" opacity={0.94} />
      <path d={hairPath} fill="#050606"
            style={{ transformOrigin: "0px -290px", transform: `rotate(${hairSway}deg)` }} />
    </g>
  );
};
```

---

## 9. Struktur Cerita Berseri, Ritme Durasi & Penulisan Naskah

### 9.1 Anatomi Cerita Horor Berseri
1. **Hook 3 detik (`00:00–00:03`)**: langsung mulai dengan gerak visual mencolok (pintu berderit, lentera padam, atau bisikan di sumur) + satu kalimat premis/aturan tajam — dilarang pembukaan bertele-tele ("Halo semuanya...").
2. **Aturan misterius konkret**: buat 1–3 aturan singkat yang langsung dapat diuji visualnya (mis. "Kalau jam berdentang dua kali, jangan buka pintu"; "Jangan menoleh saat timba berdecit sendiri").
3. **Eskalasi 3 ketukan (*Rule of Three*)**: anomali pertama masih bisa dijelaskan akal sehat, anomali kedua melanggar logika ruang/cahaya, anomali ketiga memecahkan aturan secara langsung.
4. **Twist & Cliffhanger**: balikkan asumsi penonton di 10–15% akhir (mis. suara di balik pintu ternyata suara tokoh yang sedang duduk di sebelahmu, atau hitungan belum selesai), lalu potong tepat di puncak ketegangan.
5. **Loop mulus ke awal**: tulis kalimat terakhir sedemikian rupa sehingga menyambung ritmis atau gramatikal ke kalimat pertama (mis. akhir: *"Dan tepat ketika aku mengira semuanya selesai..."* → awal: *"...ketukan pertama terdengar lagi di pintu palang."*).

### 9.2 Pemetaan Ritme Berdasarkan 4 Target Durasi

| Durasi Target | Jumlah Shot | Struktur Babak & Timing | Gaya Cocok |
|---|---|---|---|
| **30 detik** (Teaser / 1 Aturan) | `5–6 shot` | `0–3 dtk` Hook aturan → `3–16 dtk` Pelanggaran/eskalasi 1 ruang → `16–24 dtk` Dead silence + anomali → `24–30 dtk` Puncak & loop | POV orang pertama, Varian A, 1 set |
| **60 detik** (Episode Ringkas / Meta `40–60 dtk`) | `8–12 shot` | `0–5 dtk` Hook (+ judul opsional) → `5–26 dtk` Setup / aktivitas layar → `26–44 dtk` Eskalasi & anomali → `44–54 dtk` Dead silence + klimaks → `54–60 dtk` Cliffhanger & loop | POV / 2 tokoh / monolog meta, Varian A, B, atau C, 1–2 set |
| **90 detik** (Episode Berseri Penuh) | `11–14 shot` | `0–6 dtk` Establishing + judul → `6–28 dtk` Interior hangat (setup) → `28–54 dtk` Transisi ke eksterior dingin → `54–74 dtk` Shot kunci (sumur/lorong) → `74–90 dtk` Inversi hantu, cliffhanger & loop | Orang ketiga + dua suara, Varian B, lintas set |
| **3–6 menit** (Episode Panjang) | `24–40 shot` | **Babak 1 (`0:00–1:10`)** Hook + aturan + mini-anomali; **Babak 2 (`1:10–2:30`)** Pindah set & suhu + investigasi; **Babak 3 (`2:30–4:15`)** Twist + lentera padam + puncak 1; **Babak 4 (`4:15–5:30`)** Klimaks inversi + resolusi menggantung | Multi-tokoh, render per *chunk* `45–60 dtk` |

### 9.3 POV, Dialog, Hitungan, Motif Visual & Cliffhanger Alami
- **POV Orang Pertama ("Aku") vs Orang Ketiga + Dua Suara**:
  - **POV "Aku"**: kalimat pendek `5–9 kata`, intonasi dekat/lirih, cocok dengan **Subtitle Varian A** (narasi redup + dialog berlabel), atau gaya **monolog *conversational* rapat** untuk pola meta modern dengan **Subtitle Varian C**.
  - **Orang Ketiga + Dua Suara**: narator tenang/dingin menghubungkan lintas ruang, dialog pendek antar dua warna suara kontras (mis. tetua berat vs anak muda ringan), cocok dengan **Subtitle Varian B** (layar bersih sinematik).
- **Counting / Hitungan & Motif Visual Berulang**:
  - Jika memakai hitungan (mis. "Satu... dua... tiga..."), naikkan jarak kedekatan kamera `+3%` tiap angka dan percepat/lambatkan jeda sebelum angka terlarang; munculkan angka tipis di `y = 26%–38%` (`#eb943c`, dan `#c92a2a` hanya di angka terakhir).
  - Ulangi **1 motif visual** minimal 3 kali per episode (mis. pintu palang Z, jam dinding, atau katrol sumur) dengan perubahan halus tiap kali muncul (celah makin lebar, jarum berhenti mundur, tali berayun makin kuat).
- **Cliffhanger yang memancing komentar secara alami (tanpa CTA memaksa)**: sembunyikan satu petunjuk konsisten di latar belakang (mis. jumlah bayangan lebih banyak satu dari jumlah orang, atau sosok di foto berubah posisi) atau akhiri dengan pilihan aturan yang belum terjawab (*"Seharusnya cuma ada tiga orang di rumah ini..."*). Penonton akan berdiskusi sendiri di kolom komentar tanpa kalimat *"Menurut kalian gimana? Komen ya!"*.

### 9.4 Matriks Pacing Kata & Template Penulisan Naskah Produksi
Laju tutur horor ideal adalah **`115–135 kata/menit`** (lebih lambat dari video informatif) dengan **`20–30%` durasi total berupa jeda napas, atmosfer, dan *dead silence***:

| Target Durasi | Total Kata Naskah | Porsi Hening / Jeda | Rata-Rata Baris Subtitle |
|---|---|---|---|
| **30 detik** | `45–55 kata` | `6–8 dtk` | `6–8 baris` |
| **60 detik** | `90–115 kata` | `12–16 dtk` | `13–17 baris` |
| **90 detik** | `140–170 kata` | `18–25 dtk` | `20–26 baris` |
| **3–6 menit** | `340–680 kata` | `40–95 dtk` | `50–100 baris` |

```text
[SHOT S4 | 00:32–00:44 | SET: sumur-samping | SUHU: dingin | GERAK: T=menunduk, K=push-in 5%+tilt, L=lilin+katrol+kabut]
[SFX: decit_katrol_dekat.wav -> STOP di 00:39]
[VO | 00:33–00:38]: Tali timba masih tergantung utuh. Tidak ada siapa-siapa di sana.
[SILENCE: 0.6s | 00:43.4–00:44.0]
[LIGHT: lilin flicker drop 3f | COUNT: —]
```

### 9.5 Pola Cerita Meta / Self-Referential + Loop Rapat Cliffhanger → Hook
Selain kisah horor tradisional berseri, pola **Meta / Self-Referential** adalah struktur cerita resmi untuk setting modern (durasi ideal **`35–48 detik`**, 1 lokasi Set 14, Subtitle Varian C, monolog VO perempuan orang pertama): media atau layar yang sedang digunakan tokoh mencerminkan ruang nyatanya sendiri secara langsung lalu entitasnya "bocor" keluar ke kamar nyata.

| Beat | Rentang Waktu (±42 dtk) | Fungsi Cerita & Aksi Visual (Tetap 3 Lapis Gerak) | Shot Acuan |
|---|---|---|---|
| **1. Hook Peringatan** | `00:00–00:04` | Kalimat peringatan tajam (*"Jangan pernah..."*) di atas kamar jam `02:00` yang sudah hidup (tirai, jam, lampu meja amber, uap mug). | Wide kamar (Set 14) |
| **2. Aktivitas Layar** | `00:04–00:11` | Tokoh ponytail begadang mengetik/mengoperasikan layar; pergantian sudut rapat OTS ↔ top-down keyboard sinkron ketikan–VO. | Shot 23 & 24 |
| **3. Layar Meniru Ruangan** | `00:11–00:18` | Tampilan di layar menampilkan *mirror set* persis kamarnya (jendela bulan, lampu meja, kursi, punggungnya sendiri). | Shot 23 → Close-up layar |
| **4. Sosok Muncul di Layar** | `00:18–00:25` | Hantu rambut menjuntai muncul berdiri di belakang kursi *hanya di dalam layar*; tangan tokoh terangkat kaget (`4–6 f`) dari keyboard. | Close-up layar ↔ Shot 24 |
| **5. Zoom Rekursif Droste** | `00:25–00:32` | Zoom eksponensial menembus layar ke layar di dalam layar (2–3 lapis); hantu membesar di tiap lapisan seolah makin dekat. | Shot 25 (Droste) |
| **6. Bocor ke Dunia Nyata** | `00:32–00:39` | *Cut* tenang ke *wide* kamar: hantu sudah berdiri berdampingan di samping/belakang kursinya di dunia nyata, terbaca dari *backlight* bulan. | Shot 26 |
| **7. Loop Rapat → Hook** | `00:39–00:42` | Kalimat penutup menggantung menyambung langsung secara tata bahasa & irama ke kata pertama Beat 1 (*crossfade* audio `60–100 ms`). | Shot 26 → Beat 1 |

- **Aturan anti-iklan**: jaga cerita 100% sebagai fiksi horor murni — dilarang menyelipkan klaim kecanggihan tools/skill, promosi layanan, nama/logo merek AI, atau CTA bio di tengah maupun akhir cerita.
- **4 Variasi Non-AI agar Pola Mudah Dipakai Ulang**: (1) **Monitor CCTV kos/rumah** (rekaman kamar sendiri berjalan telat 5 detik lalu menampakkan sosok di belakang kursi), (2) **Panggilan video (*video call*)** (lawan bicara terdiam menatap ke belakang bahumu lewat layar), (3) **Rekaman kamera HP / *livestream* sepi** (kolom chat generik bertanya siapa yang berdiri di dekat jendela), (4) **Pantulan layar monitor mati / kaca jendela** (bayangan di layar gelap bergerak terpisah dari tubuh tokoh).

---

## 10. Desain Audio Rinci, Ambience, SFX & Target Loudness

### 10.1 Lapisan Audio & Tabel Ambience Per Set
Semua *ambience* wajib diletakkan jauh di bawah VO agar kesunyian tetap terasa mencekam, bukan bising.

| Set Lokasi | Elemen *Ambience* Khas | Level Relatif di Bawah VO | SFX Sinkron Utama |
|---|---|---|---|
| **Rumah kayu / kamar / lorong** | *Room tone* kayu tua sangat rendah, detak jam dinding jauh | `-26` s.d. `-30 dB` | Derit papan lantai, geser grendel, derit engsel, ketukan 3× |
| **Gedek / dapur Jawa** | Desis bara halus, angin tipis lewat sela bambu | `-25` s.d. `-28 dB` | Denting pelan kendi/wajan, desir kain tirai, desis lentera |
| **Eksterior kampung / jembatan** | Angin malam rendah, jangkrik amat jauh, gesekan daun | `-24` s.d. `-28 dB` | Langkah di tanah/kerikil, derit bambu, suara anjing/burung amat jauh (hemat) |
| **Sumur tua** | Gaung rongga lembap, tetesan air berjarak `2–3 dtk` | `-24` s.d. `-27 dB` | Decit katrol kayu, tali tegang, kecipak/riak air pelan |
| **Kuburan tua / musholla** | Hening luar ruang dingin, desir daun kamboja | `-27` s.d. `-30 dB` | Gesekan ranting, bunyi bedug/kentongan amat jauh (1× rendah) |
| **Warung malam / sekolah kosong** | Dengung listrik redup (`50/60 Hz` amat tipis), gema koridor | `-26` s.d. `-30 dB` | Klik senter, derit kursi kayu terseret, pintu kelas menutup sendiri |
| **Kamar tidur modern + laptop** | *Room tone* kamar malam sunyi, kipas laptop sangat pelan (`-30` s.d. `-34 dB`), detak jam bundar halus, hujan tipis di jendela (opsional) | `-28` s.d. `-32 dB` | Ketikan keyboard lembut (sinkron karakter), klik kirim/trackpad, gesekan kursi mundur, napas tertahan |

### 10.2 Sinkronisasi Frame, Dead Silence, Ducking, Musik, Opsi VO Meta & Loudness
- **Tabel Sinkronisasi SFX ↔ Frame Visual (`30 fps`)**:
  - *Langkah kaki kayu/tanah*: tepat pada frame kaki depan mencapai sudut terendah (`bobY` dasar siklus jalan).
  - *Ketukan pintu 3×*: tepat pada frame siku mencapai titik bentur (`-42°`), jarak antar-ketuk `9–12 frame`.
  - *Tiupan lentera padam*: puncak embusan napas tepat di frame pertama dari `3 frame` penurunan *glow* amber → teal-hitam.
  - *Decit katrol / kecipak air*: mulai `2 frame` sebelum cincin riak pertama muncul di air sumur.
  - *Sub-bass / low-hit lembut (`45–75 Hz`)*: tepat di frame kepala menoleh patah atau inversi hantu mulai muncul (`-10` s.d. `-8 dBFS`, jangan memekakkan telinga).
- **Dead Silence (`0,4–1,0 dtk`)**: potong seluruh *ambience*, musik, dan VO hingga nyaris `-inf dB` (sisakan fade-out `30 ms` agar tidak bunyi *pop*) tepat sebelum ketukan pintu, lentera padam, atau penampakan puncak — sementara visual tetap bergerak mikro.
- **Ducking otomatis di bawah VO**: turunkan bus *ambience* dan *drone* sebesar **`-6` s.d. `-10 dB`** setiap kali VO/dialog masuk (*attack* `80–120 ms`, *release* `250–400 ms`, *threshold* `-28 dB`).
- **Musik Drone & Gamelan Sangat Pelan**:
  - **Kapan boleh**: *establishing* pembuka, transisi pindah set, atau puncak inversi — pakai *low drone* datar (`55–90 Hz`) atau **1–2 nada gamelan pelog/slendro tunggal ber-reverb panjang** di level **`-26` s.d. `-32 dB`** (hampir terasa seperti atmosfer, bukan lagu).
  - **Kapan dilarang**: selama dialog intim rapat, selama *dead silence*, atau memakai ketukan perkusi/melodi ramai yang merusak nuansa sunyi.
- **Opsi VO Perempuan Orang Pertama Santai *Conversational* (Khusus Pola Meta / Modern)**:
  - **Karakter tutur**: suara perempuan orang pertama ("aku") santai, *conversational*, rapat, artikulasi sangat bersih, **tanpa dialog tokoh kedua dan tanpa label pembicara**. Laju tutur sedikit lebih mengalir **`130–150 kata/menit`** (jeda antar-kalimat pendek `0,15–0,25 dtk`), namun tetap menyisipkan *dead silence* tajam **`0,4–0,8 dtk`** tepat sebelum *reveal* sosok di layar atau di dunia nyata.
  - **Keseimbangan latar**: tekan musik/*drone* dan *ambience* kamar modern ekstra rendah (`-28` s.d. `-34 dB`, atau nyaris hening total pada bagian non-SFX) sehingga kedekatan VO mendominasi penuh dan pergeseran suasana terasa natural.
  - **Loudness tetap sama**: wajib memenuhi **`-14.0` s.d. `-16.0 LUFS`**, True Peak **`≤ -1.0 dBTP`**, VO `-12` s.d. `-6 dBFS`, HPF `85 Hz`, kompresi halus `2.5:1`–`3:1`.
- **Target Loudness & Batas Peak (Standar Platform Vertikal)**:
  - **Integrated Loudness**: **`-14.0` s.d. `-16.0 LUFS`** (target ideal `-14.5 LUFS`).
  - **True Peak maksimum**: **`≤ -1.0 dBTP`** (pasang *brickwall limiter* di **`-1.5 dBTP`**).
  - **Level VO / Dialog**: puncak rata-rata di **`-12` s.d. `-6 dBFS`**, *high-pass filter* `85 Hz`, kompresi halus `2.5:1`–`3:1` agar bisikan tetap jelas di speaker ponsel.

```bash
# Mixing otomatis: HPF VO 85Hz + sidechain ducking ambience di bawah VO + limiter -14.5 LUFS / -1.5 dBTP
ffmpeg -y -i vo_clean.wav -i amb_bed.wav -i sfx_bus.wav -filter_complex "
  [0:a]highpass=f=85,acompressor=threshold=-18dB:ratio=2.8:attack=15:release=180,asplit=2[vo_main][vo_sc];
  [1:a]volume=-26dB[amb_low];
  [amb_low][vo_sc]sidechaincompress=threshold=0.04:ratio=6:attack=90:release=320[amb_ducked];
  [2:a]volume=-4dB[sfx_lvl];
  [vo_main][amb_ducked][sfx_lvl]amix=inputs=3:duration=first:normalize=0,
  loudnorm=I=-14.5:TP=-1.5:LRA=9[outa]
" -map "[outa]" -ar 48000 -c:a pcm_s16le public/audio/master_mix.wav
```

---

## 11. Tipografi, Header, Subtitle Varian A/B/C & End Card

Semua ukuran mengacu pada kanvas **`1080×1920`**. Pilih **SATU** varian subtitle (**A, B, atau C**) dan kunci konsisten dari awal hingga akhir episode. **Dilarang memberi kotak latar pada subtitle** dan **dilarang mencampur Varian A, B, dan C** dalam satu video.

| Elemen Teks | Posisi Vertikal (`y`) | Font & Ukuran (`px`) | Warna & Opasitas | Line-Height / Tracking | Batas & Aturan Pakai |
|---|---|---|---|---|---|
| **Header seri persisten** | `4,2%–6,0%` (`80–115 px`) | Serif kapital (`Cinzel`/`Playfair`/`Georgia`), **`22–26 px`** | `#dcd2be`, `opacity 0.72–0.82` | Tracking `0.22–0.28em` | Format `JUDUL • BAGIAN N`; tampil pada Varian A/B, **WAJIB HILANG pada Varian C** |
| **Judul pembuka** | `22%–34%` (`420–650 px`) | Serif kapital, **`60–78 px`** | `#f0e7d5`, `opacity 1.0` | Line `1.12`, tracking `0.10–0.16em` | Tampil `0–3,5 dtk` pada A/B; **tidak dipakai pada Varian C** (langsung visual + hook) |
| **Subtitle Varian A — Label** | Tepat di atas dialog (`77%–79%`) | Sans bold kapital (`Montserrat`/`Plus Jakarta Sans`), **`22–26 px`** | `#eb943c` (`1.0`) | Tracking `0.16–0.20em` | Nama/peran pembicara (mis. `NENEK`, `PENJAGA`); tidak muncul saat narasi |
| **Subtitle Varian A — Dialog** | `80%–85%` (`1536–1632 px`) | Sans ExtraBold (`800`), **`44–50 px`** | `#f0e7d5` + highlight `#eb943c` (`#c92a2a` hemat) | Line `1.24`, maks **2 baris** | Highlight maks `1–2` kata kunci; lebar `≤820 px` rata tengah |
| **Subtitle Varian A — Narasi** | `80%–85%` (`1536–1632 px`) | Sans Medium (`500`), **`36–40 px`** | `#b3ab9c`, `opacity 0.84` | Line `1.28`, maks **2 baris** | Lebih kecil & redup dari dialog untuk membedakan batin narator |
| **Subtitle Varian B — Polos** | `78%–85%` (`1498–1632 px`) | Sans ExtraBold (`800`), **`44–52 px`** | `#f5f5f2` polos (tanpa label/highlight) | Line `1.24`, maks **2 baris** | **WAJIB** gradasi gelap bawah `22%–28%` (`#030404` `0.92 → 0`) |
| **Subtitle Varian C — Modern Bersih** | **`78%–88%`** (`1498–1690 px`; ideal `80%–86%`) | Sans tebal membulat (`Nunito`/`Rubik`/`Plus Jakarta Sans` Bold–ExtraBold `800`), **`44–52 px`** | Putih `#ffffff` + **outline gelap tipis** `2,5–3,5 px #070b14` (`paint-order: stroke fill`); highlight **selektif** `#f59e38` | Line `1.22`, maks **1–2 baris**, kapitalisasi kalimat biasa | **TANPA header judul sama sekali**, **TANPA label pembicara**, tanpa kotak; highlight amber **hanya kata kunci hook/punchline** |
| **Teks hitungan** | `26%–38%` (`500–730 px`) | Serif / Sans tegas, **`76–112 px`** | `#eb943c` (`#c92a2a` hanya angka puncak) | Tracking `0.08em` | Muncul `0,8–1,4 dtk`, *scale* `0.88 → 1.06`, tanpa menutup profil tokoh |
| **Teks bisikan** | `30%–44%` (sisi ruang gelap) | Serif italic, **`28–34 px`** | `#dcd2be`, `opacity 0.45–0.65` | Tracking `0.06em` | Drift pelan `8 px/dtk`, khusus suara entitas di latar |
| **End card / Bersambung** | `46%–52%` (`880–1000 px`) | Serif kapital, **`40–52 px`** | `#f0e7d5` (`0.92`) | Tracking `0.24em` | Opsional `1,2–1,8 dtk` di atas latar bergerak (tidak dipakai pada loop rapat Varian C) |

### 11.1 Matriks Pemilihan Varian Subtitle (A vs B vs C — Kunci Satu Per Video)

| Kriteria | **Varian A (Berlabel & Highlight)** | **Varian B (Bold Putih Polos)** | **Varian C (Modern Bersih Outline)** |
|---|---|---|---|
| **Header seri & judul pembuka** | Ada (`JUDUL • BAGIAN N` + judul `0–3,5 dtk`) | Ada (`JUDUL • BAGIAN N` + judul `0–3,5 dtk`) | **TIDAK ADA sama sekali** (layar atas bersih) |
| **Label pembicara** | Ada (`#eb943c` kapital di atas dialog) | Tidak ada | **Tidak ada** |
| **Highlight kata** | Rutin `1–2` kata kunci (`#eb943c` / `#c92a2a`) | Tidak ada (putih polos `#f5f5f2`) | **Selektif** (`#f59e38` **hanya** pada kata hook/punchline) |
| **Kapitalisasi** | Kalimat biasa (label pembicara KAPITAL) | Kalimat biasa | **Kalimat biasa** (*sentence case*) |
| **Posisi & latar pelindung** | `80%–85%`, bayangan teks gelap kuat | `78%–85%`, **wajib** gradasi gelap bawah `22–28%` | **`78%–88%`**, **outline gelap tipis** `2,5–3,5 px` tanpa kotak |
| **Gaya huruf** | Sans ExtraBold (dialog) + Medium redup (narasi) | Sans ExtraBold tegas | Sans **tebal membulat** (*rounded bold/extrabold*) |
| **Cocok untuk cerita** | Horor tradisional POV "Aku", dialog aturan & hitungan | Horor berseri sinematik orang ketiga + dua suara | **Horor modern kamar/laptop, pola meta/Droste, monolog VO perempuan santai & loop rapat** |

- **Aturan perlindungan visual & safe area**:
  - Panjang teks per baris ideal **`22–36 karakter`** (`5–9 kata`), lebar kontainer maks **`820 px`** (`76%` kanvas) rata tengah agar tidak pernah menyentuh ikon kanan (`x > 910 px`).
  - Batas bawah baris kedua pada Varian A/B maksimal **`y = 1645 px` (`85,7%`)**; pada Varian C rentang resmi **`78%–88%`** (`1498–1690 px`), dengan rekomendasi aman **`80%–86%`** bila platform menampilkan deskripsi bawah yang padat.
  - Jangan meletakkan teks hitungan atau judul di atas profil wajah, lentera, layar laptop utama, atau mulut sumur — geser ke ruang gelap kosong di zona `y = 22%–38%`.

```tsx
{/* Komponen Subtitle Reusable — Varian A (Berlabel), Varian B (Polos), dan Varian C (Modern Outline Tanpa Header) */}
export interface SubtitleCue {
  startF: number; endF: number; text: string;
  kind?: "dialog" | "narration"; speaker?: string; highlight?: string[]; dangerWords?: string[];
  isHookOrPunchline?: boolean; // Khusus Varian C: highlight amber aktif hanya bila true
}
export const SubtitleLayer: React.FC<{ variant: "A" | "B" | "C"; cue: SubtitleCue | null }> = ({ variant, cue }) => {
  const renderStyled = (text: string, hl: string[] = [], danger: string[] = [], allowC = false) => {
    const useHl = variant === "A" || (variant === "C" && allowC);
    if (!useHl || (hl.length === 0 && danger.length === 0)) return text;
    const words = [...(variant === "A" ? danger : []), ...hl].map((w) => w.replace(/[.*+?^${}()|[\]\\]/g, "\\$&"));
    if (words.length === 0) return text;
    const re = new RegExp(`(${words.join("|")})`, "gi");
    return text.split(re).map((part, i) => {
      if (variant === "A" && danger.some((d) => d.toLowerCase() === part.toLowerCase()))
        return <span key={i} style={{ color: "#c92a2a" }}>{part}</span>;
      if (hl.some((h) => h.toLowerCase() === part.toLowerCase()))
        return <span key={i} style={{ color: variant === "C" ? "#f59e38" : "#eb943c" }}>{part}</span>;
      return <React.Fragment key={i}>{part}</React.Fragment>;
    });
  };
  return (
    <>
      {variant === "B" && (
        <div style={{
          position: "absolute", left: 0, right: 0, bottom: 0, height: "26%", pointerEvents: "none",
          background: "linear-gradient(to top, rgba(3,4,4,0.94) 0%, rgba(3,4,4,0.55) 48%, rgba(3,4,4,0) 100%)",
        }} />
      )}
      {cue && (
        <div style={{
          position: "absolute", left: "50%",
          top: variant === "A" ? "81.5%" : variant === "B" ? "80.5%" : "83%",
          transform: "translate(-50%, -50%)", width: 820, textAlign: "center",
          fontFamily: variant === "C" ? "'Nunito', 'Rubik', 'Plus Jakarta Sans', sans-serif" : "'Plus Jakarta Sans', 'Montserrat', sans-serif",
          textShadow: variant === "C" ? "0 3px 10px rgba(3,5,12,0.88)" : "0 3px 12px rgba(0,0,0,0.96), 0 0 20px rgba(0,0,0,0.88)",
        }}>
          {variant === "A" && cue.kind !== "narration" && cue.speaker && (
            <div style={{ color: "#eb943c", fontSize: 24, fontWeight: 700, letterSpacing: "0.18em", marginBottom: 6 }}>
              {cue.speaker.toUpperCase()}
            </div>
          )}
          <div style={{
            color: variant === "C" ? "#ffffff" : variant === "B" ? "#f5f5f2" : cue.kind === "narration" ? "#b3ab9c" : "#f0e7d5",
            opacity: variant === "A" && cue.kind === "narration" ? 0.84 : 1,
            fontSize: variant === "A" && cue.kind === "narration" ? 38 : variant === "A" ? 46 : 48,
            fontWeight: variant === "A" && cue.kind === "narration" ? 500 : 800,
            lineHeight: variant === "C" ? 1.22 : 1.24,
            ...(variant === "C" ? { WebkitTextStroke: "3px #070b14", paintOrder: "stroke fill" as const } : {}),
          }}>
            {renderStyled(cue.text, cue.highlight, cue.dangerWords, Boolean(cue.isHookOrPunchline))}
          </div>
        </div>
      )}
    </>
  );
};
```

---

## 12. Arsitektur Produksi Remotion, Performa & QA Lengkap

### 12.1 Struktur Folder Proyek Remotion
```text
shadow-horror-ep01/
├── public/
│   ├── audio/          # vo_mix.wav, amb_wood.wav, sfx_pack/, master_mix.wav
│   └── textures/       # grain_512.png (1 tile monokrom ringan)
├── src/
│   ├── data/
│   │   ├── characters.ts   # Lembar konsistensi tokoh terkunci antar-episode
│   │   ├── subtitles.ts    # Hasil konversi SRT -> frameStart/frameEnd
│   │   └── storyboard.ts   # Array ShotSpec (set, suhu, 3 lapis gerak, transisi)
│   ├── utils/
│   │   └── motion.ts       # Helper deterministik 30 fps (breath, walk, lantern, camera)
│   ├── components/
│   │   ├── rig/            # LimbPart.tsx, CharacterRig.tsx, UnsyncedShadow.tsx
│   │   ├── lights/         # Lantern.tsx, Candle.tsx, Flashlight.tsx, DoorCrack.tsx
│   │   ├── fx/             # Fog.tsx, Dust.tsx, Rain.tsx, Ripple.tsx, GrainVignette.tsx
│   │   ├── sets/           # SetWoodRoom.tsx, SetGedek.tsx, SetVillage.tsx, SetWell.tsx, SetSchool.tsx, SetModernRoom.tsx
│   │   ├── portal/         # DrostePortal.tsx, GenericPromptUI.tsx (khusus layar-sebagai-portal)
│   │   ├── entities/       # Ghost.tsx (8 mode entitas), InvertedGhost.tsx
│   │   └── ui/             # Header.tsx, OpeningTitle.tsx, Subtitle.tsx, CountingText.tsx
│   ├── scenes/             # SceneRouter.tsx + komposisi per babak
│   └── Root.tsx            # Composition 1080x1920 @ 30 fps
└── scripts/
    ├── srt_to_ts.mjs       # Konversi SRT -> SubtitleCue[] (Math.round(sec * 30))
    └── qa_verify.sh        # Uji ffprobe, freezedetect, YAVG 1 dtk, contact sheet, loudness
```

### 12.2 Tabel Komponen Reusable & Props Inti

| Komponen | Props Kunci (Tipe & Nilai Awal Terukur) | Tanggung Jawab |
|---|---|---|
| `CharacterRig` | `archetype`, `x`, `y`, `facing: 1\|-1`, `action: ActionType`, `rimMode: "consistent"\|"natural"`, `rimColor="#ebd09e"`, `lightSide: "left"\|"right"`, `breathPeriodF=110`, `frame` | Merender rig berengsel 6 grup sendi + rim light konsisten atau natural per segmen |
| `Lantern` | `x`, `y`, `frame`, `swingAmpDeg=4`, `isOut=false`, `outStartF?`, `groundY=1330`, `haloRadius=280` | Lentera pendulum + *flicker* + *halo* + genangan cahaya tanah + transisi padam `3 f` |
| `Candle` | `x`, `y`, `frame`, `radius=120`, `intensity=0.85`, `extinguishF?` | Lilin kecil bibir sumur/rak dengan *flicker* rapuh tak teratur |
| `Fog` | `frame`, `intensity=1.0`, `color="#89a8ab"`, `layers=3`, `speedScale=1.0` | Kabut 3 lapis *parallax* loop mulus |
| `Dust` | `frame`, `count=26`, `bounds`, `color="#ebd09e"`, `opacity=0.10`, `seed=7` | Partikel debu deterministik dalam berkas cahaya |
| `Set*` (`SetWoodRoom`, `SetGedek`, `SetVillage`, `SetWell`, `SetSchool`, `SetModernRoom`, dll.) | `frame`, `camX`, `camY`, `temp: "warm"\|"cold"\|"dual-tone"`, `doorCrackPx=12`, `clockStartSec=0`, `lightIntensity=1` | Merender lapisan BG, bayangan, properti hidup & FG dengan faktor *parallax* otomatis |
| `DrostePortal` | `frame`, `startF`, `durF`, `screenRect`, `maxDepth=2`, `promptText?`, `renderRoom` | Merender *mirror set*, UI chat generik tanpa merek, dan zoom rekursif eksponensial |
| `Ghost` | `mode: "dark"\|"inverted"\|"shadow"\|"eyes"\|"hand"\|"mirror"\|"photo"\|"longhair"`, `frame`, `x`, `y`, `risePxPerSec=24`, `blinkFrames?` | Mengatur 8 varian entitas, *hover*, *step-blink*, *backlight* bulan, dan *glow* dingin |
| `CameraRig` | `frame`, `durationF`, `push={from:1,to:1.06}`, `panX={[0,0]}`, `tiltY={[0,0]}`, `swayAmp=3.5`, `shakeF?` | Membungkus lapisan panggung + menyalurkan faktor *parallax* ke tiap lapis |
| `Subtitle` | `variant: "A"\|"B"\|"C"`, `cues: SubtitleCue[]`, `frame` | Menampilkan subtitle tepat sinkron SRT, tanpa kotak, aman dari UI platform |
| `Header` | `seriesTitle`, `partNumber`, `yPct=4.8`, `opacity=0.78`, `enabled` | Header serif kapital persisten `JUDUL • BAGIAN N` (set `enabled=false` untuk Varian C) |
| `CountingText` | `value: string\|number`, `frame`, `startF`, `durationF=36`, `isDanger=false`, `yPct=31` | Teks hitungan membesar halus (`#eb943c` atau `#c92a2a` di angka puncak) |

### 12.3 Helper Gerak Deterministik 30 fps (`src/utils/motion.ts`)
```ts
export const clamp01 = (v: number) => Math.max(0, Math.min(1, v));
export const easeInOutCubic = (t: number) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2);
export const breathCycle = (f: number, periodF = 110) => Math.sin((f / periodF) * Math.PI * 2);

export const walkCycle = (f: number, periodF = 50) => {
  const a = (f / periodF) * Math.PI * 2;
  return {
    frontHip: Math.sin(a) * 18,
    backHip: -Math.sin(a) * 18,
    frontKnee: Math.max(0, Math.sin(a - 0.7)) * 24,
    backKnee: Math.max(0, Math.sin(a + Math.PI - 0.7)) * 24,
    arm: -Math.sin(a) * 12,
    bobY: Math.abs(Math.cos(a)) * -6,
  };
};

export const cameraDrift = (f: number, totalF: number, push = 0.055) => ({
  scale: 1 + (f / Math.max(1, totalF)) * push,
  x: Math.sin(f * 0.031) * 3.5 + Math.sin(f * 0.017) * 2.0,
  y: Math.cos(f * 0.023) * 3.0,
  rot: Math.sin(f * 0.019) * 0.22,
});

export const clockSecondDeg = (f: number) => Math.floor(f / 30) * 6;
export const stepBlinkPos = (f: number, triggerF: number, x0: number, x1: number) => (f < triggerF ? x0 : x1);
```

### 12.4 Alur Timing SRT, Storyboard, Render Per Chunk & Anggaran Performa
1. **Kunci audio + SRT terlebih dahulu**: konversi setiap baris SRT ke `startF = Math.round(startSec * 30)` dan `endF = Math.round(endSec * 30)`. Tambahkan penanda frame untuk *dead silence*, ketukan, lentera padam, dan puncak penampakan.
2. **Susun `storyboard.ts` sebelum coding**: tiap objek `ShotSpec` wajib mengisi `id`, `startF`, `endF`, `set`, `temp`, `actorMotion`, `cameraMotion`, `envMotion`, `transitionOut`, `entityMode`, dan `sfxMarkers`. Validasi awal: tidak ada shot dengan salah satu lapis gerak kosong.

```ts
// Kontrak Data Storyboard per Shot (src/data/storyboard.ts)
export interface ShotSpec {
  id: string; startF: number; endF: number;
  set: "wood" | "gedek" | "kitchen" | "bedroom" | "hallway" | "stairs" | "well"
     | "well-topdown" | "village" | "warung" | "musholla" | "bridge" | "graveyard" | "school" | "modern-room";
  temp: "warm" | "cold" | "warm-to-cold" | "dual-tone";
  actorMotion: string;   // WAJIB diisi (Lapis 1)
  cameraMotion: string;  // WAJIB diisi (Lapis 2)
  envMotion: string;     // WAJIB diisi (Lapis 3)
  entityMode: "none" | "dark" | "inverted" | "shadow" | "eyes" | "hand" | "mirror" | "photo" | "longhair";
  transitionOut: "fade-black" | "whip-pan" | "light-out" | "fg-wipe" | "hard-cut" | "screen-zoom" | "loop-crossfade";
  sfxMarkers: { frame: number; cue: string }[];
}
```

```js
// Konversi SRT -> SubtitleCue[] 30 fps (scripts/srt_to_ts.mjs)
const toSec = (t) => { const [h, m, s] = t.replace(",", ".").split(":"); return +h * 3600 + +m * 60 + +s; };
export const parseSrtToCues = (srtText, fps = 30) =>
  srtText.trim().split(/\r?\n\r?\n/).map((block) => {
    const [, times, ...lines] = block.split(/\r?\n/);
    const [a, b] = times.split(" --> ");
    return { startF: Math.round(toSec(a) * fps), endF: Math.round(toSec(b) * fps), text: lines.join(" ").trim() };
  });
```

3. **Render per chunk untuk episode panjang (3–6 menit)**: pecah render menjadi segmen `45–60 detik` (`1350–1800 frame`) agar penggunaan RAM stabil dan revisi satu babak tidak perlu me-render ulang seluruh video:
   ```bash
   npx remotion render src/index.ts MainComp out/chunk_01.mp4 --frames=0-1799 --concurrency=4
   npx remotion render src/index.ts MainComp out/chunk_02.mp4 --frames=1800-3599 --concurrency=4
   # Gabung lossless lalu mux audio master
   printf "file 'chunk_01.mp4'\nfile 'chunk_02.mp4'\n" > out/chunks.txt
   ffmpeg -y -f concat -safe 0 -i out/chunks.txt -i public/audio/master_mix.wav \
     -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -ar 48000 \
     -movflags +faststart -shortest out/final_shadow.mp4
   ```
4. **Anggaran performa render**:
   - Partikel debu `≤35`, hujan `≤40`, kabut `≤3` lapis, kunang-kunang `≤7`.
   - Hindari menumpuk lebih dari `2` filter `feGaussianBlur` ber-`stdDeviation > 8` dalam satu frame — gunakan gradien radial atau multi-stroke bertingkat (`20 px` `0.15` + `8 px` `0.35`) yang 5–8× lebih cepat.
   - Pakai 1 file `grain_512.png` yang digeser offsetnya tiap 2 frame daripada `feTurbulence` dinamis.

### 12.5 Pipeline QA Wajib & Tabel Ambang Lulus / Gagal
Jalankan seluruh skrip verifikasi sebelum menyerahkan video final:
```bash
# 1) Cek spesifikasi teknis video & audio
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,pix_fmt,codec_name,duration -of default=nw=1 out/final_shadow.mp4

# 2) QA Gerak — freezedetect (WAJIB kosong di luar blackout <= 0,7 dtk)
ffmpeg -i out/final_shadow.mp4 -vf "freezedetect=n=-50dB:d=1.0" -f null - 2>&1 \
  | grep -E "freeze_start|freeze_duration"

# 3) QA Gerak — beda luminance antar-frame berjarak 1 detik (YAVG = 0 berarti beku!)
ffmpeg -i out/final_shadow.mp4 \
  -vf "fps=1,tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG" \
  -f null - 2>&1 | grep "lavfi.signalstats.YAVG"

# 4) Contact sheet rapat tiap 1 detik untuk inspeksi visual gerak, rim light & safe area
ffmpeg -i out/final_shadow.mp4 -vf "fps=1,scale=270:480,tile=6x10" -frames:v 1 out/qa_contact_1s.png

# 5) Cek Loudness (LUFS) & True Peak (dBTP)
ffmpeg -i out/final_shadow.mp4 -af "ebur128=peak=true" -f null - 2>&1 | tail -n 15
```

| Kategori QA | Kriteria Uji | Ambang **LULUS** | Kondisi **GAGAL** (Wajib Perbaiki) |
|---|---|---|---|
| **Teknis Video** | `ffprobe` resolusi, fps, format | `1080×1920`, `30/1`, `yuv420p`, H.264+AAC, selisih durasi `≤0,1 dtk` | Resolusi/fps salah, `yuv444p`, atau audio terpotong |
| **Anti-Beku (`freezedetect`)** | Segmen diam `≥1,0 dtk` | **0 segmen** terdeteksi (blackout disengaja `≤0,7 dtk`) | Ada ≥1 segmen `freeze_duration >= 1.0` |
| **Beda Frame 1 Detik** | `signalstats.YAVG` pada `fps=1` | Semua detik di luar blackout memiliki **`YAVG > 0.15`** | Ada detik bernilai `YAVG == 0` atau nyaris statis |
| **3 Lapis Gerak** | Inspeksi `qa_contact_1s.png` | Terlihat perubahan pose sendi + pergeseran kamera + cahaya/kabut antar-frame 1 dtk | Hanya kamera zoom sementara tokoh/cahaya mati |
| **Rim Light & Kontur** | Cek sendi saat rotasi & antar-shot | Rim light tipis (`2–3 px` Mode A atau `1,0–2,2 px` natural Mode B) menempel rapi di tiap segmen & tidak dicampur sembarangan; tinggi/kontur tokoh + *prop lock* konsisten | Rim terlepas dari lengan/kepala, berubah jadi neon tebal, atau kontur/properti berubah bentuk |
| **Subtitle & Safe Area** | Cek `qa_contact_1s.png` + overlay safe-zone | Maks 2 baris, `y ∈ [78%, 85%]` (A/B) atau `[78%, 88%]` (C), `x ∈ [130, 950 px]`, tanpa kotak, konsisten A, B, atau C (Varian C nol header/label) | Teks terpotong, masuk zona UI bawah/kanan, varian tercampur, atau Varian C masih memakai header |
| **Audio & Loudness** | `ebur128` + dengar via speaker ponsel | Integrated **`-14` s.d. `-16 LUFS`**, True Peak **`≤ -1.0 dBTP`**, VO jernih di atas ambience | Kliping (`> -1.0 dBTP`), terlalu pelan (`< -18 LUFS`), atau ambience menutup VO |
| **Final Sebelum Upload** | Cek publikasi & etika | **Disclosure konten AI** diaktifkan bila memakai TTS/elemen AI; pilih **frame cover/thumbnail** berkontras tinggi (siluet ber-rim + judul/subjek bersih di zona tengah `y = 28%–65%`); nol watermark pihak ketiga | Lupa disclosure AI, cover gelap rata tak terbaca, atau ada logo/handle orang lain |

- **Ekstraksi & Standar Frame Cover / Thumbnail**: ambil 1 frame kunci ber-kontras paling tinggi (mis. siluet ber-rim emas di depan pintu pucat atau penampakan inversi putih di sumur) dengan `ffmpeg -ss 00:00:56.5 -i out/final_shadow.mp4 -frames:v 1 -q:v 2 out/cover_9x16.jpg`; pastikan titik fokus + judul pendek (`2–4 kata`) berada dalam kotak aman `1080×1080` tengah (`y = 420..1500 px`) agar tidak terpotong di tampilan grid profil `3:4` atau `1:1`.

---

## 13. Dua Contoh Storyboard Terapan (Orisinal Generik)

### Contoh A — Eksterior Kampung & Sumur Tua (`00:00–01:02`, Subtitle Varian B, Orang Ketiga + Dua Suara)
- **Judul Seri**: `TIMBA TANPA TALI • BAGIAN 2` | **Tokoh**: `Nenek` (arkeipe Nenek, sanggul rendah, selendang) & `Damar` (Remaja, rambut pendek, lentera di tangan kanan).

| Shot & Waktu (`30 fps`) | Set & Suhu | 3 Lapis Gerak (Tokoh / Kamera / Lingkungan) | Cahaya, Entitas & SFX | Contoh Subtitle (Varian B — Polos) |
|---|---|---|---|---|
| **S1** `00:00–00:06` (`0–180 f`) | Kampung malam (dingin `#122630`) | **T:** siluet jauh berjalan pelan di ujung jalan. **K:** *push-in* `5%` + *sway*. **L:** kabut 3 lapis `10 px/dtk`, pucuk kelapa goyang, halo bulan. | Bulan `#ebe5d0`; *room tone* malam + jangkrik amat jauh. Judul besar tampil `0–3,5 dtk`. | `Malam itu kabut turun lebih cepat dari biasanya di ujung desa.` |
| **S2** `00:06–00:18` (`180–540 f`) | Dapur gedek (hangat `#3a2211`) | **T:** Nenek menunjuk pelan (`0,9 dtk`) & Damar menoleh, keduanya bernapas. **K:** *push-in* `4%` + *sway*. **L:** lentera gantung ayun + *flicker*, wajan ayun `±1,5°`, bayangan dinding bergoyang. | Transisi *fade black* `0,35 dtk`. Lentera `#e59238`; desis bara pelan. | `"Kalau katrol sumur berdecit lewat tengah malam, jangan sekali-kali kau lihat ke bawah."` |
| **S3** `00:18–00:32` (`540–960 f`) | Jalan kampung (dingin + jangkar hangat) | **T:** Damar *walk cycle* berengsel pelan (`50 f/siklus`), rambut goyang. **K:** *pan parallax* (`BG 0,3×`, `FG 1,35×`). **L:** lentera pendulum + genangan tanah ikut maju, kabut menyapu pagar bambu. | Wipe kusen FG keluar rumah. SFX langkah tanah sinkron `bobY` + decit katrol samar dari jauh. | `Namun suara kayu berdecit itu terus memanggil dari halaman belakang.` |
| **S4** `00:32–00:44` (`960–1320 f`) | Sumur tua 3/4 samping (dingin) | **T:** Damar melangkah berhenti lalu menunduk pelan ke bibir sumur. **K:** *push-in* `5%` + *tilt* turun `55 px`. **L:** lilin kecil di bibir sumur berkedip rapuh, tali timba berayun `±3,5°`, kabut merayap. | Bulan + lilin sempit `110 px`. SFX decit katrol makin dekat lalu **berhenti mendadak**. | `Tali timba masih tergantung utuh. Tidak ada siapa-siapa di sana.` |
| **S5** `00:44–00:54` (`1320–1620 f`) | Top-down mulut sumur (dingin pekat) | **T:** kain putih & sosok samar naik perlahan dari air (`22 px/dtk`). **K:** *push-in* `7%` + rotasi *sway* `0,25°`. **L:** 3 cincin riak pucat terus melebar di air `#040708`. | *Dead silence* `0,6 dtk` di `00:48` → kecipak air pelan + *low drone* `-26 dB`. | `Sampai permukaan air yang hitam itu mulai beriak dari dalam.` |
| **S6** `00:54–01:02` (`1620–1860 f`) | Sumur tua (puncak inversi) | **T:** **Inversi Hantu putih** naik melayang (`28 px/dtk`, rambut hitam bergoyang); potong ke profil Damar bernapas cepat & menoleh patah (`4 f`). **K:** *tilt* naik + *push-in* rapat `8%`. **L:** *glow* `#b8d8d0` berdenyut menerangi wajah Damar + napas kabut. | *Rim light* Damar berbalik dingin `#c8e3dc`. Bisikan dekat stereo → *crossfade* `10 f` loop ke S1. | `Dan sesuatu yang basah memanggil namanya dengan suara sang nenek.` |

### Contoh B — Lorong & Kelas Sekolah Kosong (`00:00–00:54`, Subtitle Varian A, POV Orang Pertama + Hitungan)
- **Judul Seri**: `BANGKU BARIS KEEMPAT • BAGIAN 1` | **Tokoh**: `Aku / Penjaga Malam` (Remaja/Penjaga, senter di tangan kanan) & `Entitas Siswa` (Siluet hitam ber-rim dingin, leher miring `32°`).

| Shot & Waktu (`30 fps`) | Set & Suhu | 3 Lapis Gerak (Tokoh / Kamera / Lingkungan) | Cahaya, Entitas & SFX | Contoh Subtitle (Varian A — Berlabel & Highlight) |
|---|---|---|---|---|
| **S1** `00:00–00:06` (`0–180 f`) | Celah pintu kelas (dingin `#161e20`) | **T:** tangan siluet menggenggam gagang lalu berhenti. **K:** *push-in* `6%` + *sway*. **L:** pintu berderit `3°`, celah `#8fb5a7` melebar, debu kapur melayang. | Celah pintu pucat; derit engsel kayu + *room tone* koridor. Judul pembuka `0–3,2 dtk`. | *(Narasi redup)* `Tugas ronda malamku cuma satu: mengunci semua kelas sebelum pukul sebelas.` |
| **S2** `00:06–00:17` (`180–510 f`) | Lorong sekolah POV senter (dingin) | **T:** tangan menyapu senter kiri→kanan (`2,4 dtk`) + langkah pelan. **K:** *dolly-in* `6%` + *handheld sway*. **L:** debu berkilau di kerucut senter, pintu ujung bergeser tipis. | Senter kerucut `28°` + *micro-tremor*; klik senter + langkah sepatu menggema tipis. | `PENJAGA` / `Satu... dua...` **[highlight: tiga]** `— semua pintu sudah terkunci.` *(Teks hitungan `1`, `2`, `3` di `y=30%`)* |
| **S3** `00:17–00:28` (`510–840 f`) | Bayangan dinding lorong (dingin) | **T:** tokoh berhenti bernapas tegang; bayangan dinding `1,7×` mengangkat tangannya sendiri (*lag* `0,6 dtk`). **K:** *push-in* `5%` ke dinding. **L:** berkas senter bergetar mikro, jam koridor berdetak `6°/dtk`. | Bayangan tak sinkron `#050606` (`0.55`). Detak jam tegas + suara kursi terseret di dalam kelas. | *(Narasi redup)* `Tapi dari balik kelas terakhir, terdengar suara bangku kayu ditarik pelan.` |
| **S4** `00:28–00:39` (`840–1170 f`) | Kelas kosong deret bangku (dingin) | **T:** bahu tokoh di FG mengintip; di baris keempat ada 1 siluet duduk kaku bernapas datar. **K:** *rack-focus* semu FG→BG + *dolly-in* `7%`. **L:** tirai jendela berkibar, cahaya bulan menyapu papan tulis. | **Entitas Varian 1** (hitam ber-rim `#7d998f`). Angin jendela + bisikan samar meniru hitungan. | `SUARA PELAN` / `Kau lupa menghitung` **[danger: baris keempat]**`.` *(Teks hitungan `4` merah `#c92a2a`)* |
| **S5** `00:39–00:46` (`1170–1380 f`) | Blackout + *step-blink* kelas | **T:** senter berkedip drop `3 f` → **blackout `0,5 dtk`** (`15 f`) → senter menyala lagi, sosok kini berdiri `1,4×` tepat di baris pertama. **K:** *push-in* jumpscare `1.18×` + getar `±5 px`. **L:** *chromatic aberration* `4 f` + debu berhamburan. | *Dead silence* `0,5 dtk` saat blackout → *low sub-hit* + klik senter. | *(Tanpa teks selama `1,2 dtk` agar visual kejut berbicara penuh)* |
| **S6** `00:46–00:54` (`1380–1620 f`) | Close-up profil tokoh + entitas | **T:** kepala entitas miring patah `35°` (`4 f`); dada tokoh bernapas cepat mikro & mundur setengah langkah. **K:** *push-in* rapat `8%` kontinu. **L:** rim dingin bergetar di tepi profil + napas kabut dingin. | Rim `#9db8bd` + bisikan stereo dekat → *fade through black* `0,4 dtk` loop ke S1. | `PENJAGA` / `Pintu di belakangku... baru saja` **[highlight: terkunci dari luar]**`.` |

---

## 14. Anti-Pola, Diagnosis & Larangan Mutlak

### 14.1 Tabel 14 Anti-Pola Produksi & Cara Memperbaiki

| # | Anti-Pola / Gejala | Penyebab Teknis | Cara Memperbaiki |
|---|---|---|---|
| 1 | **Video terasa seperti *slideshow* diam** | Shot hanya diam `>1 dtk` atau hanya menggeser 1 gambar datar tanpa gerak sendi/lingkungan | Wajib aktifkan 3 lapis gerak di tiap shot (napas/sendi + kamera + cahaya/kabut); uji dengan `freezedetect` & `YAVG 1 dtk` |
| 2 | **Rim light hilang, patah, atau tertinggal saat bergerak** | Garis *rim light* diletakkan di luar grup pivot sendi atau tidak ikut transformasi rotasi | Bungkus stroke *rim light* di dalam `<LimbPart />` pada grup pivot yang sama dengan segmen tubuhnya |
| 3 | **Subtitle tertutup UI platform / melebihi 2 baris** | Posisi terlalu bawah (`>86%`), lebar `>900 px` menabrak ikon kanan, atau kalimat terlalu panjang | Kunci zona `y = 78%–85%`, lebar maks `820 px` rata tengah, pecah SRT menjadi `5–9 kata` (maks 2 baris) |
| 4 | **Gerak terasa seperti kartun lincah / memantul** | Memakai *spring/bounce*, *squash-and-stretch*, durasi langkah terlalu cepat (`<30 f`), atau *lip-sync* mulut | Ganti semua kurva ke sinusoidal / kubik lambat tanpa *overshoot*; pertahankan siklus jalan `42–60 f` dan wajah siluet bersih |
| 5 | **Hantu putih inversi terlalu terang / *clipping*** | Memakai putih murni `#ffffff` penuh + *glow* radius terlalu lebar (`opacity > 0.55`) hingga menghilangkan nuansa gelap | Turunkan isi ke `#eff4ef` (`opacity 0.92–0.95`), jaga *glow* `screen` di `0.22–0.36`, kontras dengan rambut hitam `#050606` dan vignette `#030404` |
| 6 | **Latar terlihat datar satu lapis** | Semua elemen dinding, properti, dan tokoh berada pada faktor *parallax* `1.0×` yang sama | Pisahkan BG (`0,3×`), bayangan (`0,65×`), MG (`1,0×`), dan bingkai FG (`1,35×`) meski di interior kecil |
| 7 | **Kamera terkunci 0%** | Lupa membungkus adegan di `<CameraRig />` saat dialog panjang | Pasang minimal *push-in* `3–6%` + *handheld micro-sway* (`±2–4 px`, `±0,2°`) di setiap shot |
| 8 | **Flicker cahaya berlebihan seperti strobo** | Amplitudo *flicker* terlalu ekstrem (`0.3–1.2`) atau memakai `Math.random()` tiap frame | Batasi *flicker* normal di `0.86–1.04` memakai penjumlahan 2–3 gelombang sinus halus; drop besar hanya saat lentera padam |
| 9 | **Kontur tokoh berubah antar-shot / episode** | Menggambar ulang path tokoh secara manual di tiap adegan tanpa acuan tinggi/bahu | Kunci seluruh path SVG, tinggi px, bahu, dan proporsi di berkas tunggal `src/data/characters.ts` |
| 10 | **Audio ambience / musik menutupi VO atau kliping** | Ambience terlalu keras (`>-18 dB`), tidak ada *ducking*, atau *limiter* puncak tidak dipasang | Set ambience `-24` s.d. `-30 dB`, aktifkan *ducking* `-6` s.d. `-10 dB` saat VO bicara, kunci target `-14` s.d. `-16 LUFS` & peak `≤ -1.0 dBTP` |
| 11 | **Gaya melenceng ke skill lain / campur palet** | Memakai kotak subtitle, mencampur Varian A/B/C, mencampur palet dual-tone navy+amber dengan gedek/teal-charcoal dalam 1 ruang, atau mencampur rim natural & konsisten tanpa alasan cahaya | Kunci **tanpa kotak subtitle**, pilih satu varian (A, B, atau C), satu palet per lokasi, dan satu mode *rim light* per video |
| 12 | **Render sangat lambat / memori penuh** | Terlalu banyak `feGaussianBlur` besar, `feTurbulence` tiap frame, rekursi Droste >3 lapis, atau ratusan partikel SVG | Ganti blur besar dengan gradien radial/multi-stroke, batasi Droste `2–3` lapis, pakai 1 tile `grain_512.png`, partikel `≤35`, render per *chunk* >2 menit |
| 13 | **Kamar modern terasa terlalu statis** | Menganggap ruang tidur modern cukup menampilkan ketikan tangan saja sementara lingkungan diam total | Wajib hidupkan Lapis 3: jam dinding berdetak `6°/dtk`, tirai bergoyang, pantulan cyan layar berkedip halus, uap mug naik, dan daun tanaman goyang mikro |
| 14 | **Layar portal jadi iklan AI / Droste kabur** | Menampilkan logo/nama AI di UI layar, mempromosikan tools di naskah, atau memakai zoom linear (>3 lapis rekursi) | Gunakan UI chat generik tanpa merek, cerita horor murni (atau variasi non-AI seperti CCTV/video call), dan zoom eksponensial `2–3` lapis aman |

### 14.2 Larangan Mutlak & Catatan Jujur Referensi Modern
- **Catatan jujur sumber visual modern**: referensi visual kamar modern + laptop yang menjadi dasar varian dual-tone dan teknik layar-sebagai-portal pada aslinya merupakan demo/iklan kemampuan skill. Skill ini **hanya mengadopsi bahasa visual, pencahayaan dual-tone biru malam + amber, dan teknik penceritaan horornya** — seluruh hasil produksi wajib berupa **cerita horor fiksi orisinal**, BUKAN iklan skill/produk.
- **Dilarang membuat video diam / *slideshow***: nol segmen beku `>1 detik` (kecuali *blackout* disengaja `≤0,7 dtk`), nol kamera terkunci `0%`, nol *rim light* terlepas dari sendi.
- **Dilarang animasi 24fps penuh ala anime atau gerak kartun memantul** (*squash-and-stretch*, *bounce/elastic*, *lip-sync* mulut kartun).
- **Dilarang meniru tokoh, cerita, nama, judul, premis persis, dialog, atau akun kreator referensi maupun kreator lain**; seluruh cerita, tokoh, aturan, dan contoh wajib orisinal kecuali pengguna memberi naskahnya sendiri.
- **Dilarang menampilkan *gore* eksplisit**, darah berlebihan, atau wajah fotorealistik/AI di dalam siluet.
- **Dilarang memasang merek/logo/nama platform AI di layar laptop maupun naskah**, CTA bio/link promosi, watermark pihak ketiga, handle akun orang lain, rujukan akun/sumber referensi, stiker emoji, atau kotak subtitle.
