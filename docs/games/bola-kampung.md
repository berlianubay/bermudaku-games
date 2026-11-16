# Bola Kampung: arah desain

> Arah dari pemilik (12 November 2026): game browser orisinal untuk Bermudaku Games. Sepak bola 3 lawan 3 di
> lapangan tanah kampung pada sore hari. Gawang dari dua pasang sandal, tanpa kiper. Bola plastik ringan yang
> sedikit memantul. Lapangan dikelilingi pagar bambu dan tembok rumah, jadi bola memantul di pinggir kecuali masuk
> gawang. Pemain mengendalikan satu anak (biru); kawan dan lawan dikendalikan AI; tiga lawan bertingkat. Tanpa nama
> klub, liga, atau pemain sungguhan. Semua gambar digambar dengan Canvas 2D.

Design Read: game olahraga satu layar untuk pemain portal (laptop dan HP), dengan bahasa visual ilustrasi kampung
sore yang hangat dan papan skor kapur, dial ENERGY 2 / RHYTHM 1 / MOTION 2.

## Identitas

Lapangan tanah sepulang sekolah: tanah kering kemerahan dengan rumput liar di pinggir yang jarang diinjak, garis
tengah dan lingkaran yang digores dengan ranting, satu atau dua genangan sisa hujan semalam. Di atas ada tembok rumah
berjendela dan berpintu tempat anak-anak lain duduk menonton; di kiri, kanan, dan bawah pagar bambu. Gawangnya dua
pasang sandal jepit di tiap ujung. Anak-anak main tanpa alas kaki.

Motif identitas: **sandal jepit sebagai tiang gawang**. Sandal di gawangmu bertali biru (sandal tim kamu), sandal di
gawang lawan bertali warna kaos lawan. Sandal digambar lebih besar dari ukuran sebenarnya (0,78 m, minimal 17 px)
karena ia benda yang paling perlu ditemukan mata. Aturan kampung ikut jadi mekanik: **ketinggian**. Bola yang lewat di
antara sandal lebih tinggi dari pinggang (1 m) tidak dihitung, persis seperti perdebatan di lapangan kampung.

Tim kamu: **Anak Gang Kenari** (Bayu, Ucup, Dimas), kaos biru polos. Lawan, semuanya rekaan:

1. **Anak Gang Melati**, anak gang sebelah. Kaos kuning bergaris cokelat (Tole, Ipul, Gilang).
2. **Karang Taruna RW 05**, kakak-kakak karang taruna. Kaos hijau bergaris krem (Mas Anton, Mas Wawan, Mas Eko).
3. **Juara Tujuhbelasan**, juara lomba bola tujuhbelasan tahun lalu. Kaos merah bergaris putih (Bagas, Rizki, Ilham).

Kaos lawan selalu bergaris dan kaosmu polos, jadi dua tim dibedakan oleh pola, tidak hanya warna. Anak yang kamu
kendalikan ditandai lingkaran di tanah dan segitiga di atas kepala.

## Kepribadian

Seperti kakak yang menonton dari atas tembok: petunjuk muncul hanya saat perlu dan singkat ("Ketinggian! Bola lewat
di atas pinggang, jadi tidak dihitung."). Pertandingan berakhir dengan "Bubar! Sudah sore, waktunya pulang mandi."
Kekalahan dijelaskan dengan sebab yang dihitung dari pertandingan itu dan satu saran yang bisa langsung dicoba.

## Palet

Antarmuka (panel, tombol, dialog, lembar hasil):

| Peran | Terang (sore) | Gelap (habis magrib) |
|---|---|---|
| Latar halaman dan pita kendali | `#F1E4CC` krem tanah liat | `#15110D` cokelat malam |
| Kertas (petunjuk, hasil, dialog) | `#FFFAF0` | `#241D17` |
| Tinta | `#2A1C12` | `#F3E8D8` |
| Tinta pendamping | `#66482F` | `#CDB79F` |
| Garis kontrol | `#8C6A4F` | `#A08770` |
| Papan skor (papan tulis) | `#213A2D`, bingkai kayu `#7A5534` | `#1A3024`, bingkai `#5E412A` |
| Kapur, kapur pudar | `#F4F1E6`, `#C3CDBD` | sama |
| Aksen tunggal: biru kaosmu | `#1C5A9C` (teks di atasnya `#FFFFFF`) | `#8EC2F0` (teks `#0D2236`) |

Tiga warna inti (krem tanah liat, cokelat tinta, hijau papan tulis) ditambah satu aksen biru. Alasan:

- Krem dan cokelat diambil dari tembok kapur dan tanah lapangan, jadi panel terasa satu bahan dengan dunianya.
- Papan skor dibuat sebagai papan tulis kapur, seperti papan skor lomba tujuhbelasan di balai RW. Ia benda, jadi
  warnanya sama di kedua tema. Angka skor tiap tim ditulis dengan "kapur" warna kaosnya: biru muda `#A6D0F7` untukmu,
  kuning `#F2D27C` / hijau `#B4E2A5` / merah muda `#F7B0A4` untuk lawan. Warna kapur lawan adalah identitas lawan,
  bukan warna antarmuka, dan hanya muncul di angka skornya.
- Biru adalah lawan warna tanah jingga-cokelat, jadi semua yang berarti "milikmu" langsung ditemukan mata: kaosmu,
  sandal gawangmu, penanda anak yang kamu kendalikan, tombol Tendang, isi meteran tenaga, garis atas lembar hasil dan
  dialog, tombol utama. Di tempat lain biru tidak dipakai.

Dua tema karena portal mengisi `data-theme` dan game ini juga dimainkan malam hari di HP. Tema mengikuti
`prefers-color-scheme` dan dikalahkan oleh `data-theme="light|dark"` pada `<html>`. Tema gelap bukan sekadar dibalik:
lapangan menjadi tanah magrib, dua bohlam menyala di tembok dengan terang yang jatuh ke lapangan, jendela rumah
menyala, dan garis tepi anak-anak menjadi krem seperti tersorot bohlam.

Warna dunia (isi, bukan antarmuka): tanah `#C99A69` / `#B48552` / `#D8B083`, goresan ranting `#8E6440`, rumput
`#7E8C45` / `#5F6E2E`, bambu `#CFA65E` bergaris `#7C5A2A`, tembok `#EAD9BD`, genangan `#7E8D88` bertepi `#B5BDB0`,
bola plastik putih `#FBF6EC` berpita merah `#D04030`, kaos biru `#2F6DB4`, kuning `#E0AE38`, hijau `#3E8A4E`, merah
`#C63A2D`. Magrib: tanah `#5C4533`, cahaya bohlam `rgba(255, 199, 120, .26)`.

### Kontras (dihitung dengan rumus WCAG lewat Node, mode `kontras` skrip uji)

| Pasangan | Terang | Gelap |
|---|---|---|
| Kapur di papan skor (jam) | 10,87:1 | 12,45:1 |
| Kapur pudar di papan (nama tim) | 7,49:1 | 8,57:1 |
| Skor Kenari, kapur biru | 7,60:1 | 8,70:1 |
| Skor Melati / RW 05 / Juara 17-an | 8,36 / 8,41 / 6,85:1 | 9,57 / 9,63 / 7,84:1 |
| Garis tombol papan (Lawan, Cara main) vs papan | 7,49:1 | 8,57:1 |
| Tinta di latar | 13,12:1 | 15,52:1 |
| Tinta pendamping di latar (petunjuk papan ketik) | 6,60:1 | 9,72:1 |
| Tinta di kertas (petunjuk, hasil, dialog) | 15,85:1 | 13,73:1 |
| Tinta pendamping di kertas (saran, catatan) | 7,97:1 | 8,61:1 |
| Teks di tombol biru (Tendang, tombol utama) | 7,02:1 | 8,56:1 |
| Tombol biru vs latar / kertas (min 3:1) | 5,58 / 6,75:1 | 9,95 / 8,81:1 |
| Garis kontrol vs latar / kertas | 3,90 / 4,71:1 | 5,54 / 4,90:1 |
| Kenop stik (tinta) vs kertas | 15,85:1 | 13,73:1 |
| Cincin fokus vs latar | 13,12:1 | 15,52:1 |
| Cincin fokus lapangan vs tanah | 6,53:1 | 7,37:1 |
| Tepi penanda anakmu vs tanah | 6,53:1 (tinta) | 7,37:1 (krem) |
| Garis tepi anak vs tanah / tanah terang | 6,53 / 8,21:1 | 6,42 / 5,29:1 (krem) |
| Bola: garis tinta vs tanah (terang); bola putih vs tanah (gelap) | 6,53 / 8,21:1 | 7,58 / 6,25:1 |

Biru penanda (`#1C5A9C`) di atas tanah terang hanya 2,77:1, jadi penanda selalu diberi tepi tinta (terang) atau krem
(gelap). Garis tinta anak-anak tenggelam di tanah magrib (2,07:1), karena itu tema gelap memakai tepi krem.

## Tipografi

- Judul, angka skor, jam, spanduk GOL, judul dialog dan lembar hasil: **Shantell Sans** 700/800. Huruf yang dirancang
  dari tulisan tangan spidol; angkanya tegak dan besar sehingga terbaca seperti skor yang ditulis kapur di papan.
  Sempat dicoba Gochi Hand, tetapi angkanya bergaya lama (kecil, "0" seperti huruf o), jadi skor sulit dibaca.
  Belum dipakai game lain di portal.
- Teks dan tombol: **Plus Jakarta Sans**, nyaman untuk bahasa Indonesia dan sama dengan keluarga game lain di portal.

## Tata letak

Lapangan selalu terlihat utuh, tanpa kamera yang bergeser, supaya posisi kawan dan lawan terbaca sekaligus. Tanah
digambar dari atas; anak-anak, bola, dan penonton digambar tegak (tampak tiga perempat) dan diurutkan dari belakang
ke depan.

- **HP tegak (375x690)**: lapangan diputar, gawangmu di bawah, kamu menyerang ke atas. Papan skor kapur di atas
  (62 px): nama dan skor kedua tim mengapit jam, lalu tombol Lawan dan Cara main. Judul disembunyikan secara visual
  karena nama game sudah ada di bilah portal (tetap terbaca pembaca layar). Pita kendali di bawah (140 px): stik di
  bawah jempol kiri, tombol Oper/Rebut (68 px) dan Tendang/Ganti (84 px) di bawah jempol kanan. Yang digambar
  16,8 x 28,15 m (lapangan ditambah pagar 0,4 m, tembok dan penonton 1,75 m di atas), skala 17,0 px/m.
- **Layar mendatar (1280x670, HP mendatar)**: lapangan mendatar di tengah, gawangmu di kiri, menyerang ke kanan. Stik
  di ruang kosong kiri bawah, tombol aksi di ruang kosong kanan bawah; ruang samping minimal 136 px. Bila ruang kiri
  cukup lebar (150 px dan tinggi layar 520 px), petunjuk papan ketik tampil di atas stik. Skala 33,0 px/m di 1280x670
  dan 15,6 px/m di 690x375.
- Tinggi anak di layar `1,3 x skala` dibatasi 24 sampai 48 px; bola berjari-jari minimal 4,5 px. Bola dan anak
  digambar lebih besar dari ukuran fisiknya supaya tetap terbaca di HP.
- Petunjuk menempel di tepi atas lapangan; lembar hasil di tengah atas, di atas lapangan.

Dial: ENERGY 2 / RHYTHM 1 / MOTION 2

RHYTHM 1 disengaja: satu layar permainan dengan satu fokus (bola dan anak yang kamu kendalikan). MOTION 2 karena lari,
tendangan, pantulan bola, dan perayaan gol adalah isi permainan.

## Gerak

- Inti (tidak pernah dimatikan): lari dan ayunan kaki anak, bola menggelinding dan memantul, julur kaki saat Rebut,
  anak tersandung, pencetak gol berlari mengangkat tangan.
- Hias (dimatikan oleh `prefers-reduced-motion`): debu saat menendang dan merebut, riak genangan, penonton melompat
  saat gol, spanduk GOL yang membesar. Saat gerak dikurangi, penonton tetap mengangkat tangan tanpa melompat dan
  spanduk langsung tampil penuh.

## Aturan permainan

1. Satu babak 120 detik. Jam berhenti saat gol dirayakan (2,3 detik) dan saat sepak mula (0,8 detik).
2. Gol bila bola melewati garis di antara dua pasang sandal (lebar 2,6 m) ke arah luar lapangan dan tingginya di
   bawah 1 m. Di atas itu "ketinggian": tidak dihitung, bola memantul di tembok di belakang gawang.
3. Tidak ada bola keluar. Pagar dan tembok memantulkan bola (koefisien 0,6). Garis gawang 0,55 m di depan tembok.
4. Sesudah gol, tim yang kebobolan sepak mula dari tengah. Pertandingan pertama dimulai oleh tim kamu, saat kendali
   pertama ditekan.
5. Lawan berikutnya mau bertanding setelah kalian menang. Seri tidak membuka lawan baru.
6. Kemajuan: `localStorage` kunci `bola-kampung:kemajuan` berisi `{ terbuka, terakhir, gaya, rekor: { n: { menang,
   seri, kalah, terbaik: [gol kami, gol lawan] } } }`, dibungkus `try/catch`. Bila penyimpanan ditolak, game tetap
   jalan dan lembar hasil memberi tahu bahwa rekor tidak tersimpan.
7. Dialog Cara main dan Pilih lawan menjeda permainan; Escape atau klik di luar kotak menutupnya. Memilih lawan
   memulai pertandingan baru.
8. Gaya tim (di dialog Lawan): **Seimbang**, satu kawan tetap jaga di belakang saat menyerang; **Serbu**, dua kawan
   ikut naik.

## Kendali

| Aksi | Papan ketik | Sentuh dan tetikus |
|---|---|---|
| Gerak 8 arah | panah atau WASD | stik di kiri bawah (analog, zona mati 18%) |
| Oper (memegang bola) / Rebut (tidak) | J atau Z | tombol kiri |
| Tendang, tahan lalu lepas (memegang bola) / Ganti (tidak) | K, X, atau Spasi | tombol kanan |

- Label tombol berganti sesuai keadaan (Oper/Rebut, Tendang/Ganti); bila bola lepas dan kurang dari 1,3 m, tombol
  berlaku seperti memegang bola (oper atau tembak langsung).
- Sentuhan: tiap jari dicatat lewat `pointerId`, jadi stik dan tombol aksi bisa ditekan bersamaan. Pangkal stik
  pindah ke titik jari; dengan tetikus kenop diseret dari pangkal tetap. Tombol aksi yang terfokus menerima Spasi
  atau Enter sebagai tekan-tahan. Klik pembaca layar (tanpa tahan) memberi satu tekanan pendek.
- Huruf papan ketik pada tombol aksi disembunyikan di layar sentuh (`pointer: coarse`).
- Kendali pindah sendiri ke anak terdekat dengan titik bola 0,3 detik ke depan saat bertahan atau bola lepas, dengan
  jeda 0,55 detik dan bias 1,2 m untuk anak yang sedang dikendalikan supaya tidak berkedip. Saat kawan menerima
  operanmu, kendali langsung pindah kepadanya; tanpa masukan, ia berlari sendiri ke lintasan bola.
- Meteran tenaga muncul di atas anakmu saat mengisi. Bila anakmu menghadap gawang (dalam 35 derajat), meteran diberi
  garis tanda: tenaga terbesar yang bolanya masih di bawah pinggang dari jarak itu.

## Model fisika dan angka kalibrasi

Satuan meter dan detik, langkah tetap 1/120 detik di dalam `requestAnimationFrame`, semua acak memakai benih per
pertandingan (uji memakai benih tetap, jadi urutan masukan yang sama memberi hasil yang sama).

**Lapangan**: 26 x 16 m. Anak berjari-jari 0,3 m, bola 0,11 m. Genangan per lawan (elips): Melati satu
(9,6; 11,3; 1,7 x 1,05 m), RW 05 satu (16,6; 4,6; 2,0 x 1,2 m), Juara 17-an dua (8,6; 4,7) dan (17,6; 11,4), 1,5 x 1,0 m.

**Anak**: lari 5,0 m/s (AI lawan 4,3 / 4,7 / 4,95), menggiring 4,3 m/s, percepatan 24 m/s², di genangan 0,7 x.
Saat mengisi tenaga lajunya 0,6 x.

**Bola plastik**:

| Keadaan | Perlambatan |
|---|---|
| Menggelinding di tanah | `1,4 + 0,3 v` m/s² (dari 10 m/s berhenti setelah 15,5 m; dari 21 m/s setelah 43,5 m) |
| Di genangan | `9 + 2,6 v` m/s² |
| Melayang | `0,1 v` m/s², gravitasi 9,8 |
| Memantul di tanah | sisa 0,56 laju tegak, laju datar 0,9 x; di bawah 1,1 m/s berhenti memantul |
| Memantul di pagar | 0,6 x laju tegak lurus, 0,92 x laju sejajar |

Saat melayang lebih dari 7 m/s bola membelok sedikit ke satu sisi (`goyang x v² x 0,0032` m/s², `goyang` acak -1
sampai 1 tiap tendangan, 0,35 x untuk tendangan pelan). Ini membuat tembakan keras dari jauh kurang pasti, seperti
bola plastik yang ringan.

**Menggiring**: bola tidak menempel. Selama bola dalam jangkauan 0,55 m dan ada di belakang atau kurang dari 0,42 m di
depan kaki (atau lebih lambat dari anaknya), kaki menyentuh bola: laju bola `1,2 x laju anak + 0,5` m/s ke arah lari,
dengan koreksi samping 2,5 x, lalu jeda sentuhan 0,16 detik. Hasilnya bola berjalan 0,3 sampai 0,65 m di depan kaki.
Saat anak diam, bola dijinakkan ke titik 0,42 m di depan kakinya. Kepemilikan lepas bila bola lebih dari 1,25 m.

**Menjinakkan**: bola di bawah 0,55 m dalam jangkauan 0,55 m bisa dijinakkan bila laju relatifnya paling besar
9,5 m/s (pemain), 7,5 / 9 / 10,5 m/s (lawan), dikali 0,8 bila bola di atas 0,2 m. Sisa laju relatif 4%. Versi awal
menyisakan 15% dan menghasilkan banyak gol bunuh diri: bola yang dijinakkan bek tetap menggelinding ke gawangnya
sendiri sebelum AI sempat berbalik. Bola lebih cepat memantul di badan (sampai tinggi 1,25 m, sisa 0,4).

**Merebut**:

- Rebutan pasif: lawan yang berdiri kurang dari 0,45 m dari bola dan 0,12 m lebih dekat daripada penggiringnya
  mengambil bola, paling cepat 0,4 detik sesudah bola terakhir berpindah kaki.
- Rebut (julur kaki): 0,22 detik meluncur 1,6 x laju lari, mengenai bola dalam 0,8 m. Peluang kena 0,75 (pemain),
  0,45 / 0,55 / 0,55 (lawan), 0,62 (kawan AI). Bila bola terlindung badan penggiring (bola di sisi jauh, kosinus
  kurang dari -0,35) julur kaki selalu gagal. Gagal atau meleset: tersandung 0,38 sampai 0,48 detik. Berhasil:
  penggiring tersandung 0,42 detik, bola dicolek 4,2 m/s; dalam 7 m dari gawang sendiri arah colekan dibelokkan ke
  samping. Jeda antar-Rebut 0,9 detik.
- Versi awal tanpa peluang meleset dan tanpa jeda rebutan: bot pemain kehilangan bola 23 sampai 34 kali per
  pertandingan; sekarang sekitar 5 / 11 / 15 kali melawan lawan 1 / 2 / 3.

**Menendang**: laju `7 + 14 x tenaga` m/s, sudut naik `0,4 + 6 x tenaga²` m/s, tenaga penuh dalam 0,85 detik.
Tenaga aman (bola masih di bawah 0,94 m saat tiba) dan laju tembakannya:

| Jarak ke gawang | 3 m | 5 m | 6 sampai 10 m | 12 m | 16 m | 20 m |
|---|---|---|---|---|---|---|
| Tenaga aman | 1,00 | 0,84 | 0,80 | 0,84 | 0,90 | 0,96 |
| Laju | 21,0 | 18,8 | 18,2 | 18,8 | 19,6 | 20,4 m/s |
| Tinggi bila tenaga penuh | 0,85 | 1,30 | 1,47 sampai 1,98 | 2,09 | 2,00 | 1,49 m |

Bantuan bidik: bila menghadap gawang (35 derajat), bola diarahkan ke titik perpotongan arah hadap dengan garis gawang,
dijepit 0,32 m di dalam tiap sandal. Simpangan `0,012 + 0,03 tenaga² + 0,025` (bila lawan dalam 1,5 m) radian.

**Mengoper**: sasaran = kawan dalam kerucut 50 derajat dari arah hadap (bonus 2,5), selain itu yang lorongnya paling
bersih dan paling bebas. Penerima diramal 0,35 detik ke depan. Laju awal dipilih supaya bola tiba sekitar 3,5 m/s:
5,9 m/s untuk 4 m, 8,9 m/s untuk 10 m, 10,6 m/s untuk 14 m (5 sampai 15 m/s). Simpangan 0,03 rad (pemain).

## AI

Tiap anak AI memutuskan ulang tiap `reaksi x (0,75 sampai 1,25)` detik; di antara keputusan ia berlari ke tujuannya.
Peran tim diperbarui tiap 0,1 detik:

- **Bola dipegang tim sendiri**: pemegang bola memilih tembak, oper, atau giring. Tembak bila dalam `jarakTembak`,
  sudut tidak terlalu menyamping, dan salah satu dari tiga titik bidik (tengah, 0,8 m kiri, 0,8 m kanan) punya celah
  lebih dari 0,65 m dari lawan (atau jarak kurang dari 3 m); tenaga = tenaga aman - 0,04 + simpangan. Oper bila
  ditempel (lawan dalam 1,5 m) dan ada kawan berlorong bersih, atau bila nilai kawan lebih tinggi dari nilai giring
  ditambah `ambangOper`. Giring: dari 16 arah dipilih yang paling maju ke gawang, paling jauh dari lawan (ramalan 0,25
  detik), tidak menabrak pagar atau genangan. Kawan tanpa bola: **depan** (6,5 m di depan bola, sisi lain lapangan)
  dan **dukung** (sejajar bola, 4,5 m ke samping), masing-masing mencari ruang kosong di kisi 3 x 3 berjarak 2,4 m
  (jauh dari lawan, lorong operan bersih, tidak menumpuk dengan kawan); **jaga** (gaya Seimbang) berdiri 8 m di
  belakang bola, tidak lewat 42% lapangan, dan menempel penyerang lawan yang paling maju.
- **Bola dipegang lawan**: satu anak **tekan**, berdiri 0,95 m di sisi gawang sendiri dari titik bola yang diramal
  `antisipasi` detik ke depan, dan menjulurkan kaki dengan peluang `rebut` tiap keputusan bila bola dalam 1,2 m (lawan
  yang `lindung` menahan diri bila bola terlindung). Penyerang lain dikawal mulai dari yang paling dekat ke gawang
  sendiri: berdiri 1,3 m di sisi gawang, digeser 35% ke arah bola untuk memotong operan. Satu anak **tutup** berdiri
  di garis bola ke gawang sendiri, `0,42 x jarak` dibatasi 1,5 sampai 4,2 m dari gawang. Tanpa kiper, dialah yang
  membuat tembakan mengenai badan.
- **Bola lepas**: anak dengan waktu sergap tercepat mengejar titik pertemuan pada ramalan lintasan bola (2,5 detik,
  langkah 0,05 detik). Sisanya bersiap menyerang bila timnya lebih dulu sampai, atau bertahan.
- Penerima operan berlari ke lintasan bola selama 1,6 detik.

| Parameter | Melati | RW 05 | Juara 17-an | Kawanmu |
|---|---|---|---|---|
| Lari (m/s) | 4,3 | 4,7 | 4,95 | 5,0 |
| Reaksi (s) | 0,36 | 0,25 | 0,17 | 0,22 |
| Peluang Rebut / kena | 0,16 / 0,45 | 0,38 / 0,55 | 0,42 / 0,55 | 0,40 / 0,62 |
| Jinakkan sampai (m/s) | 7,5 | 9 | 10,5 | 9,5 |
| Simpangan oper / tembak (rad) | 0,14 / 0,09 | 0,08 / 0,06 | 0,045 / 0,05 | 0,06 / 0,05 |
| Simpangan tenaga | 0,20 | 0,12 | 0,06 | 0,10 |
| Jarak tembak (m) | 8,5 | 9,5 | 10,5 | 10 |
| Teliti lorong / hindar saat giring | 0,5 / 0,35 | 1 / 0,7 | 1,4 / 1 | 1 / 0,8 |
| Antisipasi (s) | 0 | 0,15 | 0,3 | 0,15 |
| Ciri | bergerombol: dua anak menekan, menyerang menempel bola | satu penutup gawang | menekan berdua jauh dari gawangnya; gaya Serbu bila kalah dan sisa waktu < 50 detik | ikut gaya pilihanmu |

## Sebab kekalahan (dan seri)

Dipilih yang bobotnya terbesar; seri diawali "Satu gol lagi sudah cukup."

| Sebab | Kapan | Saran |
|---|---|---|
| Serangan balik | minimal 2 gol lawan dan setengahnya terjadi kurang dari 9 detik sesudah tim kamu kehilangan bola saat dua anak di daerah lawan | gaya Serbu: pilih Seimbang; gaya Seimbang: jangan menggiring terlalu lama di depan, oper atau tembak |
| Gol bunuh diri | setengah atau lebih gol lawan masuk dari kaki anakmu sendiri | sapu ke samping arah pagar, jangan ke tengah |
| Ketinggian | 2 kali atau lebih, dan tidak kurang dari tembakan yang masuk | lepas Tendang sebelum garis tanda |
| Direbut saat menggiring | 6 kali atau lebih | oper sebelum ditempel, atau lindungi bola dengan badan |
| Operan dipotong | minimal 3 dan 40% operan | hadapkan anak ke kawan yang bebas; lihat lingkaran putus-putus |
| Jarang menembak | 2 tembakan atau kurang | tembak dari sekitar sepuluh langkah bila tidak ada lawan di depan bola |
| Tembakan jauh meleset | 3 atau lebih dari jarak lebih dari 12 m | giring lebih dekat, tembak dengan tenaga sedang |
| Tembakan kena badan | 4 kali atau lebih | geser ke samping sampai garis tembak bersih |
| Lainnya | penguasaan bola lawan 55% atau lebih, atau peluang | rebut dari arah gawang sendiri / berdiri di garis bola ke gawang |

Gol dicatat untuk penyentuh sengaja terakhir (tendang, giring, jinakkan, colek); bola yang hanya memantul di badan
tidak mengubah pencetak. Tembakan yang membelok di badan lawan lalu masuk tetap gol penendangnya.

## Hasil kalibrasi

Bot pemain (konstanta `BOT` di `alat/uji-bola-kampung.mjs`) hanya memakai masukan yang juga dimiliki pemain (arah stik, Oper/Rebut,
Tendang/Ganti), memutuskan tiap 0,1 detik: kejar bola, giring menjauhi lawan dan pagar, oper ke depan atau samping bila
ditempel, tembak bila jarak kurang dari 10,5 m dengan sisi gawang terbuka (atau kurang dari 6,5 m), dengan tenaga
`0,92 x tenaga aman +- 0,08`, tekan Rebut bila bola lawan dalam 1,05 m (peluang 0,6). Dua kawannya AI bawaan.
Benih pertandingan 700 ke atas.

| Lawan | Gaya | Menang / seri / kalah (dari 16) | Rata-rata gol | Tembakan (masuk, kena badan) | Direbut |
|---|---|---|---|---|---|
| Melati | Seimbang | 16 / 0 / 0 | 5,5 - 0,9 | 5,8 (3,9; 0,6) | 5,7 |
| Melati | Serbu | 16 / 0 / 0 | 4,7 - 0,8 | 6,9 (3,6; 1,1) | 4,9 |
| RW 05 | Seimbang | 10 / 3 / 3 | 2,2 - 1,3 | 6,1 (0,6; 4,4) | 10,7 |
| RW 05 | Serbu | 7 / 2 / 7 | 1,7 - 1,7 | 5,2 (0,4; 3,6) | 10,3 |
| Juara 17-an | Seimbang | 6 / 0 / 10 | 1,8 - 2,6 | 3,9 (0,6; 2,9) | 14,7 |
| Juara 17-an | Serbu | 0 / 3 / 13 | 1,1 - 3,2 | 3,5 (0,1; 2,9) | 14,5 |

"Masuk" hanya menghitung tembakan yang tercatat sebagai tembakan; gol hasil giring sampai lewat garis atau bola yang
membelok tidak masuk hitungan itu, jadi angka gol lebih besar. Melati sengaja mudah: lawan pertama untuk belajar
kendali. Melawan Juara 17-an, gaya Serbu dihukum serangan balik. Lawan 3 dilunakkan satu kali di akhir (peluang Rebut
0,5 ke 0,42, kena 0,62 ke 0,55) karena bot hanya menang 1 dari 12.

Simulasi AI lawan AI (tim kamu dimainkan AI kawan bawaan, 32 pertandingan): Melati 32 / 0 / 0 (7,8 - 1,8 gol),
RW 05 22 / 4 / 6 (5,2 - 3,2), Juara 17-an 6 / 3 / 23 (3,6 - 5,1). Tim AI penuh lebih kuat dari bot pemain melawan RW 05
karena pemegang bola AI memilih oper dan tembak lebih baik dari bot; melawan Juara 17-an keduanya lebih sering kalah.

Sebab kekalahan yang muncul pada bot hampir selalu "Bola direbut darimu N kali saat menggiring", karena bot memang
jarang mengoper (4 sampai 13 operan per pertandingan). Untuk pemain yang lebih sering mengoper, sebab lain
punya peluang terpilih. Urutan bobot sebab di tabel atas belum diuji dengan pemain sungguhan.

Perjalanan kalibrasi: versi awal menghasilkan sekitar 12 gol per pertandingan AI lawan AI dan bot pemain direbut 23
sampai 34 kali. Yang diubah: rebutan pasif dipersempit dan diberi jeda, julur kaki diberi peluang meleset, penekan
menjaga jarak 0,95 m, AI menembak hanya bila celahnya 0,65 m, sisa laju saat menjinakkan 4%, Melati diberi penutup
gawang, RW 05 dan Juara 17-an diperlambat dan dibuat lebih jarang merebut.

## Kait uji

`window.__bolaKampung`:

- `keadaan()`: status (`siap`, `main`, `gol`, `sepakMula`, `bubar`, `selesai`), lawan, namaLawan, gaya, skor, waktu,
  sisa, tegak, skala, bola (posisi, laju, tinggi, pemilik), pemain (tim, nama, posisi, laju, hadap, peran AI, jatuh,
  rebut, mengisi, tenaga), kendali (indeks anak yang dikendalikan), label tombol, daftar gol (pencetak, waktu, bunuh
  diri, serangan balik), stat, hasilTampil, judulHasil, sebab, saran, kemajuan, gerakHias, petunjuk, fokus,
  `tenagaAman(jarak)`.
- `masukan({ x, y, a, b })` (arah layar -1..1 seperti stik; a/b true = tombol ditahan), `maju(detik)`,
  `jalankan([{ lama, x, y, a, b }])`, `kendaliUji(true)` (waktu nyata berhenti memajukan simulasi), `benih(n)`,
  `mulaiLawan(n)`, `bukaSemua()`, `hapusKemajuan()`, `aturGaya('seimbang' | 'serbu')`, `taruhBola(x, y, vx, vy, vz, z)`,
  `taruhPemain(i, x, y)`, `kendalikan(i)`, `aturWaktu(t)`, `autopilot(param | null)`,
  `simulasi(n, nomorLawan, { bot, gaya, benih })` (banyak pertandingan AI lawan AI tanpa gambar), `layar(x, y)`
  (meter ke piksel), `bekukan(bool)`, `modeKartu(bool)`, `contohKartu()`.
- Gambar kartu 480x480: buka di viewport 480x480 dengan tema terang, panggil `window.__bolaKampung.contohKartu()`,
  tunggu satu bingkai, lalu tangkap layar. Hasilnya mulut gawang Juara Tujuhbelasan dari dekat (40 px/m): Bayu baru
  menendang, bola melayang ke antara dua pasang sandal bertali merah, Bagas berkaos merah-putih terlambat menjulurkan
  kaki, Rizki berlari menutup gawang, Ucup dan Dimas menyusul, genangan di kanan bawah, dan penonton di atas tembok
  mengangkat tangan. Panel, tombol, dan penanda kendali disembunyikan; simulasi dibekukan.

Skrip uji: `alat/uji-bola-kampung.mjs` di scratchpad sesi (mode `lengkap`, `kalibrasi`, `kontras`, `kartu`); bot pemain
ada di dalam skrip yang sama.
