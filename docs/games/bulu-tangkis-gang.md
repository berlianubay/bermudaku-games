# Bulu Tangkis Gang: arah desain

> Arah dari pemilik (12 November 2026): game browser orisinal untuk Bermudaku Games. Bulu tangkis satu lawan satu
> di gang kampung pada malam hari, dilihat dari samping. Lapangan jalan gang bergaris kapur, net tali rafia di antara
> dua tiang, diterangi lampu jalan. Angin membuat kok melenceng; arah dan kekuatannya terlihat dari sesuatu di adegan
> dan berubah tiap beberapa reli. Fisika kok yang terasa benar, pukulan yang jelas bedanya, tiga lawan AI rekaan,
> skor reli poin. Tanpa nama pemain, merek, atau turnamen sungguhan. Semua gambar digambar dengan Canvas 2D.

Design Read: game olahraga aksi satu layar untuk pemain portal (laptop dan HP), dengan bahasa visual ilustrasi
kampung malam yang hangat di bawah lampu jalan, dial ENERGY 2 / RHYTHM 1 / MOTION 2.

## Identitas

Malam di gang sempit: deret rumah berdinding kapur dan bergenteng, jendela yang sebagian menyala, tiang listrik beton
dengan lampu jalan yang menggantung di atas net, kabel yang melengkung, bendera plastik merah putih yang melintang di
atas gang, dan di kejauhan menara masjid, tandon air, serta pohon kelapa. Lapangannya hanya jalan bergaris kapur
putus-putus (11 m), netnya jaring rafia dengan tali merah di antara dua tiang bambu. Di seberang gang ada jemuran:
sarung kotak-kotak dan kaos, yang menjadi penunjuk angin.

Motif identitas: **kapur**. Garis lapangan digambar sebagai goresan kapur yang tidak rata, lingkaran jangkauan di
sekitar kok adalah lingkaran kapur putus-putus, label pukulan ditulis putih dengan lis tinta, dan angka skor serta
judul memakai huruf tangan Kalam, seperti skor yang ditulis kapur di papan pos ronda.

Tokoh (semua rekaan, digambar dengan bentuk sederhana bergaris tinta):

- **Kamu**: kaos amber (warna aksen), celana gelap, rambut pendek.
- **Pak RT**, ketua RT: peci hitam, kumis, kaos putih, bermain bersarung kotak hijau. Sabar dari belakang.
- **Dika**, anak karang taruna: rambut jabrik, ikat kepala merah, kaos hijau toska. Gesit dan senang smes.
- **Bu Wati**, juara lomba Agustusan: kerudung marun, kaos lengan panjang biru, celana training bergaris.

## Kepribadian

Seperti tetangga yang jadi wasit dadakan: seruannya singkat dan jelas ("Keluar", "Nyangkut di net", "Masuk"),
kadang menambah satu sebab ("Lobmu terbawa angin.", "Drop jatuh dekat net saat kamu di belakang."). Lembar kalah
menyebut sebab paling sering dengan angka dari pertandingan itu sendiri dan satu saran yang bisa langsung dicoba.

## Palet

| Peran | Terang (selepas magrib) | Gelap (larut malam) |
|---|---|---|
| Latar bilah atas dan kendali | `#ECE6DA` tembok kapur | `#121827` malam |
| Lembar (dialog, lembar hasil, petunjuk, seruan) | `#FBF8F1` | `#1C2336` |
| Tinta | `#1B2135` tinta malam | `#F1ECE0` kapur |
| Tinta pendamping | `#4A5168` | `#B8BED0` |
| Garis kontrol | `#6E7488` | `#838CA7` |
| Aksen tunggal | `#E8A23A` amber lampu jalan | `#F0AE45` |
| Teks di atas aksen | `#1B2135` | `#121827` |

Alasan: dua warna inti diambil langsung dari adegan, yaitu tembok kapur dan langit malam, jadi bilah atas dan
kendali terasa satu bahan dengan gangnya. Aksen amber adalah warna cahaya lampu jalan, satu-satunya sumber terang di
adegan; ia dipakai hanya untuk hal yang berarti "milikmu" atau "aksi utamamu": kaos pemainmu, garis bawah "Kamu" di
skor, tombol Pukul, tombol utama, dan garis atas lembar serta dialog. Di tempat lain amber tidak dipakai.

Dua tema karena portal mengisi `data-theme` dan game ini juga dimainkan malam hari di HP. Tema mengikuti
`prefers-color-scheme` dan dikalahkan oleh `data-theme="light|dark"` pada `<html>`. Adegannya tetap malam di kedua
tema (itu isi game), tetapi berbeda: terang = selepas magrib (langit biru tua ke jingga di cakrawala, tanpa bulan),
gelap = larut malam (langit hitam kebiruan, bintang, bulan sabit, dinding lebih gelap).

Warna dunia adalah isi, bukan warna antarmuka: langit `#1F2F57` ke `#CF8862` (terang) dan `#050913` ke `#1D243D`
(gelap); dinding rumah lima warna redup; jalan `#4E5262` / `#30333F`; kapur `#F3EEE2`; tali rafia `#D2473C`; bambu
`#C9A15B`; jendela menyala `#F5CF7C`; sarung marun `#7C2F3A` berkotak; bendera `#D2473C` dan putih. Semua benda
bergaris tinta `#191B27` supaya terbaca di atas dinding yang terang maupun gelap.

### Kontras (dihitung dengan rumus WCAG lewat Node: `node alat/uji-bulu-tangkis-gang.mjs kontras`)

| Pasangan | Terang | Gelap |
|---|---|---|
| Tinta di latar (judul, skor, label) | 12,84:1 | 15,03:1 |
| Tinta di lembar (dialog, hasil, petunjuk, seruan) | 15,05:1 | 13,26:1 |
| Tinta pendamping di latar (petunjuk papan ketik, arah angin) | 6,33:1 | 9,54:1 |
| Tinta pendamping di lembar (teks redup, sub seruan) | 7,42:1 | 8,42:1 |
| Teks tombol Pukul dan tombol utama di atas amber | 7,34:1 | 9,15:1 |
| Ikon panah di tombol arah yang ditahan | 10,75:1 | 10,28:1 |
| Garis tombol vs latar / lembar (min 3:1) | 3,74 / 4,38:1 | 5,29 / 4,67:1 |
| Tepi tombol Pukul dan cincin fokus (tinta) vs latar | 12,84:1 | 15,03:1 |
| Bulu kok vs langit atas / cakrawala | 12,45 / 2,71:1 | 18,91 / 14,54:1 |
| Garis tepi kok (tinta) vs cakrawala / dinding terang | 5,99 / 6,93:1 | 1,21 / 4,58:1 |
| Label pukulan kapur di atas lis tinta | 14,78:1 | 15,15:1 |
| Lingkaran jangkauan kapur vs jalan / langit atas | 6,70 / 11,32:1 | 10,28 / 16,28:1 |
| Garis kapur lapangan vs jalan | 6,70:1 | 10,28:1 |

Kok selalu putih bergaris tinta: di tema terang bulunya hanya 2,71:1 terhadap cakrawala jingga, tetapi garis
tintanya 5,99:1; di tema gelap bulunya sendiri sudah 14,54:1. Lingkaran jangkauan digambar kapur di atas lis tinta
selebar 4,5 px, jadi terbaca di atas langit, dinding, maupun jalan. Label pukulan juga kapur berlis tinta.

## Tipografi

- Judul, angka skor, seruan wasit, tulisan "Pukul": **Kalam** 700. Huruf tangan yang tegas, seperti skor yang ditulis
  dengan kapur; angkanya tetap jelas dibaca dari jauh. Belum dipakai game lain di portal.
- Teks: **Plus Jakarta Sans**, nyaman untuk bahasa Indonesia dan sama dengan keluarga game lain di portal ini.

## Tata letak

Tiga baris tanpa gulir: bilah atas, panggung kanvas, bilah kendali.

- Layar lebar (1280x670): bilah atas satu baris (judul, skor dengan tanda servis berbentuk kok, angin, tombol Lawan
  dan Cara main), bilah kendali berisi tombol kiri-kanan, petunjuk papan ketik, dan tombol Pukul selebar 230 px.
- HP potret (375x690): judul dan tombol di baris pertama, skor dan angin selebar layar di baris kedua; petunjuk
  papan ketik disembunyikan. Tombol arah 64x64 px di bawah jempol kiri, Pukul selebar sisa (maks 240 px) setinggi
  64 px di bawah jempol kanan.
- HP mendatar pendek (690x375): bilah atas satu baris tanpa judul, tombol setinggi 52 px.
- Tombol Pukul punya tiga bagian bergaris putus-putus: sisi kiri bertulisan "lob", tengah "Pukul", sisi kanan
  "drop" (lihat Kendali).
- Kamera tetap, tidak mengikuti kok: lebar 12,6 m (lapangan 11 m plus 0,8 m di tiap ujung) dan tinggi minimal 7,3 m
  harus terlihat, jadi skalanya `min(lebar/12,6; tinggi/7,3)`. Hasilnya sekitar 72 px/m di 1280x670 dan 30 px/m di
  375x690. Di HP potret langit di atas lapangan luas; lob setinggi 5 sampai 7 m terlihat utuh di sana, dan siluet
  menara masjid, tandon, dan pohon kelapa diletakkan relatif terhadap tepi layar supaya tetap tampak.
- Petunjuk menempel di tepi atas panggung; seruan wasit tepat di bawahnya. Lembar mulai dan hasil menutup seluruh
  game dengan tirai, jadi muat juga di HP mendatar yang pendek.
- Kok di atas tepi layar ditandai panah kapur di tepi atas.

Dial: ENERGY 2 / RHYTHM 1 / MOTION 2

RHYTHM 1 disengaja: satu layar permainan dengan satu fokus, yaitu lapangan di bawah lampu (genangan cahaya di jalan,
kerucut cahaya, dinding tengah lebih terang, ujung gang meredup). MOTION 2 karena kok, pemain, lompatan smes, dan
jejak kok adalah isi permainan.

## Gerak

- Inti (tidak pernah dimatikan): kok dan jejaknya, goresan kapur 0,2 s di titik kena (makin pas makin panjang),
  gerak dan ayunan pemain, lompatan smes, kok yang nyangkut lalu merosot di jaring, debu kapur di titik jatuh, dan
  sudut sarung, kaos, serta bendera yang sebanding kekuatan angin (itu informasi angin, termasuk hembusan kecil yang
  memang mengubah lintasan).
- Hias (dimatikan oleh `prefers-reduced-motion`): kibaran kain dan bendera di atas sudut dasarnya, laron yang
  mengitari lampu, label pukulan yang naik perlahan, dan goresan kapur yang memanjang (tetap tampak, tetapi diam).

## Aturan permainan

1. Satu gim reli poin sampai 11, harus unggul 2; pada 14-14 poin berikutnya menentukan (batas 15).
2. Kamu servis pertama. Pemenang reli melakukan servis berikutnya (aturan sederhana, tanpa pindah sisi).
3. Servis bawah dari 2,3 m di belakang net; penerima menunggu di 3,0 m. Keduanya diam sampai kok dipukul.
4. Kok jatuh di dalam lapangan lawan (garis kapur di ujung masih masuk): poin untuk pemukul. Keluar garis: poin
   untuk lawannya ("Keluar"). Melintas net lebih rendah dari tali atas (1,55 m): "Nyangkut di net"; lebih rendah dari
   tepi bawah jaring (0,78 m): "Lewat bawah net". Jatuh di sisi sendiri: "Tidak sampai net".
5. Angin berganti tiap tiga reli. Pengumuman menyebut arah, kekuatan, dan akibatnya bila sedang atau kencang
   ("Lob bisa terbawa keluar.", "Lob jatuh pendek, drop mudah tertahan.").
6. Lawan berikutnya terbuka setelah menang. Kemajuan di `localStorage` kunci `bulu-tangkis-gang:kemajuan` berisi
   `{ terbuka, terakhir, rekor: { <id>: { menang, terbaik: [skormu, skor lawan], reli } } }`, dibungkus `try/catch`.
   Bila penyimpanan diblokir, game tetap jalan dan lembar hasil memberi tahu.
7. Dialog Cara main dan Pilih lawan menjeda permainan; Escape atau klik di luar kotak menutupnya.
8. Pemain yang belum pernah menang mendapat petunjuk "Kejar kok, lalu tekan Pukul begitu lingkaran kapur muncul"
   selama lima pukulan pertama.

## Kendali

- Papan ketik: gerak `←` `→` atau `A` `D`; pukul `Spasi`, `J`, atau `K`. Spasi pada tombol arah yang terfokus
  menahan arah itu. Fokus pindah ke lapangan saat gim mulai.
- Sentuh: tiap jari dicatat lewat `pointerId`, jadi tombol arah dan Pukul bisa ditekan bersamaan. `touch-action: none`
  hanya di panggung dan bilah kendali.
- Tetikus: tombol yang sama bisa diklik dan ditahan. Karena tetikus tidak bisa menahan arah sambil mengklik, sisi
  kiri tombol Pukul selalu lob dan sisi kanannya selalu drop; bagian tengah mengikuti arah yang ditahan.

### Jenis pukulan (arah relatif terhadap net saat menekan Pukul)

| Masukan | Pukulan | Sasaran | Sifat |
|---|---|---|---|
| Tahan `←` atau sisi "lob" | Lob | 0,55 m di depan garis belakang lawan, makin pendek bila telat: `5,5 - 0,55 - (1 - q) x 1,9` m | sudut 46 derajat dari atas kepala, 60 derajat dari bawah |
| Tahan `→` atau sisi "drop" | Drop | 0,85 m lewat net (+ galat), melintas net 0,15 m di atas tali + `(1 - q) x 0,4` m | lintasan dipecahkan supaya pas melintas dan jatuh |
| Tanpa arah, kok setinggi 1,95 m atau lebih | Smes | titik di antara 1,8 dan 4,6 m yang terjauh dari lawan | laju `30 + 16 q` m/s, sudut menukik dipecahkan; pemain melompat bila kok di atas 2,25 m |
| Tanpa arah, kok lebih rendah | Drive | titik di antara 3,0 dan 5,0 m yang terjauh dari lawan | laju `20 + 7 q` m/s; bila tidak bisa lewat net, diangkat tipis |
| Servis, tahan `←` atau sisi "lob" | Servis panjang | 0,7 m di depan garis belakang | sudut 58 derajat |
| Servis tanpa arah | Servis pendek | 1,75 m lewat net | melintas net 0,2 m di atas tali |

## Model kok dan angka kalibrasi

Satuan meter dan detik, langkah fisika tetap 1/120 detik di dalam `requestAnimationFrame` (maks 24 langkah per
bingkai). Semua acak memakai benih per pertandingan, jadi urutan masukan yang sama memberi hasil yang sama.

**Kok**: `a = (0, -G) - K |v - w| (v - w)` dengan `G = 10 m/s2`, `K = 0,22 /m`, `w` angin mendatar. Kok melesat
cepat lalu cepat melambat; jatuhnya hampir tegak pada laju akhir `sqrt(G/K) = 6,74 m/s`. Kepala kok digambar selalu
menghadap arah gerak, bulu di belakangnya. Gravitasi efektif sedikit di atas bumi supaya lob tidak melayang terlalu
lama untuk ukuran gang 11 m; bentuk lintasan (melesat, merosot, jatuh tegak) ditentukan oleh `K`.

Rumus langkah yang sama dipakai pemecah pukulan (bagi dua 24 kali untuk laju atau sudut; drop dan servis pendek
memecahkan sudut dan laju sekaligus) dan ramalan AI, jadi pukulan tanpa galat dan tanpa angin jatuh tepat di sasaran.

| Pukulan (tanpa angin) | Laju awal | Lama terbang | Puncak | Tinggi di net |
|---|---|---|---|---|
| Lob dari atas kepala di tengah (x = -3,4 m, q = 1) | 27,6 m/s, 46 derajat | 2,07 s | 6,1 m | 5,4 m |
| Lob angkat dari dekat net (x = -1,0 m, tinggi 0,5 m) | 23,3 m/s, 60 derajat | 1,96 s | 5,0 m | 2,2 m |
| Lob telat (q = 0,5) dari tengah | 34,4 m/s | 2,27 s, jatuh di 4,0 m | 6,7 m | 5,6 m |
| Drop dari belakang (x = -4,6 m) | 10,6 m/s, 26 derajat | 1,23 s | 3,0 m | 1,70 m |
| Drop dari tengah (x = -2,6 m) | 6,1 m/s, 28 derajat | 1,05 s | 2,5 m | 1,70 m |
| Smes 46 m/s dari x = -2,6 m, tinggi 2,75 m | menukik 21 derajat | 0,35 s | | 1,70 m |
| Smes 30 m/s (telat) dari tempat yang sama | menukik 18 derajat | 0,50 s | | 1,84 m |
| Smes 46 m/s dari dekat garis belakang (x = -4,4 m) | menukik 10 derajat | 0,66 s | | 1,88 m |
| Drive q = 1 dari tengah, kontak 1,8 m | 27,0 m/s, 1 derajat | 0,77 s | 1,8 m | 1,71 m |
| Drive dari kontak 1,4 m (lurus akan nyangkut, jadi diangkat tipis) | 23,6 m/s, 8 derajat | 0,88 s | 1,7 m | 1,67 m |
| Servis pendek / panjang | 8,8 / 31,6 m/s | 1,06 / 2,17 s | 1,8 / 6,1 m | |

**Angin**: `w = w0 x (1 + 0,12 sin 1,1t + 0,07 sin (2,9t + 1,3))`, positif = ke arah lawan. Kekuatan `|w0|` diundi
per lawan: Pak RT 0,05 sampai 0,45, Dika 0,15 sampai 0,7, Bu Wati 0,3 sampai 0,85 m/s (angin awal pertandingan diambil
dari sepertiga bawah rentang). Label: Tenang < 0,08, Pelan < 0,35, Sedang < 0,6, Kencang. Tanpa kompensasi, angin
0,6 m/s menggeser lob atas lebih dari 1 m. Pemukul memperhitungkan sebagian angin: pemain 70%, Pak RT 30%,
Dika 45%, Bu Wati 85%. Akibatnya bagi pemain (kompensasi 70%):

| Angin | Lob atas dari tengah jatuh di | Drop dari belakang melintas net setinggi |
|---|---|---|
| +0,6 m/s (ke arah lawan) | 5,26 m (garis 5,5) | 1,84 m |
| +0,85 m/s | 5,37 m, tinggal 0,13 m dari garis: galat laju kecil saja sudah keluar | 1,90 m |
| -0,6 m/s (ke arahmu) | 4,59 m, mudah dismes | 1,56 m, nyaris nyangkut |
| -0,85 m/s | 4,42 m | 1,50 m, nyangkut |

Jadi angin kencang ke arahmu membuat drop dari belakang tertahan; angin ke arah lawan membuat lob rawan keluar.
Inilah keputusan yang diminta angin, dan pengumuman, Cara main, serta sebab kalah menyebutnya. Kompensasi pemain
semula 60%, tetapi pada angin 0,85 m/s lob yang sempurna pun keluar (5,52 m); itu terasa curang, jadi dinaikkan
supaya angin menghukum pilihan pukulan dan ketepatan waktu, bukan pukulan yang sudah benar.

**Pemain**: laju 4,1 m/s, percepatan 26 m/s2 (rem 1,35 kali lebih cepat). Ruang gerak 0,3 sampai 6,25 m dari net, jadi badan
selalu terlihat di layar. Siapa pun yang mencungkil kok di bawah 0,45 m masih tertunduk 0,22 s (laju dibatasi 55%),
jadi drop dan smes yang memaksa lawan memukul rendah memberi keuntungan berikutnya.

**Jangkauan dan ketepatan waktu**: kok bisa dipukul bila 0,45 m di belakang sampai 1,0 m di depan badan (ke arah net)
dan setinggi 0,06 sampai 2,35 m (2,85 m dengan lompat untuk pukulan tanpa arah). Menekan Pukul memulai ayunan 0,32 s;
raket masih mengenai kok yang masuk jangkauan sampai 0,12 s sesudah tombol ditekan, dan tombol tidak bereaksi lagi
sebelum ayunan selesai (menekan berulang tidak menolong). Mutu `q = qt x qp x qv`:

- `qt` = 1 bila kok baru masuk jangkauan tidak lebih dari 0,08 s, lalu turun 1,8 per detik sampai 0,45.
- `qp` = 1 bila kok di samping sampai 0,85 m di depan badan, turun 0,7 per meter di luar itu (min 0,72).
- `qv` = `1 - (laju kok tiba - 14) / 50`, antara 0,72 dan 1: smes dan drive deras hanya bisa dibalas seadanya.
- Galat setelah pemecahan: sudut `N(0; 0,012 + 0,085 (1 - q))` rad, laju `x (1 + N(0; 0,02 + 0,1 (1 - q)))`.

Label di atas kepala: Pas (q >= 0,85), Lumayan (>= 0,62), Telat, Kejauhan (waktunya pas tetapi kok jauh dari badan),
Meleset (ayunan kosong). Kok yang jatuh hampir tegak berada di jangkauan sekitar 0,34 s; mulai 0,12 s sebelum masuk
sampai 0,08 s sesudahnya hasilnya Pas.

## Lawan (AI)

Tiap pukulan lawan yang datang memicu: waktu reaksi (diam di tempat), lalu ramalan lintasan dengan fisika yang sama
plus galat posisi `N(0; galat)` yang menyusut `exp(-t/tau)`, dan perencanaan ulang tiap 0,1 s. Lawan memilih titik
kontak paling awal (paling tinggi) yang masih bisa dicapai, berdiri 0,4 m di belakang titik itu, dan menekan Pukul
dengan selisih waktu `N(mu; sigma)` terhadap saat kok masuk jangkauan. Kok yang tiba deras memperlebar sigma
`(1 + d)` kali dan menggeser mu 0,03d lebih telat, dengan `d = (laju tiba - 10)/10` dibatasi 0 sampai 1,6. Kok yang
diramal jatuh di luar dibiarkan, dengan galat menilai keluar. Smes hanya bila kontak 2 m atau lebih tinggi dan kurang
dari 4,4 m dari net; selain itu lob, drop, atau drive diundi berbobot (drop dua kali lebih sering bila kamu di
belakang, lob dua kali lebih sering bila kamu dekat net). Lawan yang membaca angin menghindari lob saat angin searah
pukulannya dan menghindari drop saat angin melawannya. Sesudah memukul ia kembali ke pangkalannya (sesudah drop
setengah meter lebih dekat ke net).

| | Pak RT | Dika | Bu Wati |
|---|---|---|---|
| Laju, percepatan | 2,9 m/s, 17 m/s2 | 3,8 m/s, 25 m/s2 | 3,5 m/s, 26 m/s2 |
| Reaksi | 0,42 s | 0,30 s | 0,30 s |
| Galat ramalan, tau | 0,55 m, 0,5 s | 0,40 m, 0,32 s | 0,32 m, 0,25 s |
| Ketepatan menekan mu, sigma | -0,04 s (cenderung telat), 0,11 s | +0,02 s, 0,085 s | +0,02 s, 0,07 s |
| Galat menilai keluar | 0,45 m | 0,30 m | 0,14 m |
| Bobot smes / drop / lob / drive | 0,12 / 0,28 / 0,55 / 0,10 | 0,60 / 0,20 / 0,30 / 0,30 | 0,40 / 0,55 / 0,35 / 0,20 |
| Laju smes | 25 sampai 32 m/s | 30 sampai 44 m/s, sasaran 1,6 sampai 5,15 m (lebih nekat, lebih sering keluar) | 30 sampai 42 m/s |
| Lob diarahkan ke | 0,8 m di depan garis | 0,35 m di depan garis | 0,6 m di depan garis |
| Kompensasi angin, membaca angin | 30%, tidak | 45%, setengah | 85%, penuh |
| Pangkalan, laju kembali ke pangkalan | 3,1 m, 70% | 2,8 m, 90% | 2,9 m, 85% |
| Servis panjang | 60% | 30% | 40% |

### Sebab kalah

Tiap poin yang hilang digolongkan; lembar kalah menyebut golongan terbanyak dengan jumlahnya (ditulis dengan kata
untuk angka sampai dua belas) dan satu saran:

| Golongan | Kapan | Saran |
|---|---|---|
| drop di dekat net saat kamu di belakang | drop lawan masuk, kamu lebih dari 3 m dari net saat ia memukul | kembali ke tengah setelah lob |
| drop tipis | drop lawan masuk, kamu tidak jauh | maju lebih awal begitu lawan memukul pelan |
| smes setelah lobmu jatuh pendek | lawan smes membalas lobmu | pukul lob saat kok baru masuk jangkauan |
| smes | smes lawan dari pukulan lain | tunggu di tengah agak belakang, tekan saat lingkaran muncul |
| lob melewati kepala | lob lawan masuk, kamu kurang dari 2,4 m dari net | mundur selangkah ke tengah sesudah drop |
| lob ke garis belakang, drive, servis | | mundur lebih awal / balas drive tanpa arah / bersiap maju |
| lob keluar terbawa angin | lob atau servis panjangmu keluar saat angin ke arah lawan | ganti lob dengan drop atau drive |
| keluar garis | pukulan lain keluar | pukul saat kok baru masuk jangkauan |
| drop nyangkut | drop atau servis pendekmu nyangkut | tekan begitu lingkaran muncul |
| drop tertahan angin | sama, saat angin ke arahmu | ganti drop dengan lob atau drive |
| nyangkut di net | pukulan lain nyangkut | angkat kok rendah dengan lob |
| ayunan kosong | kamu mengayun kosong lalu poinnya lepas | tunggu lingkaran kapur muncul |
| kok dibiarkan | kamu tidak mengayun, kok masuk kurang dari 0,6 m dari garis belakang padahal kamu dekat titik jatuhnya | kok jatuh hampir tegak; kalau ragu, kejar dan pukul |

## Hasil kalibrasi (puppeteer, simulasi dimajukan lewat kait)

Bot uji memakai otak lawan yang sama, tetapi memukul dengan aturan pemain (laju 4,1 m/s, kompensasi angin 70%, laju
smes dan sasaran pemain). Tiga tingkat meniru manusia:

| Bot | Reaksi | Galat ramalan, tau | Ketepatan mu, sigma | Galat menilai keluar | Bobot smes / drop / lob / drive |
|---|---|---|---|---|---|
| pemula | 0,45 s | 0,6 m, 0,5 s | -0,10 s, 0,12 s | 0,6 m | 0,30 / 0,25 / 0,60 / 0,15 |
| sedang | 0,32 s | 0,42 m, 0,35 s | -0,02 s, 0,085 s | 0,3 m | 0,55 / 0,35 / 0,40 / 0,20 |
| mahir | 0,24 s | 0,26 m, 0,25 s | +0,04 s, 0,05 s | 0,15 m | 0,60 / 0,50 / 0,35 / 0,20 |

Enam pertandingan per pasangan (benih 1000 + 17m + 3 x lawan), satu gim penuh sampai 11. Hasil akhir pada kode ini:

| Bot | Pak RT | Dika | Bu Wati |
|---|---|---|---|
| pemula | menang 3/6 (11-6, 11-9, 7-11, 7-11, 12-14, 11-9); reli rata-rata 7,3 pukulan; 4,8 menit | menang 0/6 (dapat 0 sampai 6 poin); 4,7 pukulan; 2,2 menit | menang 0/6 (dapat 1 sampai 2 poin); 6,6 pukulan; 2,3 menit |
| sedang | menang 6/6 (lawan dapat 0 sampai 4); 7,8 pukulan; 2,8 menit | menang 5/6 (11-5, 15-13, 4-11, 11-9, 11-9, 11-8); 11,6 pukulan; 5,5 menit | menang 2/6 (4/10 bila 10 gim); 17,3 pukulan; 6,4 menit |
| mahir | menang 6/6 (lawan dapat 0 sampai 1); 6,4 pukulan; 2,0 menit | menang 6/6 (lawan dapat 0 sampai 5); 13,4 pukulan; 4,0 menit | menang 6/6 (lawan dapat 1 sampai 5); 21,7 pukulan; 5,8 menit |

Dari mana poin datang (jumlah dalam enam gim):

- pemula lawan Pak RT: kalah poin dari lob Pak RT ke belakang 21, drop saat bot di belakang 13, drop tertahan angin 6;
  menang poin dari drop 21, smes 15, lob 12, kesalahan net Pak RT 8. Pak RT lawan pertama yang seimbang untuk pemula.
- pemula lawan Dika: 28 dari 66 poin hilang karena smes setelah lob pendek. Itulah sebab yang ditulis lembar kalah
  ("Pukul lob saat kok baru masuk jangkauan supaya jatuh dekat garis belakang").
- sedang lawan Bu Wati: drop saat di belakang 13, smes 10, drop tertahan angin 7, lob keluar terbawa angin 6. Bot ini
  hanya setengah membaca angin; pemain yang menuruti pengumuman angin menghemat 13 poin itu.

Riwayat penyetelan (semua dengan bot dan benih yang sama):

1. Versi awal (jangkauan 1,6 m, mutu turun bila kok di depan badan, laju pemain 4,3 m/s): reli bot kuat lawan Bu Wati
   rata-rata 33 pukulan, gim hampir 10 menit; poin hampir semuanya dari kesalahan, bukan pukulan jadi.
2. Jangkauan 1,45 m, mutu penuh dari samping sampai depan badan, laju pemain 4,1 dan lawan lebih lambat 0,2 sampai
   0,4 m/s, smes lebih keras: reli bot mahir lawan Bu Wati baru turun sedikit (33 ke 29 pukulan), karena bot kuat
   masih membalas hampir semua smes.
3. Kok deras sulit ditepati (sebaran ketepatan melebar dengan laju tiba) dan dibalas seadanya (`qv`). Versi pertama
   memakai laju awal pukulan; lob yang dipukul keras ikut dianggap deras dan reli pemula jatuh ke 3,8 pukulan. Diganti
   dengan laju saat tiba di titik kontak.
4. Lawan hanya smes bila kontak kurang dari 4,4 m dari net (sebelumnya 4,9 m): lob yang dalam jadi aman, lob pendek
   tetap dihukum. Bot pemula tetap kalah telak dari Dika karena lobnya pendek; bot sedang, yang lobnya dalam, menang.
5. Kompensasi angin pemain 60% ke 70% (alasan di bagian Angin).
6. Tertunduk 0,22 s sesudah mencungkil kok rendah, laju kembali ke pangkalan Dika 90% dan Bu Wati 85%: reli bot sedang
   lawan Bu Wati turun dari 21,2 ke 14,1 pukulan, gim dari 7,5 ke 4,7 menit.
7. Bu Wati dilonggarkan (reaksi 0,27 ke 0,30 s, ketepatan +0,03 +- 0,065 ke +0,02 +- 0,07 s): bot sedang dari 0/6 ke
   2/6 (4/10), bot mahir tetap 6/6. Karena gim jadi lebih seimbang, reli bot sedang naik lagi ke 17,3 pukulan.

Catatan jujur: bot membaca fisika dengan sempurna dan hanya diberi galat buatan, jadi reli antar bot yang kuat lebih
panjang daripada reli manusia (bot mahir lawan Bu Wati 21,7 pukulan). Lompatan dari Pak RT ke Dika besar untuk bot
pemula (0/6); yang dibutuhkan untuk menang adalah lob yang dalam, dan lembar kalah menyebutnya.

## Kait uji

`window.__buluTangkisGang`:

- `keadaan()`: fase (`mulai`, `servis`, `reli`, `poin`, `selesai`), lawan, skor, servis, waktu, reli, pukulanReli,
  angin (dasar, sekarang, label), kok (posisi, laju, terbang, pemukul, jenis, mutu, nyangkut, mendarat, dipegang),
  pemain dan lawanPos (x, vx, lompat, ayun, label), seruan, petunjuk, lembar, judulLembar, isiLembar, stat (reli,
  reliTerpanjang, pukulan, pas, meleset, smesMasuk, jenis, hilang, dapat, panjang), selesai, kemajuan, dialog, beku,
  gerakKurang, saran, zonaKamu, tema, skala, fokus.
- `masukan({ kiri, kanan })`, `pukul(arah)`, `maju(detik)` (langkah tetap, deterministik), `bekukan(bool)`,
  `mulaiLawan(i, benih)` (mengabaikan kunci), `bukaSemua()`, `hapusKemajuan()`, `aturAngin(w)`, `aturSkor(a, b, servis)`,
  `taruh(xKamu, xLawan)`, `taruhKok({ x, y, vx, vy, pemukul, jenis })`, `botPemain(cfg, mode)` (mode `langsung`
  menggerakkan pemain, mode `saran` hanya mengisi `saran` supaya skrip menekan tombol sungguhan), `ambilSaran()`,
  `prediksi()`, `modeKartu(bool)`, `contohKartu()`, `palet()`, `ukurUlang()`.
- Gambar kartu 480x480: buka di viewport 480x480 dengan tema terang, panggil `window.__buluTangkisGang.contohKartu()`,
  tunggu dua bingkai, lalu tangkap layar. Panel dan tombol disembunyikan, simulasi dibekukan. Hasilnya pemainmu
  berkaos amber melompat smes di kiri dengan jejak kok menukik melewati net, Dika di kanan bersiap menerima, lampu
  jalan di atas net, sarung dan bendera condong ke kanan karena angin, dan deret rumah malam di belakang.

Skrip uji: `alat/uji-bulu-tangkis-gang.mjs` di scratchpad sesi (mode `lihat`, `kalibrasi`, `main`, `lengkap`,
`kartu`, `kontras`, `angka`). Mode `angka` mengambil fungsi fisika langsung dari `index.html`, jadi tabel lintasan di atas
selalu sama dengan game.
