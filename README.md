# Solver Rubik v3 — skor latihan maksimum 843.270

**Status:** solver asli, tanpa hardcode jawaban. Skor latihan sudah menyamai skor tertinggi leaderboard yang diperiksa. **Ini bukan klaim sudah masuk top 10 atau sudah disubmit.** Pada skor seri, entry yang lebih kecil berada di atas; peringkat final memakai kubus baru.

## Hasil yang sudah diuji

| Pengujian | Hasil |
|---|---|
| Checker resmi, 10 kubus latihan | **10/10 valid, skor 843.270** |
| Panjang solusi latihan | **16, 17, 16, 15, 17, 16, 16, 17, 17, 17** |
| Node 22.23.5, dua eksekusi | **47,4 dan 46,6 detik**; output identik byte demi byte |
| Node 20.20.2 | **48,9 detik**; output identik dengan Node 22 |
| Set tambahan 10 kubus baru | **10/10 valid, 171 langkah total**; baseline 214 |
| Waktu set tambahan, Node 22 | **48,8 detik** |
| Peak RSS set tambahan, Node 22 | sekitar **165,5 MiB**, di bawah 512 MiB |

Semua durasi merupakan pengukuran sandbox ini, bukan jaminan untuk CPU berbeda. Eksekusi latihan Node 22 memakai launcher npm hanya untuk pengujian versi Node; entry sendiri tidak menjalankan npm.

## Mengapa bukan skor lebih tinggi?

Untuk setiap kubus latihan, pencarian optimal upstream **min2phase Java / SearchKoc**, dalam mode `OPTIMAL_SOLUTION`, sudah menyelesaikan pencarian pada batas satu langkah di bawah hasil v3. Semuanya mengembalikan `Error 7`: tidak ada solusi dalam batas panjang tersebut. Ini **bukan** `Error 8` karena kuota habis; probe yang dipakai jauh di bawah batas satu miliar.

Bersama solusi valid v3, pemeriksaan ini mengonfirmasi panjang optimal pada set latihan. Dengan rumus checker, skor tertinggi set latihan tersebut adalah **843.270** setelah pembulatan. Meminta skor lebih tinggi pada set yang sama tidak bisa dipenuhi dengan solusi Rubik yang valid.

Top 10 **peringkat** masih berbeda dari skor maksimum: skor seri diurutkan berdasarkan ukuran entry. Versi ini belum mengalahkan entry top 10 yang jauh lebih kecil. Performa pada set final tersembunyi belum diketahui.

## Menjalankan

```sh
node main.ts
```

`main.ts` adalah JavaScript/CommonJS yang kompatibel dengan TypeScript erasable. Tidak ada dependensi terpasang, akses jaringan, berkas tabel, binary eksternal, atau build step saat dijalankan.

- Input: `/input/<id>/cube.txt`, 54 facelet dalam urutan U,R,F,D,L,B.
- Output: `/output/<id>/solution.txt`, langkah HTM dipisahkan spasi dan diakhiri newline.

Untuk uji lokal:

```sh
MAKEFUN_INPUT_DIR=/lokasi/practice/input \
MAKEFUN_OUTPUT_DIR=/lokasi/hasil \
node main.ts
```

## Metode

1. Bentuk kelas simetri untuk kombinasi flip/slice dan gerakan twist dari gerakan kubus yang legal.
2. Bangun seluruh **140.908.410 jarak fase pertama** saat runtime, memakai penyimpanan nibble sekitar 70,5 MB.
3. Gunakan jarak lengkap tersebut untuk memperkuat min2phase.
4. Tahap awal: maksimal 200.000 probe dan 2.100.000 panggilan pencarian yang diekspansi per kubus, dengan panjang pre-move minimum 7.
5. Solusi yang masih lebih panjang dari 17 langkah mendapat tahap lanjutan dengan minimum pre-move 9. Kuota kerja tambahan total 70 juta dibagi secara deterministik, dengan sisa kuota diteruskan ke kubus berikutnya.
6. Replay solusi sebelum menulis output.

Angka 17 adalah sasaran umum pencarian, bukan par yang dibaca dari referensi. Solver tidak memakai ID berkas sebagai kunci jawaban, hash input, seed generator, referensi latihan, jam, atau randomness sebagai sumber keputusan.

Kernel BFS kecil memakai **WebAssembly bawaan Node**, dengan seluruh bytecode tertanam di main.ts dan source-nya disertakan sebagai `pdb-builder-source.txt`. Kernel ini hanya membangun tabel gerakan/pruning; tidak memuat jawaban kubus. Semua pencarian utama tetap JavaScript. Cara mereproduksi bytecode ada di NOTICE.

Solver yang dikirim tetap **berbatas kerja**, bukan jaminan optimal untuk semua input. Verifikasi optimalitas latihan adalah eksperimen terpisah, bukan lookup yang dipakai entry.

## Pengiriman dan lisensi

`main.ts` harus berada di root repositori. Sertakan `LICENSE`, `NOTICE`, dan `pdb-builder-source.txt`; README ini opsional. Semua berkas jauh di bawah batas 1 MiB.

Lisensi gabungan: **GPL-3.0-or-later**, mengikuti min2phase. Versi v1 dan v2 tetap disimpan terpisah sebagai cadangan. Tidak ada klaim bahwa penilaian resmi atau submission sudah dilakukan.
