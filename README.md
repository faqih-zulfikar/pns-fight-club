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
| Super | U |
| Tangkis | I, atau tahan arah mundur |

Kontrol dua pemain dan layar sentuh ada di menu **Cara main**.

## Memperbarui

1. Ubah `index.html` (satu-satunya sumber).
2. Jalankan `node scripts/pwa.mjs` (butuh Node.js 18 atau lebih baru). Hasilnya masuk ke `pwa/`.
3. Commit dan push ke `main`. GitHub Actions menerbitkan folder `pwa/`.

Ikon dibuat dari `scripts/ikon.html` dan cukup dibuat sekali.
