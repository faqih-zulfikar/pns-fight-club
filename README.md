# PNS Fight Club

Game fighting arcade bertema kantor pemerintah, satu semesta dengan [Office Rush](https://faqih-zulfikar.github.io/office-rush/) dan [Running PNS](https://faqih-zulfikar.github.io/running-pns/). Semua tokoh dan instansi fiktif.

**Main:** https://faqih-zulfikar.github.io/pns-fight-club/

## Kontrol (main sendiri)

| Aksi | Tombol |
|---|---|
| Gerak, lompat, jongkok | WASD / panah |
| Pukul, Tendang | J, K |
| Uppercut | bawah + J |
| Tendangan berat, tendangan balik memutar | maju + K, mundur + K |
| Jurus, jurus kedua | L, bawah + L |
| Super (stamina penuh) | U |
| Isi stamina, lalu berubah wujud | tahan O |
| Tangkis | I, atau tahan arah mundur |

Kontrol dua pemain dan layar sentuh ada di menu **Cara main**.

## Stamina, wujud, dan robot

- Tahan tombol Tenaga untuk mengisi stamina. Setelah penuh, pakai untuk Super atau terus tahan untuk berubah wujud selama 12 detik (`FMT`). Kekuatan tiap wujud ada di `FM`; tiap petarung menunjuk salah satunya lewat `f`, dengan nama di `fn` dan warna cahaya di `au`.
- **Mode robot**: pilih satu dari tiga robot, lawan tiga monster berturut-turut, atau tanding 2 pemain dengan keenamnya. Datanya di `RB`. Robot tidak tersedia di duel online.
- Jurus pamungkas (saat **SELESAIKAN DIA!**): tiap petarung punya tiga di `fin`, berurutan untuk Super, Jurus, dan bawah + Jurus. Teksnya di `FIN`, gambarnya di `GF` atau `gFin()`, bunyinya di `FSX`. Robot hanya memakai adegan yang cocok untuk badan robot (tanpa kepala atau rambut tokoh biasa).
- Pesan moral ada di `PESAN`, ilustrasinya di `GI` dengan urutan yang sama (menambah pesan berarti menambah satu gambar). Muncul saat jeda, antarronde, dan di layar hasil.
- Antarronde, pesan menunggu tombol **Setuju** (`kartuApel()`). Bisa dimatikan di Pengaturan. Di duel online kedua pemain harus setuju, atau lanjut sendiri setelah sekitar 25 detik. Persetujuan dikirim sebagai keempat tombol arah sekaligus supaya tetap ikut hitungan laga.

## Penampilan "Kamu"

Pengaturan > **Ubah penampilan**: pilih sendiri atau **Baca dari foto**.

- Foto diproses di browser pemain dengan [MediaPipe](https://ai.google.dev/edge/mediapipe) (deteksi wajah dan segmentasi rambut). Foto tidak dikirim dan tidak disimpan. Yang diunduh hanya berkas model dari jsDelivr dan Google Storage, sekitar 8 MB.
- Hasilnya angka pilihan (`CIRI`) di `prog.pf.w`. `ukurFoto()` mengukur, `tafsir()` memutuskan. Ambangnya disetel dari belasan foto potret, jadi tebakannya bisa meleset dan memang disediakan untuk dibetulkan.
- Penampilan ikut terkirim ke lawan di duel online sebagai angka pilihan, tanpa memengaruhi kekuatan.
- Di artifact Claude hanya editor manualnya yang berjalan.

## Wujud super "Kamu"

Pengaturan > **Pilih wujud super**, atau **Ganti wujud** di layar pilih petarung. Pilihannya Super Teladan, Zirah Emas Teladan, Satria Stempel Teladan, dan Ranger Loket (lima warna). Datanya di `WU` dan `RGW`, kekuatannya di `FM`, pilihan pemain di `prog.pf.wu` dan `prog.pf.wc`.

Berbeda dengan penampilan, wujud memengaruhi kekuatan. Pilihannya dikirim ke lawan saat duel online dan `WU` ikut dihitung di `VERSI()`.

## Duel online

Menu **Duel online**: satu pemain membuat room, pemain lain memasukkan kode 4 huruf atau membuka tautannya.

- Supabase Realtime hanya dipakai untuk mempertemukan kedua pemain (kode room dan data sambungan, termasuk alamat IP). Tidak ada yang disimpan di basis data. Setelah tersambung, tombol dikirim langsung antarperangkat lewat WebRTC.
- **Jalur cadangan**: bila sambungan langsung gagal atau belum jadi dalam 9 detik (jaringan kantor, VPN, firewall), kedua sisi pindah ke Supabase Realtime (`alih()`, `kirimSv()`, `terimaSv()`; `N.sv` = 1). Satu paket tiap 80 ms per pemain (`RJ`), jeda tombol 5 frame, batas mundur 14 frame. Memakai kuota Realtime proyek Bintang Amal, sekitar 50 pesan per detik per laga. Di statistik, kejadian `sambung` lewat jalur ini berisi `sv: 1`.
- Kedua perangkat menghitung laga yang sama. Tombol lawan yang terlambat ditebak dulu, lalu laga dimundurkan dan dihitung ulang bila tebakannya salah. Karena itu `langkah()` dan semua fungsi yang dipanggilnya **harus deterministik**: pakai `acakS()` dan `sinS()`, bukan `Math.random` atau `Math.sin`, untuk apa pun yang memengaruhi laga.
- Kedua pemain harus memakai versi mesin laga yang sama. Kalau berbeda, game meminta mereka memuat ulang.
- Tidak ada server perantara (TURN), jadi sebagian jaringan kantor dan seluler tidak bisa tersambung.
- Tidak tersedia di dalam artifact Claude.

## Statistik dan dasbor

- Game mengirim kejadian (buka, mulai/selesai/keluar laga, tamat, duel online) ke RPC `public.fc_catat` di Supabase Bintang Amal, beserta nama petarung pemain. Foto, penampilan, kode room, dan nama lawan tidak dikirim. Pemain bisa mematikannya di Pengaturan.
- Tidak mencatat apa pun dari localhost, berkas lokal, atau artifact Claude.
- Dasbor: `dasbor/index.html`, terbit di https://faqih-zulfikar.github.io/pns-fight-club/dasbor/. Datanya dari `public.fc_statistik`, dikunci dengan kunci yang sama dengan dasbor Office Rush.
- Tabel dan fungsinya ada di migration `20261228000000_fight_club_statistik.sql` (folder Bintang Amal).
- Petarung, mode, atau pamungkas baru perlu ditambahkan ke `TOKOH`, `ROBOT`, `MODE`, atau `PAM` di dasbor supaya namanya tampil.

## Memperbarui

1. Ubah `index.html` (satu-satunya sumber).
2. Jalankan `node scripts/pwa.mjs` (butuh Node.js 18 atau lebih baru). Hasilnya masuk ke `pwa/`.
3. Commit dan push ke `main`. GitHub Actions menerbitkan folder `pwa/`.

Ikon dibuat dari `scripts/ikon.html` dan cukup dibuat sekali.

## Gerak jurus dasar

Gambar jurus dasar (P1, P2, P3, K, FK, BK, UC, cK) disusun dari bingkai kunci di `LAGA`: ancang-ancang, kena, lalu ditarik kembali. Isinya hanya gambar. Waktu kena, jangkauan, dan kerusakan tetap di `MV`, jadi mengubah `LAGA` tidak mengubah hasil duel online.
